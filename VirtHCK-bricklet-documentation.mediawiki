=== About VirtHCK bricklet ===
VirtHCK bricklet is a set of Bourne shell scripts for running Microsoft HCK (Hardware Certification Kit) tests for VirtIO guest drivers. It creates isolated virtual network environment for HCK Studio (Controller) and HCK Client virtual machines (VMs) running on top of QEMU-KVM and allows to run all kind of HCK tests in automated manner.
=== VirtHCK Initial Setup ===
1. Create QEMU VM for Studio (Controller).
2. Create two QEMU VM for VM clients.
3. Checkout VirtHCK bricklet.
4. Move the images created in p.1 p.2 to images/ directory in VirtHCK root.
5. Update STUDIO_IMAGE/CLIENT1_IMAGE/CLIENT2_IMAGE variables in hck_setup.cfg.
6. Run VirtHCK Setup by: sudo ./qemu_hck/hck.sh.
7. Install Microsoft HCK Studio and Clients software according to Microsoft documentation [Windows HCK Getting Started](http://msdn.microsoft.com/en-us/library/windows/hardware/jj123537.aspx) and following  "Checklist for a new client VM" guidelines
