**Prerequisites:**
* Rocm-compatible GPU
* Upstream amdgpu driver (radeon is not supported)
* rocm libraries 2.2 (newer ones will not work)
* Debian flavor (Arch-based distros should have a supported AUR)

**Editing /etc/apt/sources.list with**

`deb [trusted=yes] http://repo.radeon.com/rocm/apt/2.2 xenial main`

**Installing rocm libraries**

`sudo apt update`

`sudo apt install rocm-libs `

**Adding udev rule**

`echo 'SUBSYSTEM=="kfd", KERNEL=="kfd", TAG+="uaccess", GROUP="video"' | sudo tee /etc/udev/rules.d/70-kfd.rules`

**adding yourself to video group**

`sudo gpasswd -a $USER video`

should be enough

**Utilities**
[https://github.com/RadeonOpenCompute/Experimental_ROC](https://github.com/RadeonOpenCompute/Experimental_ROC)