# Agilex 7 M-Series FES Runtime Bitstream Configuration: Quick Commands

Board:

```text
DK-DEV-AGM039FES
MACHINE=agilex7_dk_dev_agm039fes
Quartus=/opt/altera_pro/26.1/
```

## Host PC variables

```bash
export TOP_FOLDER=/home/miahafiz_cyberdeck/quartus261_linuxconf
export MACHINE=agilex7_dk_dev_agm039fes
export HW_TARGET=agm039fes-soc-devkit-oobe-baseline-all
export SOF_BASE=agm039fes_soc_devkit_oobe_baseline
export RBF_PREFIX=ghrd_agmf039r47a1e2vr0
source /opt/altera_pro/26.1/qinit.sh
```

## Generate core RBF

```bash
cd $TOP_FOLDER

quartus_pfg -c \
  $TOP_FOLDER/agilex7f-ed-gsrd/install/designs/${SOF_BASE}_hps_debug.sof \
  ${RBF_PREFIX}.rbf \
  -o hps=1

rm -f ${RBF_PREFIX}.hps.rbf
```

Output:

```text
ghrd_agmf039r47a1e2vr0.core.rbf
```

## Build Yocto

```bash
cd $TOP_FOLDER/gsrd-socfpga
. ./agilex7_dk_dev_agm039fes-gsrd-build.sh
bitbake_image
package
```

## Generate HPS RBF

```bash
cd $TOP_FOLDER

export SPL_HEX=$(find $TOP_FOLDER/gsrd-socfpga -path "*tmp/deploy/images/agilex7_dk_dev_agm039fes/u-boot-spl-dtb.hex" | head -n 1)

quartus_pfg -c \
  $TOP_FOLDER/agilex7f-ed-gsrd/install/designs/${SOF_BASE}.sof \
  ${RBF_PREFIX}.rbf \
  -o hps_path=$SPL_HEX \
  -o hps=1
```

Output:

```text
ghrd_agmf039r47a1e2vr0.hps.rbf
```

## Program HPS RBF by JTAG

```bash
quartus_pgm -c 1 -m jtag -o "p;ghrd_agmf039r47a1e2vr0.hps.rbf"
```

## Board Linux: activate fabric bitstream

```bash
ls /sys/class/fpga_manager/
ls -lh /lib/firmware/ghrd.core.rbf
ls -lh /boot/devicetree/fabric_config_overlay.dtbo

dtbt -a fabric_config_overlay.dtbo -p /boot/devicetree

dmesg | tail -50
dtbt -l
```

Expected log:

```text
fpga_manager fpga0: writing ghrd.core.rbf to Stratix10 SOC FPGA Manager
```

## Board Linux: check SYSID

```bash
SYSID_DIR=$(find /sys/devices/platform -path "*/f9000000.sysid/sysid" -type d | head -n 1)

echo $SYSID_DIR
cat $SYSID_DIR/id
cat $SYSID_DIR/id | xargs printf "0x%08x\n"
```

Expected:

```text
0xacd5cafe
```

## Change bitstream later

Host PC:

```bash
source /opt/altera_pro/26.1/qinit.sh

export NEW_SOF=/path/to/your_new_design.sof

quartus_pfg -c $NEW_SOF new_design.rbf -o hps=1

scp new_design.core.rbf root@<BOARD_IP>:/lib/firmware/ghrd.core.rbf
```

Board:

```bash
dtbt -r fabric_config_overlay.dtbo -p /boot/devicetree 2>/dev/null
dtbt -a fabric_config_overlay.dtbo -p /boot/devicetree
dmesg | tail -50
```
