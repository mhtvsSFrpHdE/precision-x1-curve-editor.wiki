# Knowledge base

## Underclock and power slider
GPU like 1080 Ti come with "Boost". These GPU designed to run as high as possible automatically.  
User who got good cooling system no need to bother overclock in theory.  
There are two sliders could impact this process, one is temperature and one is power.

### Temperature
It's easy to understand that when GPU boost to 1910 MHz and reach 81 °C,  
it will go back to 1897 or lower to expect temperature to go down to safe range.

### Power
This slider control maximum power (TDP) a graphics card can consume.  
For example, 1080 Ti at high load can consume 250W,  
turn down this slider and 1080 Ti will run at 200W or lower,  
in this case, maximum clock speed is limited indirectly.

### When Power comes to underclock
While underclock, all frequency are actually overclocked,  
so you don't want the GPU to run at the highest few clocks,  
you will use your overclocked low frequency to replace your stock high frequency.  
Otherwise, this is not called underclock and just simply overclock.

Try drag power slider to 90%, so GPU won't use highest few clocks and underclock all time.  
Alternatively, set a low temperature target could also do similar thing.

## Nvidia P State
[Nvidia document](https://docs.nvidia.com/gameworks/content/gameworkslibrary/coresdk/nvapi/group__gpupstate.html) mentioned different power states of a GPU.
```
            P-States are GPU active/executing performance capability states.
            They range from P0 to P15, with P0 being the highest performance state,
            and P15 being the lowest performance state. Each P-State, if available,
            maps to a performance level. Not all P-States are available on a given system.
            The definition of each P-States are currently as follow:
            - P0/P1 - Maximum 3D performance
            - P2/P3 - Balanced 3D performance-power
            - P8 - Basic HD video playback
            - P10 - DVD playback
            - P12 - Minimum idle power consumption
```
By default, when running a 3D application, power state will change to p0.  
You will notice that you can only reduce memory clock in a range,  
for example, 5500 to 4500 on 1080 Ti.

User got no control over pstates.  
However, run a CUDA application at background will change pstate to p2,  
even if 3D application is running.  
In this mode, memory clock will down to 4000 and can save even more power.  
Core voltage also got reduced a little bit.  
In P0, when target clock at 708, it will use 0.78V.  
When it comes to P2, target 708 will use 0.718V.

[People on reddit](https://www.reddit.com/r/nvidia/comments/kud4g0/nvidia_cuda_force_p2_state_performance_analysis/) says in this mode,  
memory clocks will be capped to a lower frequency for accuracy.

You can use [abesada GpuRamDrive v0.8](https://github.com/abesada/GpuRamDrive/releases/tag/v0.8) to create a 1 MB GPU drive,  
so you can enter P2 state without actually pay performance cost to do CUDA calculation.  
To prevent Windows keep asking to format GPU drive on start,  
set an image file path before `Mount`, format as FAT,  
`Umount` to save and `Mount` again.

You can use [NVIDIA Power Management](https://forums.guru3d.com/threads/nvidia-power-management-nvpmm-nvidia-power-limit-profile-nvpl-profile.447584) to confirm you're running CUDA P2 state or not.