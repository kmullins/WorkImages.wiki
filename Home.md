
**Configure Bridged Network for VMWare Workstation**

When configuring a VMware Workstation 12 for use with the i2b2-quickstart configuration, we identified some inconsistencies when using a Network NAT configuration, and recommend using a Network “Bridged Connection directly to the physical network” configuration.

**Configure Bridged Networking VMWare Virtual Machine**
To configure bridged networking for a new virtual machine, select Customize Hardware when you run the New Virtual Machine wizard.
Procedure:
Select the virtual machine and select VM > Settings.
On the Hardware tab, select Network Adapter.
Select **Bridged: Connected directly to the physical network**.
Click OK to save your changes.
![Image Alt](https://raw.github.com/kmullins/WorkImages/master/vm-net.jpg)

If you use the virtual machine on a laptop or other mobile device, select **Replicate physical network connection state.**
This setting causes the IP address to be renewed when you move from one wired or wireless network to another.


Configuration example:

![Image Alt](https://raw.github.com/kmullins/WorkImages/master/Vm-config.jpg)
