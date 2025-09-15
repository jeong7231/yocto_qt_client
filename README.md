# meta-drone (Raspberry Pi 4 · Qt5/Wayland · Yocto kirkstone)
- 라즈베리파이 4용 Qt5 Wayland GUI 이미지를 Yocto로 빌드
- `mybundle` 레시피가 `/opt/mybundle/Intel_AI_Qt/.` 경로로 어플리케이션을 설치한다.
- QSQLITE를 사용하도록 Qt/SQLite 구성도 포함한다.

# 레이어 추가
```bash
mkdir -p ~/yocto_ws && cd ~/yocto_ws
```
```bash
git clone -b kirkstone https://git.yoctoproject.org/poky
git clone -b kirkstone https://git.openembedded.org/meta-openembedded
git clone -b kirkstone https://github.com/meta-qt5/meta-qt5.git
git clone -b kirkstone https://github.com/agherzan/meta-raspberrypi.git
```

# `meta-drone/conf/layer.conf`

```bash
BBPATH .= ":${LAYERDIR}"
BBFILES += "${LAYERDIR}/recipes-*/*/*.bb ${LAYERDIR}/recipes-*/*/*.bbappend"

BBFILE_COLLECTIONS += "meta-drone"
BBFILE_PATTERN_meta-drone = "^${LAYERDIR}/"
BBFILE_PRIORITY_meta-drone = "10"

LAYERSERIES_COMPAT_meta-drone = "kirkstone"
```

# `poky/build/conf/local.conf`

```bash
MACHINE = "raspberrypi4"
RPI_USE_VC4GRAPHICS = "1"
GPU_MEM = "128"

DISTRO_FEATURES:append = " wayland pulseaudio wifi bluetooth"
EXTRA_IMAGE_FEATURES += " ssh-server-openssh"
EXTRA_IMAGE_FEATURES += " debug-tweaks"

RPI_EXTRA_CONFIG += "gpu_mem=128\n"
RPI_EXTRA_CONFIG += "dtoverlay=vc4-kms-dsi-7inch\n"
RPI_EXTRA_CONFIG += "dtoverlay=vc4-kms-v3d\n"
RPI_EXTRA_CONFIG += "dtparam=i2c_arm=on\n"

DISTRO_FEATURES:append = " wayland opengl"
PACKAGECONFIG:append:pn-qtbase = " wayland-egl eglfs kms"
PACKAGECONFIG:remove:pn-qtbase = " xcb"
PACKAGECONFIG:append:pn-qtbase = " sql-sqlite"
```

# `poky/build/conf/bblayers.conf`

```bash
# POKY_BBLAYERS_CONF_VERSION is increased each time build/conf/bblayers.conf
# changes incompatibly
POKY_BBLAYERS_CONF_VERSION = "2"

BBPATH = "${TOPDIR}"
BBFILES ?= ""

BBLAYERS ?= " \
  /home/ubuntu/yocto_ws/poky/meta \
  /home/ubuntu/yocto_ws/poky/meta-poky \
  /home/ubuntu/yocto_ws/poky/meta-yocto-bsp \
  /home/ubuntu/yocto_ws/meta-openembedded/meta-oe \
  /home/ubuntu/yocto_ws/meta-openembedded/meta-networking \
  /home/ubuntu/yocto_ws/meta-openembedded/meta-python \
  /home/ubuntu/yocto_ws/meta-openembedded/meta-multimedia \
  /home/ubuntu/yocto_ws/meta-qt5 \
  /home/ubuntu/yocto_ws/meta-raspberrypi \
  /home/ubuntu/yocto_ws/meta-drone \
  "
```

# `mybundle.bb`

```bash
SUMMARY = "Bundle AiotClient (no host blobs)"
LICENSE = "MIT"
LIC_FILES_CHKSUM = "file://${COMMON_LICENSE_DIR}/MIT;md5=0835ade698e0bcf8506ecda2f7b4f302"

SRC_URI = "file://mydir/"
S = "${WORKDIR}/mydir"

DEPENDS += "chrpath-native"
RDEPENDS:${PN} += "qtbase qtbase-plugins qtwayland qtwayland-plugins qtmultimedia qtsvg sqlite3"
RDEPENDS:${PN} += "qtdatavis3d"
inherit chrpath

do_install() {
    appdir="${D}/opt/mybundle/Intel_AI_Qt"
    srcdir="${S}/Intel_AI_Qt"

    install -d "${appdir}"

    [ -f "${srcdir}/AiotClient" ] && install -m 0755 "${srcdir}/AiotClient" "${appdir}/"

    [ -d "${srcdir}/Images" ] && cp -R --no-preserve=ownership "${srcdir}/Images" "${appdir}/"
    [ -d "${srcdir}/mp3" ]    && cp -R --no-preserve=ownership "${srcdir}/mp3"    "${appdir}/"
    [ -f "${srcdir}/aiot.db" ] && install -m 0644 "${srcdir}/aiot.db" "${appdir}/"

    rm -rf "${appdir}/lib" "${appdir}/plugins" "${appdir}/AioClient_AppDir" "${appdir}/build" || true

    chown -R root:root "${D}/opt/mybundle"
    find "${D}/opt/mybundle" -type d -exec chmod 0755 {} \;
    find "${D}/opt/mybundle" -type f -exec chmod 0644 {} \;
    [ -f "${appdir}/AiotClient" ] && chmod 0755 "${appdir}/AiotClient"
}

FILES:${PN} += "/opt/mybundle/Intel_AI_Qt/*"
```

# `drone-qt5-image.bb`

```bash
SUMMARY = "RPi4 Qt5 Wayland image for Drone GUI"
LICENSE = "MIT"

inherit core-image
require recipes-graphics/images/core-image-weston.bb

DISTRO_FEATURES:append = " wayland opengl pulseaudio"

IMAGE_INSTALL:append = " \
  weston weston-init libinput evtest \
  qtbase qtbase-plugins qtdeclarative qtquickcontrols2 \
  qtwayland qtwayland-plugins qtmultimedia qtsvg \
  sqlite3 \
  gstreamer1.0-plugins-base gstreamer1.0-plugins-good \
  alsa-utils pulseaudio \
  connman connman-client wpa-supplicant linux-firmware-bcm43455 \
  tzdata chrony \
  qtdatavis3d \
  mybundle \
"
```

# `qtbase_%.bbappend`

```bash
PACKAGECONFIG:append:pn-qtbase = " sql-sqlite"
```

# 빌드
```bash
cd ~/yocto_ws/poky

source oe-init-build-env

bitbake drone-qt5-image

cd ./tmp/deploy/images/raspberrypi4

bzcat drone-qt5-image-raspberrypi4*.wic.bz2 | sudo dd of=/dev/sdc bs=4M status=progress conv=fsync
```

# 실행
```sh
./AiotClient -platform wayland
```