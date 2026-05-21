# Agilex 7 M-Series DK-DEV-AGM039FES: Linux Runtime FPGA Bitstream Configuration Tutorial

This tutorial explains how to build a Linux system for the **Agilex 7 M-Series DK-DEV-AGM039FES** board so that the FPGA fabric bitstream can be configured **after Linux is already running**.

The final goal is:

```text
1. Program HPS phase-1 .hps.rbf through JTAG
2. Boot Linux from SD card
3. Login as root
4. Load FPGA fabric .core.rbf from Linux using FPGA Manager + device-tree overlay
5. Verify the FPGA fabric is accessible using SYSID
6. Replace the bitstream later without rebuilding the whole Linux image
```

This tutorial is specialized for:

```text
Board:        DK-DEV-AGM039FES
Device:       AGMF039R47A1E2VR0
Yocto machine: agilex7_dk_dev_agm039fes
Quartus:      /opt/altera_pro/26.1/
Release:      QPDS26.1_REL_GSRD_PR
```

---

## 0. Big picture

The default GSRD boot flow usually does this:

```text
JTAG / boot source
    ↓
HPS phase-1 configuration
    ↓
U-Boot
    ↓
U-Boot loads Linux AND configures FPGA fabric
    ↓
Linux starts
```

For runtime bitstream configuration, we want this instead:

```text
JTAG / boot source
    ↓
HPS phase-1 configuration
    ↓
U-Boot
    ↓
U-Boot loads Linux only
    ↓
Linux starts
    ↓
Linux FPGA Manager loads ghrd.core.rbf
    ↓
FPGA fabric becomes active
```

The most important change is:

```text
Do not let U-Boot configure the FPGA fabric.
Let Linux configure the FPGA fabric later using FPGA Manager and a device-tree overlay.
```

---

## 1. Host PC preparation

Run these commands on your **Linux host PC**, not on the Agilex board.

Example working folder:

```bash
mkdir -p /home/miahafiz_cyberdeck/quartus261_linuxconf
cd /home/miahafiz_cyberdeck/quartus261_linuxconf
export TOP_FOLDER=$(pwd)
```

Set board-specific variables:

```bash
export MACHINE=agilex7_dk_dev_agm039fes
export HW_TARGET=agm039fes-soc-devkit-oobe-baseline-all
export SOF_BASE=agm039fes_soc_devkit_oobe_baseline
export RBF_PREFIX=ghrd_agmf039r47a1e2vr0
export CORE_RBF_NAME=agilex7_dk_dev_agm039fes_gsrd_ghrd.core.rbf
export BUILD_SCRIPT=agilex7_dk_dev_agm039fes-gsrd-build.sh
```

Enable Quartus command-line tools:

```bash
source /opt/altera_pro/26.1/qinit.sh
```

Check that Quartus tools are visible:

```bash
which quartus_pfg
which quartus_pgm
quartus_pfg --version
```

---

## 2. Install host packages

For Ubuntu 22.04/24.04, install the common Yocto dependencies:

```bash
sudo apt-get update
sudo apt-get upgrade

sudo apt-get install openssh-server mc libgmp3-dev libmpc-dev gawk wget git diffstat unzip texinfo gcc \
build-essential chrpath socat cpio python3 python3-pip python3-pexpect xz-utils debianutils iputils-ping \
python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev pylint xterm python3-subunit mesa-common-dev zstd \
liblz4-tool git fakeroot ncurses-dev libssl-dev bc flex libelf-dev bison xinetd \
tftpd tftp nfs-kernel-server libncurses5 device-tree-compiler curl mtd-utils u-boot-tools net-tools swig -y
```

For the Altera GSRD flow, it is safer to make `/bin/sh` point to Bash:

```bash
sudo ln -sf /bin/bash /bin/sh
```

Check disk space before starting Yocto:

```bash
df -h .
df -hi .
```

Recommended free space:

```text
At least 80–150 GB free if possible.
```

---

## 3. Download and build the hardware GSRD

Run on the host PC:

```bash
cd $TOP_FOLDER

rm -rf agilex7f-ed-gsrd
wget https://github.com/altera-fpga/agilex7f-ed-gsrd/archive/refs/tags/QPDS26.1_REL_GSRD_PR.zip
unzip QPDS26.1_REL_GSRD_PR.zip
rm QPDS26.1_REL_GSRD_PR.zip
mv agilex7f-ed-gsrd-QPDS26.1_REL_GSRD_PR agilex7f-ed-gsrd
```

Build the FES hardware design:

```bash
cd $TOP_FOLDER/agilex7f-ed-gsrd
make $HW_TARGET
```

For this board, that is equivalent to:

```bash
make agm039fes-soc-devkit-oobe-baseline-all
```

Check the generated SOF files:

```bash
ls -lh $TOP_FOLDER/agilex7f-ed-gsrd/install/designs/
```

You should see files like:

```text
agm039fes_soc_devkit_oobe_baseline.sof
agm039fes_soc_devkit_oobe_baseline_hps_debug.sof
```

Meaning:

```text
agm039fes_soc_devkit_oobe_baseline.sof
    Used later to generate final .hps.rbf with U-Boot SPL.

agm039fes_soc_devkit_oobe_baseline_hps_debug.sof
    Used to generate the phase-2 .core.rbf fabric bitstream.
```

---

## 4. Generate the FPGA fabric `.core.rbf`

The `.core.rbf` is the fabric bitstream that Linux will load at runtime.

Run on the host PC:

```bash
cd $TOP_FOLDER

rm -f *.rbf *.jic *.pof

quartus_pfg -c \
  $TOP_FOLDER/agilex7f-ed-gsrd/install/designs/${SOF_BASE}_hps_debug.sof \
  ${RBF_PREFIX}.rbf \
  -o hps=1

rm -f ${RBF_PREFIX}.hps.rbf
```

Check:

```bash
ls -lh ${RBF_PREFIX}.core.rbf
```

Expected output:

```text
ghrd_agmf039r47a1e2vr0.core.rbf
```

This is the FPGA fabric bitstream.

---

## 5. Download and initialize Yocto GSRD

Run on the host PC:

```bash
cd $TOP_FOLDER

rm -rf gsrd-socfpga
git clone -b QPDS26.1_REL_GSRD_PR https://github.com/altera-fpga/gsrd-socfpga

cd gsrd-socfpga
. ./$BUILD_SCRIPT
build_setup
```

For this board:

```bash
. ./agilex7_dk_dev_agm039fes-gsrd-build.sh
build_setup
```

Check:

```bash
echo $WORKSPACE
echo $MACHINE
```

Expected:

```text
MACHINE = agilex7_dk_dev_agm039fes
```

---

## 6. Replace the default GSRD `.core.rbf` in Yocto

Run on the host PC:

```bash
cd $TOP_FOLDER/gsrd-socfpga

RECIPE=$WORKSPACE/meta-intel-fpga-refdes/recipes-bsp/ghrd/hw-ref-design.bb
CORE_RBF=$WORKSPACE/meta-intel-fpga-refdes/recipes-bsp/ghrd/files/$CORE_RBF_NAME

rm -f $CORE_RBF
ln -s $TOP_FOLDER/${RBF_PREFIX}.core.rbf $CORE_RBF

CORE_SHA=$(sha256sum $CORE_RBF | cut -f1 -d" ")
```

Patch the FES URI in `hw-ref-design.bb`:

```bash
OLD_URI="\${GHRD_REPO}\/agilex7_dk_dev_agm039fes_gsrd_\${ARM64_GHRD_CORE_RBF};name=agilex7_dk_dev_agm039fes_gsrd_core"
NEW_URI="file:\/\/agilex7_dk_dev_agm039fes_gsrd_ghrd.core.rbf"

sed -i "s|$OLD_URI|$NEW_URI|g" $RECIPE
```

Patch the checksum:

```bash
OLD_SHA="SRC_URI\[agilex7_dk_dev_agm039fes_gsrd_core\.sha256sum\] = .*"
NEW_SHA="SRC_URI[agilex7_dk_dev_agm039fes_gsrd_core.sha256sum] = \"$CORE_SHA\""

sed -i "s|$OLD_SHA|$NEW_SHA|g" $RECIPE
```

Check:

```bash
grep -n "agm039fes" $RECIPE | head -30
grep -n "sha256sum" $RECIPE | grep agm039fes
```

---

## 7. Important: stop U-Boot from configuring FPGA fabric

Do **not** run `bootm` manually on your host PC.

`bootm` is a U-Boot command that will run later on the board during boot. On the host PC, we only edit the U-Boot boot script.

Patch the boot script:

```bash
UBOOT_TXT=$WORKSPACE/meta-intel-fpga-refdes/recipes-bsp/u-boot/files/uboot.txt

cp $UBOOT_TXT ${UBOOT_TXT}.bak

grep -n "bootm.*board" $UBOOT_TXT
```

Now replace:

```bash
bootm ${loadaddr}#board-${board_id};
```

with:

```bash
bootm ${loadaddr}#board-0;
```

Use this command:

```bash
sed -i -E 's|bootm[[:space:]]+\$\{loadaddr\}#board-\$\{board_id\};|bootm ${loadaddr}#board-0;|' $UBOOT_TXT
```

Check:

```bash
grep -n "bootm.*board" $UBOOT_TXT
```

Expected:

```text
bootm ${loadaddr}#board-0;
```

Why this matters:

```text
board-${board_id} may include the FPGA fabric configuration.
board-0 boots Linux without configuring the fabric.
```

Linux will configure the fabric later.

---

## 8. Enable FPGA Manager and overlay support in Linux

Create a kernel config fragment:

```bash
KERNEL_DIR=$WORKSPACE/meta-intel-fpga-refdes/recipes-kernel/linux/linux-socfpga-lts

cat > $KERNEL_DIR/fpga-overlay.cfg <<'EOF'
CONFIG_OF_RESOLVE=y
CONFIG_OF_OVERLAY=y
CONFIG_OF_CONFIGFS=y
CONFIG_FPGA=y
CONFIG_FPGA_MGR_STRATIX10_SOC=y
CONFIG_FPGA_BRIDGE=y
CONFIG_FPGA_REGION=y
CONFIG_OF_FPGA_REGION=y
CONFIG_OVERLAY_FS=y
CONFIG_ALTERA_SYSID=y
EOF
```

Add a `.bbappend` so Yocto uses this config fragment:

```bash
cat > $KERNEL_DIR/linux-socfpga-lts_%.bbappend <<'EOF'
FILESEXTRAPATHS:prepend := "${THISDIR}:"
SRC_URI:append = " file://fpga-overlay.cfg"
EOF
```

These options enable:

```text
CONFIG_OF_OVERLAY          Device-tree overlays
CONFIG_OF_CONFIGFS         Runtime overlay loading via configfs
CONFIG_FPGA_MGR_STRATIX10_SOC  Agilex/Stratix10 SoC FPGA Manager
CONFIG_FPGA_REGION         FPGA region framework
CONFIG_OF_FPGA_REGION      Device-tree controlled FPGA regions
CONFIG_ALTERA_SYSID        SYSID test driver
```

---

## 9. Add the device-tree overlay

This overlay tells Linux:

```text
When this overlay is applied:
    Load /lib/firmware/ghrd.core.rbf
    Configure the FPGA fabric
    Add a SYSID device at f9000000
```

Create the overlay source:

```bash
DT_DIR=$WORKSPACE/meta-intel-fpga-refdes/recipes-bsp/device-tree
DT_FILES_DIR=$DT_DIR/files

mkdir -p $DT_FILES_DIR

cat > $DT_FILES_DIR/fabric_config_overlay.dts <<'EOF'
/dts-v1/;
/plugin/;

/ {
    fragment@0 {
        target-path = "/fpga-region";

        #address-cells = <0x2>;
        #size-cells = <0x2>;

        __overlay__ {
            #address-cells = <0x2>;
            #size-cells = <0x2>;

            /*
             * GSRD lightweight HPS-to-FPGA address window.
             * If your custom hardware uses another address map,
             * adjust this together with the IP nodes below.
             */
            ranges = <0x0 0x0 0x0 0xF9000000 0x0 0x00200000>;

            /*
             * Linux will load this file from /lib/firmware/ghrd.core.rbf
             */
            firmware-name = "ghrd.core.rbf";

            config-complete-timeout-us = <30000000>;

            /*
             * Keep this only if your bitstream has SYSID at offset 0x0.
             * For your own accelerator, replace this with your IP node.
             */
            sysid_qsys_0: sysid@0 {
                compatible = "altr,sysid-23.4", "altr,sysid-1.0";
                reg = <0x0 0x0 0x0 0x00000010>;
                id = <3405707982>;
                timestamp = <0>;
            };
        };
    };
};
EOF
```

Patch the device-tree recipe:

```bash
DT_RECIPE=$DT_DIR/device-tree.bb

cp $DT_RECIPE ${DT_RECIPE}.bak

cat >> $DT_RECIPE <<'EOF'

SRC_URI:append:agilex7_dk_dev_agm039fes = " \
    file://fabric_config_overlay.dts \
    "
EOF
```

Check:

```bash
tail -20 $DT_RECIPE
```

---

## 10. Install `ghrd.core.rbf` into `/lib/firmware`

Linux FPGA Manager searches for the bitstream named in the overlay:

```dts
firmware-name = "ghrd.core.rbf";
```

So the file must exist as:

```text
/lib/firmware/ghrd.core.rbf
```

Patch `hw-ref-design.bb`:

```bash
GHRD_RECIPE=$WORKSPACE/meta-intel-fpga-refdes/recipes-bsp/ghrd/hw-ref-design.bb

cp $GHRD_RECIPE ${GHRD_RECIPE}.before_firmware_install
```

Insert the install line into `do_install()` automatically:

```bash
python3 - <<PY
from pathlib import Path

p = Path("$GHRD_RECIPE")
text = p.read_text()

line = '    install -D -m 0644 \${WORKDIR}/\${MACHINE}_gsrd_\${ARM64_GHRD_CORE_RBF} \${D}\${base_libdir}/firmware/ghrd.core.rbf\\n'

if line.strip() not in text:
    marker = "do_install () {"
    idx = text.find(marker)
    if idx == -1:
        raise SystemExit("Could not find do_install() in hw-ref-design.bb")
    insert_pos = text.find("\\n", idx) + 1
    text = text[:insert_pos] + line + text[insert_pos:]
    p.write_text(text)
    print("Added /lib/firmware/ghrd.core.rbf install line")
else:
    print("Line already exists")
PY
```

Check:

```bash
grep -n "ghrd.core.rbf" $GHRD_RECIPE
```

---

## 11. Build Yocto image

Run on the host PC:

```bash
cd $TOP_FOLDER/gsrd-socfpga

bitbake_image
package
```

This can take a long time and use a lot of disk space.

After a successful build, check:

```bash
ls -lh $TOP_FOLDER/gsrd-socfpga/${MACHINE}-gsrd-images/
```

Also check that the U-Boot SPL hex exists:

```bash
find $TOP_FOLDER/gsrd-socfpga -name "u-boot-spl-dtb.hex" -print
```

For your setup, one valid path was:

```text
$TOP_FOLDER/gsrd-socfpga/agilex7_dk_dev_agm039fes-gsrd-rootfs/tmp/deploy/images/agilex7_dk_dev_agm039fes/u-boot-spl-dtb.hex
```

---

## 12. If BitBake fails after disk-full error

If storage runs out and BitBake later hangs with:

```text
BlockingIOError: [Errno 11] Resource temporarily unavailable
```

clean the stale BitBake server:

```bash
cd $TOP_FOLDER/gsrd-socfpga
. ./agilex7_dk_dev_agm039fes-gsrd-build.sh

bitbake -m || true

pkill -f bitbake || true
pkill -f cooker || true
sleep 5

find . \( -name "bitbake.lock" -o -name "bitbake.sock*" \) -print
find . \( -name "bitbake.lock" -o -name "bitbake.sock*" \) -delete
```

Then resume:

```bash
bitbake_image
package
```

Check disk again:

```bash
df -h .
df -hi .
```

---

## 13. Generate final `.hps.rbf`

This is the phase-1 HPS boot image that you program through JTAG.

Use the robust `find` method for the SPL hex:

```bash
cd $TOP_FOLDER

source /opt/altera_pro/26.1/qinit.sh

export SPL_HEX=$(find $TOP_FOLDER/gsrd-socfpga -path "*tmp/deploy/images/agilex7_dk_dev_agm039fes/u-boot-spl-dtb.hex" | head -n 1)

echo $SPL_HEX
ls -lh $SPL_HEX
```

Generate the final HPS RBF:

```bash
quartus_pfg -c \
  $TOP_FOLDER/agilex7f-ed-gsrd/install/designs/${SOF_BASE}.sof \
  ${RBF_PREFIX}.rbf \
  -o hps_path=$SPL_HEX \
  -o hps=1
```

Check:

```bash
ls -lh ${RBF_PREFIX}.hps.rbf
```

Expected:

```text
ghrd_agmf039r47a1e2vr0.hps.rbf
```

---

## 14. Prepare SD card

Extract the SD card image:

```bash
cd $TOP_FOLDER/gsrd-socfpga/${MACHINE}-gsrd-images

tar xf sdimage.tar.gz
ls -lh
```

Find the `.wic` image:

```bash
ls -lh *.wic*
```

Write it to SD card.

Be very careful with `/dev/sdX`, because this overwrites the selected disk.

```bash
sudo dd if=<your-image>.wic of=/dev/sdX bs=4M status=progress conv=fsync
sync
```

Example:

```bash
sudo dd if=gsrd-console-image-agilex7_dk_dev_agm039fes.wic of=/dev/sdX bs=4M status=progress conv=fsync
sync
```

---

## 15. Boot the board

Set the board to JTAG boot mode:

```text
S24 = OFF-OFF-OFF-ON
MSEL = JTAG
```

Insert the SD card.

Power on the board.

Program the HPS RBF from the host PC:

```bash
cd $TOP_FOLDER

source /opt/altera_pro/26.1/qinit.sh

quartus_pgm -c 1 -m jtag -o "p;ghrd_agmf039r47a1e2vr0.hps.rbf"
```

Watch the serial terminal.

Login:

```text
username: root
password: empty
```

---

## 16. Verify runtime fabric configuration support on the board

Run these commands **inside Linux on the Agilex board**.

Check that the fabric bitstream exists:

```bash
ls -lh /lib/firmware/ghrd.core.rbf
```

Expected:

```text
/lib/firmware/ghrd.core.rbf
```

Check that the overlay exists:

```bash
ls -lh /boot/devicetree/
```

Expected:

```text
fabric_config_overlay.dtbo
```

Check FPGA Manager:

```bash
ls /sys/class/fpga_manager/
```

Expected:

```text
fpga0
```

Check configfs:

```bash
mount | grep configfs
```

If missing:

```bash
mount -t configfs none /sys/kernel/config
```

---

## 17. Load the FPGA bitstream from running Linux

Run on the board:

```bash
dtbt -a fabric_config_overlay.dtbo -p /boot/devicetree
```

Expected output is similar to:

```text
Set dtbo search path to /boot/devicetree
Applying dtbo: fabric_config_overlay.dtbo
[  xxx.xxxxxx] fpga_manager fpga0: writing ghrd.core.rbf to Stratix10 SOC FPGA Manager
```

Check kernel log:

```bash
dmesg | tail -50
```

You should see:

```text
fpga_manager fpga0: writing ghrd.core.rbf to Stratix10 SOC FPGA Manager
```

Warnings like this can appear:

```text
OF: overlay: WARNING: memory leak will occur if overlay removed
```

For this development flow, these warnings are usually not fatal. They mean the kernel warns that some overlay-created properties may not be fully freed if the overlay is removed. Avoid applying/removing overlays hundreds of times in one boot session.

---

## 18. Check that overlay is applied

Run on the board:

```bash
dtbt -l
```

Expected:

```text
1 fabric_config_overlay.dtbo applied /sys/kernel/config/device-tree/overlays/1-fabric_config_overlay.dtbo
```

This means the device-tree overlay is active.

---

## 19. Verify FPGA access with SYSID

Run on the board:

```bash
find /sys -name sysid
```

On your board, the valid path was:

```text
/sys/devices/platform/fpga-region/f9000000.sysid/sysid
```

Use this robust command:

```bash
SYSID_DIR=$(find /sys/devices/platform -path "*/f9000000.sysid/sysid" -type d | head -n 1)

echo $SYSID_DIR
ls -lh $SYSID_DIR
cat $SYSID_DIR/id
cat $SYSID_DIR/id | xargs printf "0x%08x\n"
```

Expected result:

```text
0xacd5cafe
```

Meaning:

```text
Linux configured the FPGA fabric.
The HPS-to-FPGA bridge/address map works.
Linux can access the SYSID IP inside the FPGA.
```

Your successful result was:

```text
decimal: 2899692286
hex:     0xacd5cafe
```

That confirms the runtime bitstream configuration works.

---

## 20. How to change the bitstream later

There are two cases.

---

### Case A: New bitstream, same address map

This is the easiest case.

Use this if:

```text
The new design still uses the same address map.
The SYSID remains at f9000000, or your software still expects the same IP layout.
The overlay does not need to change.
```

On the host PC, generate a new `.core.rbf`:

```bash
cd $TOP_FOLDER
source /opt/altera_pro/26.1/qinit.sh

export NEW_SOF=/path/to/your_new_design.sof

quartus_pfg -c $NEW_SOF new_design.rbf -o hps=1
```

This creates:

```text
new_design.core.rbf
```

Copy it to the board:

```bash
scp new_design.core.rbf root@<BOARD_IP>:/lib/firmware/ghrd.core.rbf
```

If you do not have network access, copy the file using another method, for example SD card or USB storage.

On the board, remove the old overlay:

```bash
dtbt -r fabric_config_overlay.dtbo -p /boot/devicetree
```

Then apply it again:

```bash
dtbt -a fabric_config_overlay.dtbo -p /boot/devicetree
dmesg | tail -50
```

Verify:

```bash
dtbt -l
find /sys -name sysid
```

If SYSID is still present:

```bash
SYSID_DIR=$(find /sys/devices/platform -path "*/f9000000.sysid/sysid" -type d | head -n 1)
cat $SYSID_DIR/id | xargs printf "0x%08x\n"
```

---

### Case B: New bitstream with different address map or different IP

You need to update both:

```text
1. /lib/firmware/ghrd.core.rbf
2. fabric_config_overlay.dtbo
```

Examples of when the overlay must change:

```text
Your accelerator base address changed.
The IP name changed.
The compatible string changed.
The interrupt number changed.
The SYSID IP is removed.
You added DMA or UIO nodes.
```

Create or edit a new overlay source, for example:

```bash
fabric_config_overlay.dts
```

Compile it on the host PC:

```bash
dtc -@ -I dts -O dtb -o fabric_config_overlay.dtbo fabric_config_overlay.dts
```

Copy files to the board:

```bash
scp new_design.core.rbf root@<BOARD_IP>:/lib/firmware/ghrd.core.rbf
scp fabric_config_overlay.dtbo root@<BOARD_IP>:/boot/devicetree/fabric_config_overlay.dtbo
```

On the board:

```bash
dtbt -r fabric_config_overlay.dtbo -p /boot/devicetree 2>/dev/null
dtbt -a fabric_config_overlay.dtbo -p /boot/devicetree
dmesg | tail -50
```

---

## 21. Example overlay for a simple custom IP

If your custom IP is memory-mapped at offset `0x00010000` inside the `0xF9000000` window, a simple overlay node could look like:

```dts
my_accel_0: my_accel@10000 {
    compatible = "mycompany,my-accel-1.0";
    reg = <0x0 0x00010000 0x0 0x00001000>;
};
```

Full example:

```dts
/dts-v1/;
/plugin/;

/ {
    fragment@0 {
        target-path = "/fpga-region";

        #address-cells = <0x2>;
        #size-cells = <0x2>;

        __overlay__ {
            #address-cells = <0x2>;
            #size-cells = <0x2>;

            ranges = <0x0 0x0 0x0 0xF9000000 0x0 0x00200000>;
            firmware-name = "ghrd.core.rbf";
            config-complete-timeout-us = <30000000>;

            my_accel_0: my_accel@10000 {
                compatible = "mycompany,my-accel-1.0";
                reg = <0x0 0x00010000 0x0 0x00001000>;
            };
        };
    };
};
```

If you want to access it from user space without a custom driver, you may later use UIO, but that requires a suitable `compatible` string and kernel support. For initial testing, SYSID is easier.

---

## 22. Safe reload procedure

Before reconfiguring FPGA fabric:

```bash
# On the board
killall your_fpga_app 2>/dev/null || true

# If using DMA, stop DMA cleanly first.
# If using custom drivers, unload/unbind them first if needed.

dtbt -r fabric_config_overlay.dtbo -p /boot/devicetree 2>/dev/null

cp new_design.core.rbf /lib/firmware/ghrd.core.rbf

dtbt -a fabric_config_overlay.dtbo -p /boot/devicetree

dmesg | tail -50
```

Important:

```text
This is full FPGA fabric reconfiguration, not partial reconfiguration.
All fabric logic is replaced.
Any running software using the old FPGA design may crash or hang if not stopped first.
```

---

## 23. Troubleshooting

### Problem: `quartus_pfg` cannot read `u-boot-spl-dtb.hex`

Error example:

```text
Fail to read hex file .../u-boot-spl-dtb.hex
```

Fix:

```bash
find $TOP_FOLDER/gsrd-socfpga -name "u-boot-spl-dtb.hex" -print
```

Use the real path:

```bash
export SPL_HEX=$(find $TOP_FOLDER/gsrd-socfpga -path "*tmp/deploy/images/agilex7_dk_dev_agm039fes/u-boot-spl-dtb.hex" | head -n 1)

quartus_pfg -c \
  $TOP_FOLDER/agilex7f-ed-gsrd/install/designs/${SOF_BASE}.sof \
  ${RBF_PREFIX}.rbf \
  -o hps_path=$SPL_HEX \
  -o hps=1
```

---

### Problem: `dtbt` command not found

Try direct configfs:

```bash
mount -t configfs none /sys/kernel/config 2>/dev/null || true

mkdir /sys/kernel/config/device-tree/overlays/fpga0
echo fabric_config_overlay.dtbo > /sys/kernel/config/device-tree/overlays/fpga0/path
```

Check:

```bash
dmesg | tail -50
```

---

### Problem: `/lib/firmware/ghrd.core.rbf` missing

Copy it manually:

```bash
scp ghrd_agmf039r47a1e2vr0.core.rbf root@<BOARD_IP>:/lib/firmware/ghrd.core.rbf
```

Then retry:

```bash
dtbt -a fabric_config_overlay.dtbo -p /boot/devicetree
```

---

### Problem: overlay exists but SYSID path is different

Use `find`:

```bash
find /sys -name sysid
```

Then use the discovered path:

```bash
SYSID_DIR=$(find /sys/devices/platform -path "*/sysid" -type d | head -n 1)
echo $SYSID_DIR
ls -lh $SYSID_DIR
cat $SYSID_DIR/id | xargs printf "0x%08x\n"
```

---

### Problem: Ethernet has no IPv4 address

Check:

```bash
ifconfig
ip addr
```

Request DHCP:

```bash
udhcpc -i eth0
```

or:

```bash
dhclient eth0
```

depending on what is installed.

If Ethernet still has no IPv4 address, you can still copy files by mounting the SD card on your host PC or using USB storage.

---

### Problem: BitBake fails after disk-full issue

Clean stale BitBake state:

```bash
cd $TOP_FOLDER/gsrd-socfpga
. ./agilex7_dk_dev_agm039fes-gsrd-build.sh

bitbake -m || true
pkill -f bitbake || true
pkill -f cooker || true

find . \( -name "bitbake.lock" -o -name "bitbake.sock*" \) -delete

bitbake_image
package
```

---

## 24. Minimal command summary

### Host PC: initial build

```bash
export TOP_FOLDER=/home/miahafiz_cyberdeck/quartus261_linuxconf
export MACHINE=agilex7_dk_dev_agm039fes
export HW_TARGET=agm039fes-soc-devkit-oobe-baseline-all
export SOF_BASE=agm039fes_soc_devkit_oobe_baseline
export RBF_PREFIX=ghrd_agmf039r47a1e2vr0
source /opt/altera_pro/26.1/qinit.sh
```

Build hardware:

```bash
cd $TOP_FOLDER/agilex7f-ed-gsrd
make agm039fes-soc-devkit-oobe-baseline-all
```

Generate core RBF:

```bash
cd $TOP_FOLDER
quartus_pfg -c \
  $TOP_FOLDER/agilex7f-ed-gsrd/install/designs/agm039fes_soc_devkit_oobe_baseline_hps_debug.sof \
  ghrd_agmf039r47a1e2vr0.rbf \
  -o hps=1
rm -f ghrd_agmf039r47a1e2vr0.hps.rbf
```

Build Yocto:

```bash
cd $TOP_FOLDER/gsrd-socfpga
. ./agilex7_dk_dev_agm039fes-gsrd-build.sh
bitbake_image
package
```

Generate HPS RBF:

```bash
cd $TOP_FOLDER
export SPL_HEX=$(find $TOP_FOLDER/gsrd-socfpga -path "*tmp/deploy/images/agilex7_dk_dev_agm039fes/u-boot-spl-dtb.hex" | head -n 1)

quartus_pfg -c \
  $TOP_FOLDER/agilex7f-ed-gsrd/install/designs/agm039fes_soc_devkit_oobe_baseline.sof \
  ghrd_agmf039r47a1e2vr0.rbf \
  -o hps_path=$SPL_HEX \
  -o hps=1
```

Program HPS RBF:

```bash
quartus_pgm -c 1 -m jtag -o "p;ghrd_agmf039r47a1e2vr0.hps.rbf"
```

---

### Board Linux: configure FPGA fabric

```bash
ls /sys/class/fpga_manager/
ls -lh /lib/firmware/ghrd.core.rbf
ls -lh /boot/devicetree/fabric_config_overlay.dtbo

dtbt -a fabric_config_overlay.dtbo -p /boot/devicetree
dmesg | tail -50

dtbt -l

SYSID_DIR=$(find /sys/devices/platform -path "*/f9000000.sysid/sysid" -type d | head -n 1)
cat $SYSID_DIR/id | xargs printf "0x%08x\n"
```

Expected:

```text
0xacd5cafe
```

---

## 25. References

- Altera Agilex 7 M-Series HPS GSRD User Guide, release 26.1:
  https://altera-fpga.github.io/rel-26.1/embedded-designs/agilex-7/m-series/hbm2e/ug-gsrd-agx7m-hbm2e/

- Altera Agilex 7 F-Series SoC Fabric Configuration from Linux Example, release 26.1:
  https://altera-fpga.github.io/rel-26.1/embedded-designs/agilex-7/f-series/soc/fabric-config/ug-linux-fabric-config-agx7f-soc/

- GSRD SoCFPGA repository, QPDS26.1_REL_GSRD_PR:
  https://github.com/altera-fpga/gsrd-socfpga/tree/QPDS26.1_REL_GSRD_PR

- Agilex 7 GSRD hardware repository, QPDS26.1_REL_GSRD_PR:
  https://github.com/altera-fpga/agilex7f-ed-gsrd/tree/QPDS26.1_REL_GSRD_PR
