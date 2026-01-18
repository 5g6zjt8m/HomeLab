# 2025-11-01_NewHostAgain

### What I achieved:
- Completely redesigned my original 2 laptops + KVM setup.
- I built a new PC with two GPUs.
- Installed Arch Linux manually.
- Configured Virtual Machine Manager and Looking Glass for full dGPU passthrough to a Windows VM.

### I did this through:
- Exploring options for quickly swapping USB + monitor inputs between a laptop and desktop.
- Carefully picking out desktop components, ensuring compatibilty. Critically, PCIe lane bandwidth.
- RTFM

## Moving away from two laptops

My original setup looked like this:

![2Laptop](/Entries/2025-11-01_NewHostAgain/2Laptop.jpg)

I was using a [KVM specifically designed to be used with two laptops](https://www.avaccess.com/products/idock-c20-kvm-switch-docking-station/), and this worked fine. Super easy one button click to swap between work and personal machines. This also maintained high portability with a single USB C cable connected to each laptop. 

A compatibility issue was only being able to run the monitors at 1440p 120hz instead of 144hz (HDMI), but it wasn't that big of a deal. I didn't have a spare charging cable for my work laptop, but I did still have a TB4 dock with decent PD.

Deciding on this docking station took a ton of research. I wanted to be certain there were no bandwidth bottlenecks when trying to push so many pixels out of a single port on each laptop.

I used this setup for a couple months. Ultimately, a completely different issue was wearing on me. I was very tired of booting into Windows for CAD, Adobe, and whatever else was incompatible. I was also not very impressed by the 4070 mobile GPU as it was quite weak for 1440p 144hz.

### Designing a new setup

I created this diagram as a plan to execute:

![1Laptop1Desktop](/Entries/2025-11-01_NewHostAgain/1Laptop1Desktop.jpg)

Instead of needing a full on KVM for monitor output, I could instead use a USB switch. One button tap to swap USB inputs between devices, single type C cable plugged into each. Display output is handled by the PC and the TB4 docking station. A setup like this would not be possible with two laptops because they did not have multiple display outputs (unless maybe you started getting into type C adapters). A USB switch is also less than half the cost of one of those KVMs. 

Once I knew this setup was feasible, I began researching parts.

## Building a new desktop

I knew that I wanted to continue running Linux as my primary OS and build out a VM for GPU passthrough, which would require a second GPU. It is possible to configure full passthrough with one GPU, but you'd need to unload your desktop environment every time you wanted to pass it through and defeat the convenience of not needing to reboot. Another option would've been to use the iGPU from the CPU for the OS and pass the GPU through, not needing to reload the DE. However, I still wanted to game on Linux for the most part. This meant the solution would be to have two GPUs. One for Linux, one for the Windows VM.

I also wanted maximum Linux compatibility, so I'd go with AMD for the CPU and primary GPU. The second GPU would be Nvidia since it's super easy to single out it's driver and blacklist it in the VFIO config. This would force it to only work for passthrough.

### Buying the parts

I settled on these parts, picking them all myself:

![pcpartpicker](/Entries/2025-11-01_NewHostAgain/pcpartpicker.png)

The 3060 LHR was used, CPU was open box. I managed to buy 64GB of DDR5 for $120 locally in November 2025. The seller bought it months prior, tried to stick it in his DDR4 board, realized it didn't fit, then sold it to me. Feels like I made out like a bandit during the great RAM shortage.

Two drives are optimal for dual booting, although I will very rarely be booting into Windows now. Pretty much only needed for AAA gaming, which I don't do much of.

It was a bit difficult finding a PSU that had enough PCIe power, but this one worked perfectly.

Picking the motherboard was the most difficult. There are few motherboards out there that support two PCIe x16 or x8 lanes to the CPU, and is critical to the performance of multiple GPUs.

### Assembly

It came together pretty simply. I will say I absolutely hate the wireless RGB controller garbage for these fans. GPUs were a tight fit, but there is ample room between them for good enough airflow. Also, they will basically never both be fully utilized at the same time. I did not account for the length of the second GPU though. It barely slots in, kind of cramming into the front panel headers.

![newhost](/Entries/2025-11-01_NewHostAgain/newhost.JPEG)

## Installing and configuring Arch Linux

![fastfetch](/Entries/2025-11-01_NewHostAgain/fastfetch.png)

I had tried out the ```archinstall``` script in a VM and was pleased with how simple it worked. I fully intended to do this on the new machine. Naturally, the script refused to work correctly and I was forced to install Arch manually. A little time consuming being the first time, but ultimately not that bad. Should my install implode after a ```pacman -Syu```, I will probably end up going with something like EndeavourOS simply for the time savings. I chose KDE, though I had been using gnome for quite a while since I was coming from Ubuntu.

Configuring GPU passthrough was also not too bad, there are great tutorials out there. One thing I did not account for was needing to have a physical output for the 3060. I just hooked up another HDMI cable to my monitor and plugged it in. Looking Glass works almost flawlessly. The only issue is that if I boot the VM without physically displaying the 3060 output on my monitor, Looking Glass will refuse to connect.

I think it will be wise to create a RescueZilla image once a month or so. I'll explore what my options are for automating something like this, though I don't have high hopes since the disk needs to be unmounted.