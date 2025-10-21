# stm32mp-manifest

- `mkdir yocto-stm32mp`
- `cd yocto-stm32mp`
- `repo init -u https://github.com/OneKiwiEmbedded/stm32mp-manifest -b mickledore -m mp13-mickledore-mp1-v24.03.13.xml`
- `repo sync -j8`
- `DISTRO=openstlinux-weston MACHINE=onekiwi source layers/meta-st/scripts/envsetup.sh build`
- `bitbake st-image-weston`