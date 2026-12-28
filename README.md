# Build Scripts

## Dependencies

On Ubuntu :

```sh
sudo apt-get install wget tar make git patch xz-utils gcc bc xxd build-essential bison flex python3 python3-distutils python kmod u-boot-tools
```

## Usage

In the selected folder drop l4t-linux-build.sh and run it.
If needed run `chmod 0755 l4t-linux-build.sh`
```sh
./l4t-linux-build.sh
```

The build files will be stored in the `kernel` directory.
Here's the files you should get after a successfull build:
```txt
uImage
nx-plat.dtimg
modules.tar.gz
```

`modules.tar.gz` holds two GPU drivers:
- `kernel/drivers/gpu/nvgpu/nvgpu.ko` for L4T 32.x userspace. It is loaded by default.
- `nvgpu-r36/nvgpu.ko.r36` for L4T 35.x and 36.x userspace. The package `nvidia-bsp-36-5` loads it.

`linux-headers-4.9.140-l4t` is the content of `/usr/src/linux-headers-4.9.140-l4t`, for building other modules.

`./l4t-linux-build.sh update` gets the newest sources before building. `./l4t-linux-build.sh reset` throws away your own
changes and commits in the source folders before building.

The rest of the files and directory are kept for later builds.
