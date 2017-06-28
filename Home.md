Welcome to the CANLAB wiki!

dtc -O dtb -o BB-DCAN1-00A0.dtbo -b 0 -@ BB-DCAN1-00A0.dts

sudo cp BB-DCAN1-00A0.dtbo /lib/firmware

sudo cp BB-DCAN1-00A0.dtbo /lib/firmware

echo BB-CAN1 > /sys/devices/bone_capemgr.9/slots


cape_enable=capemgr.enable_partno=BB-UART2,BB-CAN1


sudo modprobe can
sudo modprobe can-dev
sudo modprobe can-raw


svn co svn://svn.berlios.de/socketcan/trunk
cd trunk/can-utils/
make

sudo ip link set can0 up type can bitrate 500000
sudo ifconfig can0 up


dtc -O dtb -o BB-DCAN0-00A0.dtbo -b 0 -@ BB-DCAN0-00A0.dts
sudo cp BB-DCAN0-00A0.dtbo /lib/firmware

git clone https://github.com/derekmolloy/boneDeviceTree.git
cd boneDeviceTree/DTSource3.8.13/

echo BB-CAN1 > /sys/devices/bone_capemgr.9/slots