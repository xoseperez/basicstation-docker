# LoRa Basics™ Station for Docker

This project deploys a LoRaWAN gateway with Basics™ Station Packet Forward protocol using Docker. It runs on a PC, a Raspberry Pi or a Compute Module with SX1301, SX1302, SX1303 or SX1308 LoRa concentrators (e.g. RAK831, RAK833, RAK2245, RAK2246, RAK2247, RAK2287, RAK5146, Seeed WM1302 and IMST iC880a among others).

## Table of Contents

- [Introduction](#introduction)
- [Tags and platforms](#tags-and-platforms)
    - [Base image](#base-image)
- [Requirements](#requirements)
    - [Hardware](#hardware)
        - [LoRa Concentrators](#lora-concentrators)
    - [Software](#software)
- [Installing docker & docker compose on the OS](#installing-docker--docker-compose-on-the-os)
- [Deploy the code](#deploy-the-code)
    - [Via docker-compose](#via-docker-compose)
    - [Build the image not required](#build-the-image-not-required)
- [Configure the Gateway](#configure-the-gateway)
    - [Basics™ Station Service Variables](#basics-station-service-variables)
    - [Define your MODEL & DESIGN](#define-your-model--design)
    - [Get the EUI of the Gateway](#get-the-eui-of-the-gateway)
    - [CUPS and LNS protocols](#cups-and-lns-protocols)
    - [Configure your gateway with The Things Stack CE TTNv3](#configure-your-gateway-with-the-things-stack-ce-ttnv3)
    - [Autoprovision your gateway on TTN or TTI](#autoprovision-your-gateway-on-ttn-or-tti)
    - [Configure your gateway with ChirpStack v4](#configure-your-gateway-with-chirpstack-v4)
    - [Configure your gateway with Actility ThingPark Community](#configure-your-gateway-with-actility-thingpark-community)
    - [Configure your gateway with AWS LNS](#configure-your-gateway-with-aws-lns)
    - [Advanced configuration](#advanced-configuration)
    - [Running with less privileges](#running-with-less-privileges)
    - [Using secrets](#using-secrets)
    - [Check the configuration without a radio](#check-the-configuration-without-a-radio)
    - [Auto-discover](#auto-discover)
    - [Find the concentrator](#find-the-concentrator)
    - [Raspberry Pi 5](#raspberry-pi-5)
    - [Multiple GPIO chips](#multiple-gpio-chips)
    - [Whitelisting](#whitelisting)
- [Troubleshoothing](#troubleshoothing)
    - [Known issues](#known-issues)
    - [Connect to a concentrator remotely](#connect-to-a-concentrator-remotely)
- [Releases](#releases)
- [Parsers](#parsers)
- [Attribution](#attribution)
- [License](#license)


## Introduction

Deploy a LoRaWAN gateway running the Basics™ Station Semtech Packet Forward protocol in a docker container.  The Basics™ Station protocol enables the LoRa gateways with a reliable and secure communication between the gateways and the cloud and it is becoming the standard Packet Forward protocol used by most of the LoRaWAN operators.

Main features:

* Support for AMD64 (x86_64), ARMv8 and ARMv7 architectures.
* Support for SX1301 SPI concentrators.
* Support for SX1302 and SX1303 SPI and USB (CoreCell) concentrators.
* Support for SX1308 SPI and SX1308 USB (PicoCell) concentrators.
* Support for multiple concentrators on the same device (using one Basics™ Station for Docker service).
* Compatible with The Things Stack (Comunity Edition / TTNv3) or Chirpstack LNS amongst others.
* CUPS & LNS protocol configuration supported
* Gateway autoprovision for TTS servers (TTI or TTN)
* Almost one click deploy with auto-discover features and at the same time highly configurable.

Based on Semtech's [Basics™ Station](https://github.com/lorabasics/basicstation/) code.

This project is available on Docker Hub (https://hub.docker.com/r/xoseperez/basicstation) and GitHub (https://github.com/xoseperez/basicstation-docker).

This project has been tested with The Things Stack Community Edition (TTSCE or TTNv3).


## Tags and platforms

Each release is one multi-architecture image for `linux/amd64`, `linux/arm64` and `linux/arm/v7`. Docker pulls the right one for your machine.

Releases are tagged with this repository's version:

Tag | Points to
------------ | -------------
`v3.0.0` | That release. It never changes.
`v3.0`, `v3`, `latest` | The newest release.
`v2` | `v2.9.0`, the last Debian-based release. It no longer moves.

These older tags stay on Docker Hub as they are, and are no longer updated:

* the per-architecture tags `armv7hf-latest`, `aarch64-latest` and `amd64-latest`;
* the commit tags (like `622a727`).

If you use one of them, move to `latest`, `v3` or a version tag to keep getting fixes. The startup banner shows the image version, the Basics™ Station version it packages and the base image.

### Base image

From `v3.0.0` the image is built on **Alpine Linux 3.24** (musl libc). Earlier images, up to `v2.9.0`, used Debian 12 (bookworm). Alpine 3.24's main repository has security support until **2028-06-01**. `libgpiod` comes from its community repository, which gets fixes only until the next Alpine release, so the base is bumped when that release ships.

> **Breaking change for images built on top of this one.** If your Dockerfile starts `FROM xoseperez/basicstation` and installs packages, use `apk add` instead of `apt-get install`. Binaries built against glibc don't run on it. `latest` moves to the Alpine image with `v3.0.0`. `v2` stays on `v2.9.0`, the last Debian-based release.


## Requirements

### Hardware

As long as the host can run docker containers, the Basics™ Station for Docker service can run on:

* AMD64: most PCs out there
* ARMv8: Raspberry Pi 3/4/5, 400, Compute Module 3/4, Zero 2 W,...
* ARMv7: Raspberry Pi 2,...

Resetting SPI concentrators through `libgpiod` (the default) needs Linux 5.10 or newer on the host, which added the GPIO interface libgpiod 2 uses. Containers share the host's kernel. On older kernels the service uses sysfs instead and says so in its summary (see `USE_LIBGPIOD`). Raspberry Pi OS has shipped newer kernels since 2021.

> **NOTE**: you will need an OS in the host machine, for some SBC like a Raspberry Pi that means and SD card with an OS (like Rasperry Pi OS) flashed on it.


#### LoRa Concentrators

Tested LoRa concentrators:

* SX1301 (only SPI)
  * [RAK831 Concentrator](https://store.rakwireless.com/products/rak831-gateway-module)
  * [RAK833 Concentrator](https://store.rakwireless.com/products/rak833-gateway-module)
  * [RAK2245 Pi Hat](https://store.rakwireless.com/products/rak2245-pi-hat)
  * [RAK2247 Concentrator](https://store.rakwireless.com/products/rak2247-lpwan-gateway-concentrator-module)
  * [IMST iC880a Concentrator](https://shop.imst.de/wireless-modules/lora-products/8/ic880a-spi-lorawan-concentrator-868-mhz)
  * [Dragino PG1301](https://www.dragino.com/products/lora/item/149-lora-gps-hat.html)
* SX1302 (SPI or USB)
  * [RAK2287 Concentrator](https://store.rakwireless.com/products/rak2287-lpwan-gateway-concentrator-module)
  * [Seeed WM1302 Concentrator](https://www.seeedstudio.com/WM1302-LoRaWAN-Gateway-Module-SPI-EU868-p-4889.html)
  * [Dragino PG1302 Concentrator](https://www.dragino.com/products/lora/item/223-pg1302.html)
  * [Elecrow LR1302 Concentrator](https://www.elecrow.com/lr1302-lorawan-gateway-module-spi-eu868-sx1302-long-range-gateway-module-support-8-channels.html)
* SX1303 (SPI or USB)
  * [RAK5146 Concentrator](https://store.rakwireless.com/collections/wislink-lpwan/products/wislink-lpwan-concentrator-rak5146)
  * [RAK5166 Concentrator](https://store.rakwireless.com/products/rak5166-rak5167-concentrator-card-m-2-form-factor-innovation-for-lorawan-applications-sx1303-lora-core-usb-gps-lbt)
  * [RAK5167 Concentrator](https://store.rakwireless.com/products/rak5166-rak5167-concentrator-card-m-2-form-factor-innovation-for-lorawan-applications-sx1303-lora-core-usb-gps-lbt)
* SX1308 (SPI or USB)
  * [RAK2246 Concentrator](https://store.rakwireless.com/collections/wisgate-developer/products/rak7246-lpwan-developer-gateway)
  * [RAK2247-1308 Concentrator](https://store.rakwireless.com/products/rak2287-lpwan-gateway-concentrator-module)
  * [MikroTik R11e-LoRa8 Concentrator](https://mikrotik.com/product/r11e_lr8)

> **NOTE**: Other concentrators might also work. If you manage to make this work with a different setup, report back :)

> **NOTE**: The Basics™ Station project is not compatible with SX1301 USB LoRa concentrators. This means that you won't be able to use it with a RAK2247-USB.

> **NOTE**: SPI concentrators in MiniPCIe form factor will require a special Hat or adapter to connect them to the SPI interface in the SBC. USB concentrators in MiniPCIe form factor will require a USB adapter to connect them to a USB2/3 socket on the PC or SBC. Other form factors might also require an adaptor for the target host.


### Software

If you are going to use docker to deploy the project, you will need:

* An OS running your host (Linux or MacOS for AMD64 systems, Raspberry Pi OS, Ubuntu OS for ARM,...)
* Docker (and optionally docker-compose) on the machine (see below for installation instructions)

You will also need:

* An LNS (you can use a free a TTN account [here](https://console.cloud.thethings.network/))
* [balenaEtcher](https://balena.io/etcher) to burn the OS image on the SD card of eMMC for SBC if you have not already done so

Once all of this is ready, you are able to deploy this repository following instructions below.


## Installing docker & docker compose on the OS

If you are going to run this project directly using docker then you will need to install docker on the OS first. Instruction on how to install docker can be found in the official documentation here: https://docs.docker.com/engine/install/. Below you have a summary of the steps required to install it using the convenience script provided by docker:

```
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker ${USER}
newgrp docker
sudo systemctl enable docker
```

Once done, you should be able to check the instalation is alright by testing:

```
docker --version
```

Note than on previous versions of docker, compose was a 3rd party utility you had to install manually (`sudo pip3 install docker-compose`).

## Deploy the code

### Via docker-compose

You can use the `docker-compose.yml` file below to configure and run your instance of Basics™ Station for Docker connected to TTNv3:

```
version: '2.0'

services:

  basicstation:
    image: xoseperez/basicstation:latest
    container_name: basicstation
    restart: unless-stopped
    privileged: true
    network_mode: host      # required to read main interface MAC instead of virtual one
    environment:
      MODEL: "SX1303"
      TC_KEY: "..."         # Copy here your API key from the LNS
```

Modify the environment variables to match your setup. You will need a gateway key (`TC_KEY` variable above) to connect it to your LoRaWAN Network Server (LNS). If you want to do it beforehand you will need the Gateway EUI. Check the `Get the EUI of the Gateway` section below to know how. Otherwise, check the logs messages when the service starts to know the Gateway EUI to use.

Once you have it configured deploy the service via:

```
docker compose up
```

It will show you the service log as it boots and starts receiving packages. You can `Ctrl+C` to stop it. To run it in the background (once you check everything works OK) just do:

```
docker compose up -d
```

Since the `restart` property in the `docker-compose.yml` file is set to `unless-stopped` the machine will start the container every time it reboots. To stop the container just type (while in the same folder):

```
docker compose down
```

or

```
docker stop basicstation
```

### Build the image (not required)

In case you can not pull the already built image from Docker Hub or if you want to customize the code, you can build it with the [buildx extension](https://docs.docker.com/buildx/working-with-buildx/) of docker. This builds it for one platform and loads it into your local docker:

```
docker buildx bake -f docker-bake.hcl --load --set '*.platform=linux/arm64'
```

Use `linux/arm64` for an ARMv8 64-bit machine (like a Raspberry Pi 4 or 5), `linux/arm/v7` for ARMv7 or `linux/amd64` for a PC. Once built (it will take some minutes), the image is `xoseperez/basicstation:dev`: use that name in your `docker-compose.yml` file. Building for a platform other than your machine's needs QEMU emulation installed in docker.

The default build is the `stdn` variant that supports multiple radios. In case you want to build the `std` variant you can do it like this:

```
VARIANT=std docker buildx bake -f docker-bake.hcl --load --set '*.platform=linux/arm64'
```

Without `--set '*.platform=...'` it builds all three platforms. To push them as one multi-architecture image to your own registry, set `REGISTRY` and use `--push` instead of `--load` (the default registry is `xoseperez/basicstation`, which you can't push to):

```
REGISTRY="registry.example.com/basicstation" docker buildx bake -f docker-bake.hcl --push
```

To check a built image without any radio hardware, run the smoke test from the repository folder. It needs `docker`, `jq` and `openssl`, and takes a couple of minutes on your machine's own platform:

```
./smoke-test.sh xoseperez/basicstation:dev linux/amd64
```

## Configure the Gateway


### Basics™ Station Service Variables

These variables you can set them under the `environment` tag in the `docker-compose.yml` file or using an environment file (with the `env_file` tag). Only `MODEL` and `TC_KEY` are mandatory.

Variable Name | Value | Description | Default
------------ | ------------- | ------------- | -------------
**`MODEL`** | `STRING` | Concentrator model (see `Define your MODEL` section below) or `AUTO` | If undefined or `AUTO` it will trigger auto-discover
**`INTERFACE`** | `SPI`, `USB`, `NET` or `AUTO` | Concentrator interface. Set to `AUTO` to use with auto-discover feature. | If `MODEL` is defined it will get the interface type from it if possible, defaults to `AUTO` if the auto-discover feature is enabled or `SPI` otherwise.
**`DESIGN`** | `V2`, `PICOCELL` or `CORECELL` | Concentrator design version | A fair guess will be done based on `MODEL` and `INTERFACE`
**`DEVICE`** | `STRING` or `AUTO` | Where the concentrator is connected to. Set to `AUTO` for auto-discover. | `/dev/spidev0.0` for SPI concentrators, `/dev/ttyUSB0` or `/dev/ttyACM0` for USB concentrators, the host IP port 3333 for `NET` connections
**`SPI_SPEED`** | `INT` | Speed of the SPI interface | 2000000 (2MHz) for SX1301 concentrators, 8000000 (8Mhz) for the rest
**`CLKSRC`** | `INT` | Radio index that provides clock to concentrator | 1 for SX1301 concentradors, 0 for the rest 
**`USE_LIBGPIOD`** | `INT` | Use `sysfs` (0) or `libgpiod` (1) to manage the GPIOs. libgpiod needs Linux 5.10 or newer on the host: setting 1 on an older kernel stops the service with an error | 1 on Linux 5.10 or newer, otherwise 0
**`GPIO_CHIP`** | `STRING` | Default GPIO ID to use when using libgpiod (used for both reset and enable if the specific variables are not defined) | The first gpiochip labelled `pinctrl` (the SoC's GPIO block on a Raspberry Pi). If there is none and none is set, the concentrator is not reset, and the reset script prints a warning saying so
**`RESET_GPIO_CHIP`** | `STRING` | Override GPIO chip used for reset operations (e.g. separate gpiochip on boards with multiple pinctrl devices) | Falls back to `GPIO_CHIP`
**`ENABLE_GPIO_CHIP`** | `STRING` | Override GPIO chip used for power enable operations (e.g. separate gpiochip on boards with multiple pinctrl devices) | Falls back to `GPIO_CHIP`
**`RESET_GPIO`** | `INT` | GPIO number that resets (Broadcom pin number, if not defined it's calculated based on the `RESET_PIN`) | 17
**`POWER_EN_GPIO`** | `INT` | GPIO number that enables power (by pulling HIGH) to the concentrator (Broadcom pin number). 0 means no required. | 0
**`POWER_EN_LOGIC`** | `INT` | If `POWER_EN_GPIO` is not 0, the corresponding GPIO will be set to this value | 1
**`GATEWAY_EUI`** | `STRING` | Gateway EUI to use. A `routerid` in your own `station.conf` takes precedence, because that is the EUI station uses | Autogenerated from `GATEWAY_EUI_SOURCE` if defined, otherwise in order from: `eth0`, `wlan0`, `usb0`, `eth1`, then the interface that received the most traffic (never loopback)
**`GATEWAY_EUI_SOURCE`** | `STRING` | Network interface to generate the EUI from when `GATEWAY_EUI` is not defined, or `chip` for SX1302/3 chips to get the EUI from the radio chip. If the interface does not exist, a warning is shown and the default order is used | `eth0`, `wlan0`, `usb0`, `eth1`, then the busiest interface
**`HAS_GPS`** | 0 or 1 | Set to 0 to disable onbard GPS | `0`, if `GPS_DEV` is defined and exists it will be set to `1` by default
**`GPS_DEV`** | `STRING` | Where the GPS is connected to. Don't set it if you don't know what this means | `/dev/ttyAMA0` or `/dev/i2c-1` for known models
**`TTS_REGION`** | `STRING` | Region of the TTNv3 server to use | ```eu1```
**`TTS_TENANT`** | `STRING` | Tenant you are using (only if using TTI) | (empty)
**`SERVER`** | `STRING` | Host machine that hosts the LNS | Automatically created based on `TTS_REGION` for TTN or `TTS_TENANT` and `TTS_REGION` for TTI
**`TLS_SNI`**| `true` or `false` | Server name indication (SNI) check | `true`
**`TC_URI`** | `STRING` | LoRaWAN Network Server to connect to | Automatically created based on `SERVER`
**`TC_TRUST`** | `STRING` | CA certificate(s) for the server. Every certificate in it is kept | The system CA bundle in the image
**`TC_CRT`** | `STRING` | Client certificate, or its chain (only if required by the server) | 
**`TC_KEY`** | `STRING` | Unique gateway key or client key used to connect to the LNS | 
**`USE_CUPS`** | 0 or 1 | Set to 1 to force CUPS even without a CUPS_KEY variable or cups.key file | 0
**`CUPS_URI`** | `STRING` | CUPS Server to connect to | Automatically created based on `SERVER`
**`CUPS_TRUST`** | `STRING` | CA certificate(s) for the CUPS server. Every certificate in it is kept | The system CA bundle in the image
**`CUPS_CRT`** | `STRING` | Client certificate, or its chain (only if required by the server) | 
**`CUPS_KEY`** | `STRING` | Unique gateway key or client key used to connect to the CUPS server |
**`GATEWAY_PREFIX`** | `STRING` | Prefix to autogenerate GATEWAY_ID for TTS/TTI/TTN autoprovision | `eui`
**`GATEWAY_ID`** | `STRING` | ID to use when autoprovisioning the gateway on TTS/TTI/TTN | `GATEWAY_PREFIX` + `-` + `GATEWAY_EUI`
**`GATEWAY_NAME`** | `STRING` | Name to use when autoprovisioning the gateway on TTS/TTI/TTN | `GATEWAY_ID`
**`DISABLE_CLEAR_CHANNEL_ANALYSIS`** | 0 or 1 | Set to 1 to disable clear-channel analysis (LBT) | 0
**`DISABLE_DUTY_CYCLE_CHECK`** | 0 or 1 | Set to 1 to turn off the duty-cycle limit. On EU868, downlinks outside every band are still refused | 0
**`DISABLE_DWELL_TIME_LIMITS`** | 0 or 1 | Set to 1 to disable dwell-time limitations | 0
**`TTS_USERNAME`** | `STRING` | Name of your user on the TTS instance you want to register the gateway. Can also be given as the `tts.username` secret | Paste your username
**`TTS_PERSONAL_KEY`** | `STRING` | Unique key to create the gateway and its key. Can also be given as the `tts.personal_key` secret | Paste personal API key from your TTS instance (check section about autoprovision below)
**`TTS_FREQUENCY_PLAN_ID`** | `STRING` | The Things Stack frequency plan (https://www.thethingsindustries.com/docs/reference/frequency-plans/) | "EU_863_870_TTN"
**`WHITELIST_NETIDS`** | `STRING` | List of up to 16 NetIDs to whitelist, filters uplinks (see `Whitelisting` below) | *empty*
**`WHITELIST_OUIS`** | `STRING` | List of up to 16 OUIs to whitelist, filters join requests (see `Whitelisting` below) | *empty*
**`GW_RESET_PIN`** | **Deprecated** | Use RESET_GPIO instead |
**`RESET_PIN`** | **Deprecated** | Use RESET_GPIO instead |
**`LORAGW_SPI`** | **Deprecated** | Use DEVICE instead |
**`TTN_REGION`** | **Deprecated** | Use TTS_REGION instead |
**`GATEWAY_EUI_NIC`** | **Deprecated** | Use GATEWAY_EUI_SOURCE instead |
**`GW_RESET_GPIO`** | **Deprecated** | Use RESET_GPIO instead |
**`GW_POWER_EN_GPIO`** | **Deprecated** | Use POWER_EN_GPIO instead |
**`GW_POWER_EN_LOGIC`** | **Deprecated** | Use POWER_EN_LOGIC instead |

> No device-related setting is mandatory but `MODEL` and `DEVICE` must be defined for better performance. The service can auto-discover the concentrator but this feature takes some time on boot to walk through all the possible devices, designs and interfaces. Mind that not all concentrator types support auto-discover, defining a `MODEL` and `DEVICE` is mandatory for SX1301-concentrators.

> Basics™ Station does require a minimum configuration to connect to the server: URL, CA certificate, client certificate and or client key, either for LNS or CUPS protocols. These are set with the `TC_*` and `CUPS_*` variables. Check the examples below.

> When using CUPS (setting `USE_CUPS` to 1 or defining the `CUPS_KEY` variable), LNS configuration is retrieved from the CUPS server, so you don't have to set the `TC_*` variables.

> If you have more than one concentrator on the same device, you can set the Basics™ Station for Docker service to use both at the same time. Check `Advanced configuration` section below to know more. You can also bring up two instances of Basics™ Station on the same device to control two different concentrators. In this case you will want to assign different `DEVICE`, `GATEWAY_EUI` and `TC_KEY` values to each instance.

### Define your MODEL & DESIGN

The model is defined depending on the version of the LoRa concentrator chip: `SX1301`, `SX1302`, `SX1303` or `SX1308`. You can also use the concentrator module name or even the gateway model (for RAKwireless gateways). Actual list of valid values:

* Semtech chip model: SX1301, SX1302, SX1303, SX1308
* Concentrator modules: IC880A, R11E-LORA8, R11E-LORA9, RAK2245, RAK2246, RAK2247, RAK2287, RAK5146, RAK831, RAK833, WM1302
* RAK WisGate Development gateways: RAK7243, RAK7243C, RAK7244, RAK7244C, RAK7246, RAK7248, RAK7248C, RAK7271, RAK7371

If the module is not on the list check the manufacturer to see which one to use. It's important to set the `MODEL` variable (in you `docker-compose.yml` file) to the correct one. The default model is the `SX1301`.

Based on the `MODEL` and the `INTERFACE` (SPI or USB), the service will try to guess the concentrator design (see https://doc.sm.tc/station). 

* V2 design is used with SX1301 and SX1308 concentrators with SPI interface.
* PicoCell design defines SX1308-based concentrators with USB interface.
* CoreCell design is in use with SX1302 and SX1303 concentrators, both SPI and USB interface.


### Get the EUI of the Gateway

LoRaWAN gateways are identified with a unique 64 bits (8 bytes) number, called EUI, which can be used to register the gateway on the LoRaWAN Network Server. You can check the gateway EUI (and other data) by inspecting the service logs or running the command below while the container is up (`--network host` is required to get the EUI from the host's NICs):

```
docker run -it --network host --rm xoseperez/basicstation:latest gateway_eui
```

You can do so before bringing up the service, so you first get the EUI, register the gateway and get the KEY to populate it on the `docker-compose.yml` file. If you are specifying a different source to create the EUI from (see the GATEWAY_EUI_SOURCE variable above), you can do it like this:

```
docker run -it --network host --rm -e GATEWAY_EUI_SOURCE=wlan0 xoseperez/basicstation:latest gateway_eui
```

Or query what will the EUI be using the chip ID (only for Corecell concentrators), here with `--privileged` to have access to host's devices:

```
docker run -it --privileged --rm -e GATEWAY_EUI_SOURCE=chip xoseperez/basicstation:latest gateway_eui
```


### CUPS and LNS protocols

Basics™ Station defines two different protocols: LNS and CUPS. For most cases you can use just the LNS protocol.

[LNS](https://doc.sm.tc/station/tcproto.html) stands for LoraWAN Network Server. The gateway will contact the LNS using the LNS protocol over WSS to get the actual endpoint and start exchanging uplink and downlink messages. To configure the Basics™ Station for Docker service in LNS mode you will have to provide the `TC_KEY` at least. `TC_URI` and `TC_TRUST` are set to use TTN by default (using the `TTS_REGION` variable to identify the cluster). If you are not using TTN you will have to set `TC_URI` and (probably) `TC_TRUST` as well.

[CUPS](https://doc.sm.tc/station/cupsproto.html) stands for Configuration and Update Server. When CUPS is configured the gateway contacts the CUPS server using HTTPS at boot and regularly to query for configuration changes (new LNS URI, for instance) and firmware updates. The server responds with the URI for the LNS and the required keys to connect to it using the LNS protocol. To configure the Basics™ Station for Docker service in CUPS mode you will have to either define `USE_CUPS` to 1 or provide the `CUPS_KEY`. `CUPS_URI` and `CUPS_TRUST` are set to use TTN by default (using the `TTS_REGION` variable to identify the cluster). If you are not using TTN you will have to set `CUPS_URI` and (probably) `CUPS_TRUST` as well.


### Configure your gateway with The Things Stack CE (TTNv3)

If you plan to use The Things Network, set the `TTS_REGION` variable. It needs to be changed if your region is not Europe. The default value is `eu1` for the European server. The value of this variable is used to create `TC_URI` or `CUPS_URI` automatically if they are not defined. 

You will also have to configure the gateway in The Things Stack CE (also known as TTNv3). To do so follow these steps:

1. Create a gateway

   * Sign up at [The Things Stack console](https://console.cloud.thethings.network/) using the cluster closest to your gateway location.
   * Click **Go to Gateways** icon.
   * Click the **Add gateway** button on the top right.
   * Introduce the data for the gateway.
   * Paste the EUI of the gateway (see `Get the EUI of the Gateway` section above).
   * Complete the form and click Register gateway.


2. Create an API key to exchange data

   * Under the gateway page, select the **API keys** menu on the left.
   * Click **Add API key** button.
   * Select **Grant individual rights** and then check these rights:
      * Link as Gateway to a Gateway Server for traffic exchange ... 
   * Click **Create API key**.
   * Copy the created API key.
   * If you are using the LNS protocol, then paste this API key to the `TC_KEY` variable in your `docker-compose.yml` file.


3. Create an API key for the CUPS protocol (only if using CUPS protocol)
   
   * Under the gateway page, select the **General settings** menu on the left.
   * Paste the key created on the previous step to the **LoRa Basics™ Station LNS Authentication Key** field.
   * Now, go back to create a new key by selecting the **API keys** menu on the left again.
   * Click **Add API key** button.
   * Select **Grant individual rights** and then check these rights:
      * View gateway information
      * Retrieve secrets associated to the gateway
      * Edit basic gateway settings
   * Click **Create API key**.
   * Copy the created API key.
   * Paste this API key to the `CUPS_KEY` variable in your `docker-compose.yml` file.

More information on these pages:
* https://www.thethingsindustries.com/docs/gateways/lora-basics-station/lns/
* https://www.thethingsindustries.com/docs/gateways/lora-basics-station/cups/


### Autoprovision your gateway on TTN or TTI

These variables you can autoprovision the gateway using the The Things Stack REST API, compatible with The Things Cloud and The Things Cloud Community (TTN): `GATEWAY_PREFIX`, `GATEWAY_ID`, `GATEWAY_NAME`, `TTS_USERNAME`, `TTS_PERSONAL_KEY`, `TTS_FREQUENCY_PLAN_ID`. Only `TTS_USERNAME` and `TTS_PERSONAL_KEY` are mandatory to configure autoprovisioning, the rest have sensible defaults you can use. This is specially useful when deploying a fleet of gateways with the same hardware. You only have to define `MODEL`, `TTS_USERNAME` and `TTS_PERSONAL_KEY` at fleet level and the gateways will autoregister and provision the keys to connect to your TTN instance. 

An example `docker-compose.yml` file to autoprovision a gateway to the european server of TTN (that's the default) would be:
```
version: '2.0'

services:

  basicstation:
    image: xoseperez/basicstation:latest
    container_name: basicstation
    restart: unless-stopped
    privileged: true
    network_mode: host
    environment:
      MODEL: "SX1303"
      TTS_USERNAME: "xoseperez" # use here your TTN user name
      TTS_PERSONAL_KEY: "NNSXS.E2CK53N....." # use here a personal key with the required permissions
```

To keep the personal key out of the compose file and `docker inspect`, provide both as secrets instead:

```
services:

  basicstation:
    image: xoseperez/basicstation:latest
    container_name: basicstation
    restart: unless-stopped
    privileged: true
    network_mode: host
    secrets:
      - tts.username
      - tts.personal_key
    environment:
      MODEL: "SX1303"

secrets:
  tts.username:
    file: ./tts.username
  tts.personal_key:
    file: ./tts.personal_key
```

`TTS_PERSONAL_KEY` should be a key with, at least, the following permissions:
* link as Gateway to a Gateway Server for traffic exchange, i.e. write uplink and read downlink
* view and edit gateway API keys
* edit basic gateway settings
* create a gateway under the user account

Remember that when using TTN the `GATEWAY_NAME` and `GATEWAY_ID` must be unique over time (including deleted gateways). 

The autoprovision process is going to create the gateway and a single use `TC_KEY`. The `TC_KEY` will be stored on the mounted `config` volume. If you don't have a mounted volume, the `TC_KEY` will be regenerated every time you reboot the service and the previous key will be deleted.

The gateway is registered with the EUI station is going to use. That EUI is resolved first, as described in `Get the EUI of the Gateway`, so `GATEWAY_EUI` doesn't need to be set. If you mount your own `station.conf`, station uses its `routerid`, so that is the EUI registered. In that case the `routerid` must be there: without it, station would pick an EUI of its own, so the service stops with an error instead of registering a gateway that would never connect.

If autoprovisioning fails (the server can't be reached, it returns an error, or it returns no key), the service says so and stops, rather than starting without a key.

You might want to change the `TTS_REGION` if not using the european server, set `TTS_TENANT` if using a The Things Clound instance or `SERVER` if using a on-premise instance of The Things Stack.


### Configure your gateway with ChirpStack v4

You first have to have a Chirpstack v4 servie running with proper certificates. You can build the certificates using https://github.com/brocaar/chirpstack-certificates and configuring the hostname, domain name or IP of the machine running ChirpStack on the different configuration files under the `config` folder. Then add the paths the generated certificates in the configuration files of the different services using https://github.com/brocaar/chirpstack-docker example code to deploy ChirpStack v4. Search for `tls` or `certs` in the config files and map the files to the ones created by the `chirtstack-certificates` project. Notice the folder names to know what file to add where.

Next, once you log into ChirpStack and create a gateway you have to generate the TLS certificates for the gateway. This option (inside the gateway configuration) will provide the following output: CA certificate, TLS certificate and TLS key. 

Copy each of the values to the corresponding environment variable in your Basics™ Station for Docker `docker-compose.yml` file. The mapping should be:

|ChirpStack|Basics™ Station for Docker|
|---|---|
|CA certificate|TC_TRUST|
|TLS certificate|TC_CRT|
|TLS key|TC_KEY|

An example `docker-compose.yml` file might look like this:

```
version: '2.0'

services:

  basicstation:
    image: xoseperez/basicstation:latest
    container_name: basicstation
    restart: unless-stopped
    privileged: true
    network_mode: host
    environment:
      MODEL: "SX1303"
      TC_URI: "wss://lns.example.com:8887"
      TC_TRUST: "-----BEGIN CERTIFICATE-----MIIDADCCAeigAwIBAgIUYIAaOZqJ7xtKBcc2hzpcgxUBk6swDQYJKoZIhvcNAQELBQAwGDEWMBQGA1UEAxMNQ2hpcnBTdGFjayBDQTAeFw0yMzAxMDQxMzEzMDBaFw0yODAxMDMxMzEzMDBaMBgxFjAUBgNVBAMTDUNoaXJwU3RhY2sgQ0EwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQDMC1TsZB6fDMzzu9ZdIYXWicehmOuH2z++dodNK2XZ4pA6AvcIEORPDSdh4IibnE4RFhQT6tV3GSjkE6OSlL3A2biQlVykfVc2Num5NpUYEHi3o2iwxM+ibm865VHbsLXG7K0JBChlzSQP3Txs83uuR1BFxmOhKpQLxZa3oNljHQ7sQ3/8D8oher1wr+3XkGIJI5+uag7wVMk/bMKTpSYRMnZHJ7N0kBly3Ly8s85e+PmKuwHkTxRKlYkB7SBiE8YpdxAyp/R2V/bcIioo3u/fCEZiu8dblrq6CuTN2IDm+ZmyqIxeqBs9FXhZkxI0coSXox1B5/3X1HPPER68Fwd7AgMBAAGjQjBAMA4GA1UdDwEB/wQEAwIBBjAPBgNVHRMBAf8EBTADAQH/MB0GA1UdDgQWBBSE6KKY+e9aorRE2YxA7ri73KeChDANBgkqhkiG9w0BAQsFAAOCAQEAMi7JvJygtGycgjdq3Obs0sNSilqM06UlANrvfTBThjznnYjc72trOYpmcJs8EuX6A3zOYJnOJIwjJ5nl1GigyyCUWZkameBTn7sjtBVondwjgUY6+RJYTstxc4r3ELaicTcHJVy7+fY5ZfoZ4pgkh+ac9jbXWJW9EfMhpiTR3XSfvzPdqDbF0UVMQqSb2eP+hCVVRp+WAEXITNceZ6U+KJjZtX/beRbV547xBbtIs/uPtCnJ7xzRuqGFEZsjUf0hS3pLQ2tMxJnkYYECdrJ3bgDsp3mSKgppNKoL5PwTQraDU87t45jYpgHbXJRro8HvIlVG6YOu01ZKFftdxME7ag==-----END CERTIFICATE-----"
      TC_CRT: "-----BEGIN CERTIFICATE-----MIICUzCCATugAwIBAgIUKGWM6utODCeqLXjXV1Nb4BhEHoYwDQYJKoZIhvcNAQELBQAwGDEWMBQGA1UEAxMNQ2hpcnBTdGFjayBDQTAeFw0yMzAxMDQxMzIwNDBaFw0yNDAxMDQxMzIwNDBaMBsxGTAXBgNVBAMMEGVmNmM0OTljNmM5NTc2NTAwWTATBgcqhkjOPQIBBggqhkjOPQMBBwNCAAT3QTr2zkKUAxFX8orFfWlMMl6Vku5pn0tVVil+7OU9e2X2lKRVPUsCrtFMgJHz46FDDUz2Rz/W6OQBF6chEShWo10wWzAJBgNVHRMEAjAAMA4GA1UdDwEB/wQEAwIHgDAdBgNVHQ4EFgQUBSz8hq6VqZ7YaoBorXduA1dPYA0wHwYDVR0jBBgwFoAUhOiimPnvWqK0RNmMQO64u9yngoQwDQYJKoZIhvcNAQELBQADggEBACAePMImBs08VuYdXQ8rR30XLQ75GblEOJ3+zIqr6k399yeMaXTPoDDhv0NvHuIGedftB5+l1G5/AyyezNDMO61WVJIairo7/b0y+0tXXBdiWwqqraXFaKAECK9yM8m++os/G5QjNS/kYba+5t3geyRFpXflPPCmLWzYzPcevTG2H/H9rFX8YPzDDybX+j/B63gvHCyO6X/KO/4bBOrfdInEoLZ8+Pl8dgiO1M9t4DolAd7xUu0AqftGgTfJB0wnBHyPe+XbAhH4dziGHndqQe4DxCzll6HmFqsnaAWkK1E+uS9A2I/r2AmCGkJGAQ+70pAOfdml6q1MUGl+YtiNzlw=-----END CERTIFICATE-----"
      TC_KEY: "-----BEGIN PRIVATE KEY-----MIGHAgEAMBMGByqGSM49AgEGCCqGSM49AwEHBG0wawIBAQQgX9+0oaCXacjlG13nU5ybFI1RI4aZ7J0VRXRNVsarKVChRANCAAT3QTr2zkKUAxFX8orFfWlMMl6Vku5pn0tVVil+7OU9e2X2lKRVPUsCrtFMgJHz46FDDUz2Rz/W6OQBF6chEShW-----END PRIVATE KEY-----"

```


### Configure your gateway with Actility ThingPark Community

ThingPark uses the CUPS server only for bootstrapping and providing an initial certificate to the gateway, then the secure TLS connection is established with the ThingPark LNS (called “LRC”) which manages all aspects of the LoRaWAN protocol as well as management and supervision. Therefore you don't need a CUPS_KEY, and there is no CUPS key you can define but you can force CUPS by setting `USE_CUPS` to 1. Check the example below:

```
version: '2.0'
services:

  basicstation:

    image: xoseperez/basicstation:latest
    container_name: basicstation
    restart: unless-stopped
    devices:
      - /dev/spidev0.0
      - /dev/gpiochip0
    volumes:
      - ./config:/app/config
    environment:
      MODEL: "RAK7244C"
      GATEWAY_EUI: "0011223344556677"
      USE_CUPS: 1
      CUPS_URI: "https://community.thingpark.io:443"
      CUPS_TRUST: "-----BEGIN CERTIFICATE-----MIIDQTCCAimgAwIBAgITBmyfz5m/jAo54vB4ikPmljZbyjANBgkqhkiG9w0BAQsFADA5MQswCQYDVQQGEwJVUzEPMA0GA1UEChMGQW1hem9uMRkwFwYDVQQDExBBbWF6b24gUm9vdCBDQSAxMB4XDTE1MDUyNjAwMDAwMFoXDTM4MDExNzAwMDAwMFowOTELMAkGA1UEBhMCVVMxDzANBgNVBAoTBkFtYXpvbjEZMBcGA1UEAxMQQW1hem9uIFJvb3QgQ0EgMTCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBALJ4gHHKeNXjca9HgFB0fW7Y14h29Jlo91ghYPl0hAEvrAIthtOgQ3pOsqTQNroBvo3bSMgHFzZM9O6II8c+6zf1tRn4SWiw3te5djgdYZ6k/oI2peVKVuRF4fn9tBb6dNqcmzU5L/qwIFAGbHrQgLKm+a/sRxmPUDgH3KKHOVj4utWp+UhnMJbulHheb4mjUcAwhmahRWa6VOujw5H5SNz/0egwLX0tdHA114gk957EWW67c4cX8jJGKLhD+rcdqsq08p8kDi1L93FcXmn/6pUCyziKrlA4b9v7LWIbxcceVOF34GfID5yHI9Y/QCB/IIDEgEw+OyQmjgSubJrIqg0CAwEAAaNCMEAwDwYDVR0TAQH/BAUwAwEB/zAOBgNVHQ8BAf8EBAMCAYYwHQYDVR0OBBYEFIQYzIU07LwMlJQuCFmcx7IQTgoIMA0GCSqGSIb3DQEBCwUAA4IBAQCY8jdaQZChGsV2USggNiMOruYou6r4lK5IpDB/G/wkjUu0yKGX9rbxenDIU5PMCCjjmCXPI6T53iHTfIUJrU6adTrCC2qJeHZERxhlbI1Bjjt/msv0tadQ1wUsN+gDS63pYaACbvXy8MWy7Vu33PqUXHeeE6V/Uq2V8viTO96LXFvKWlJbYK8U90vvo/ufQJVtMVT8QtPHRh8jrdkPSHCa2XV4cdFyQzR1bldZwgJcJmApzyMZFo6IQ6XU5MsI+yMRQ+hDKXJioaldXgjUkK642M4UwtBV8ob2xJNDd2ZhwLnoQdeXeGADbkpyrqXRfboQnoZsG4q5WTP468SQvvG5-----END CERTIFICATE-----"
```

### Configure your gateway with AWS LNS

To connect your gateway to AWS LNS (AWS IoT Core for LoRaWAN) you first need the EUI for the gateway. You can get it by bringing up the container once. Once you have the EUI you need to create the gateway on the AWS IoT Core for LoRaWAN dashboard and create the certificates for the device. Download the certificate files, you will need to copy their contents to the `docker-compose.yml` file. Check the example below.

Copy each of the values to the corresponding environment variable in your Basics™ Station for Docker `docker-compose.yml` file. The mapping should be:

|AWS LNS|Basics™ Station for Docker|
|---|---|
|The https URL provided in the dashboard|CUPS_URI|
|Contents of the `cups.trust` file|CUPS_TRUST|
|Contents of the `nnnnnnnn-nnnn-nnnn-nnnn-nnnnnnnnnnnn.cert.pem` file|CUPS_CERT|
|Contents of the `nnnnnnnn-nnnn-nnnn-nnnn-nnnnnnnnnnnn.private.key` file|CUPS_KEY|

An example `docker-compose.yml` file might look like this:

```
version: '2.0'

services:

  basicstation:
    
    image: xoseperez/basicstation:latest
    container_name: basicstation
    restart: unless-stopped
    privileged: true
    network_mode: host

    environment:
      MODEL: "RAK5146"
      INTERFACE: "USB"
      DEVICE: "/dev/ttyACM0"

      # CUPS configuration
      CUPS_URI: "https://A3IPHN70F6M9FY.cups.lorawan.eu-west-1.amazonaws.com:443"
      CUPS_TRUST: "-----BEGIN CERTIFICATE-----
MIIEdTCCA12gAwIBAgIJAKcOSkw0grd/MA0GCSqGSIb3DQEBCwUAMGgxCzAJBgNV
BAYTAlVTMSUwIwYDVQQKExxTdGFyZmllbGQgVGVjaG5vbG9naWVzLCBJbmMuMTIw
...
59vPr5KW7ySaNRB6nJHGDn2Z9j8Z3/VyVOEVqQdZe4O/Ui5GjLIAZHYcSNPYeehu
VsyuLAOQ1xk4meTKCRlb/weWsKh/NEnfVqn3sF/tM+2MR7cwA130A4w=
-----END CERTIFICATE-----"
      CUPS_CRT: "-----BEGIN CERTIFICATE-----
MIIDWTCCAkGgAwIBAgIUNU8AvHHnMG3/9JUnbTtQdhLJn+wwDQYJKoZIhvcNAQEL
BQAwTTFLMEkGA1UECwxCQW1hem9uIFdlYiBTZXJ2aWNlcyBPPUFtYXpvbi5jb20g
...
76txsviRIbRIpZhp0g4YLBDtzgYUTxIdjG3o2FH+gbgIHxNHt8JzlJTrbbgeRzK8
NMwBTroOxp7cM0hQ+EcwGAdHJKxPxC7kyr2gFBO4iYKfOj48psrL5jju1sme
      CUPS_KEY: "-----BEGIN RSA PRIVATE KEY-----
MIIEpAIBAAKCAQEAsx9aEyHb+14Gf8/2p1E8Bty3w0eL4qlezfXZl9mPbHeO7Ku4
MzK4o3lwY9tP77It308cF5PIXq8Xe2/n0sL17y/CZOK7Ufu9r8Tw1zqSChk4ZgSC
...
dU+IgoOGfg0N8NXFN+2XYZwe6/0z1Qru0IGES6kCgYEA0suAXmTdP3OB2fP9czbe
EyZeqpnOcKTCZOUsFma6DRvfWN2VzKdcc2cptQBA8Ux8ZeP6U5DAlg==
-----END RSA PRIVATE KEY-----"
```

### Advanced configuration

In some special cases you might want to specify the radio configuration in detail (frequencies, power, ...). This will also be the case when you want to use more than one concentrator on the same gateway, using the same Basics™ Station for Docker service. You can do that by mounting the `config` folder on your host machine and providing custom files, like a specific `station.conf` file.

You can start by modifying the `docker-compose.yml` file to mount that folder locally:

```
version: '2.0'

services:

  basicstation:
    image: xoseperez/basicstation:latest
    container_name: basicstation
    restart: unless-stopped
    privileged: true
    network_mode: host
    volumes:
      - ./config:/app/config
    environment:
      MODEL: "SX1303"
      TC_KEY: "..."
```

Then bring up the service and it will populate several config files in this folder. Now you can shut the service down and proceed to edit these files to match your needs. Now, when you bring the service up again it will find the pre-created files and it will use them instead of creating new ones. The files you might want to change are:

* `station.conf`: Main configuration file. It does not include frequencies and power since these are retrieved form the LNS. Check https://doc.sm.tc/station/conf.html.
* `slave-N.conf`: Specific configuration file for each radio. They must exist, even if all settings are inherited from the `station.conf` file. In that case, the slave file will only contain an empty object: `{}`.
* `tc.uri`: File containing the URL of the LNS.
* `tc.trust`: File containing the certificate of the LNS server.
* `tc.cert`: File containing the certificate for the client.
* `tc.key`: File containing the certificate key of the gateway to connect to the LNS server or the API key.
* `cups.uri`: File containing the URL of the CUPS.
* `cups.trust`: File containing the certificate of the CUPS server.
* `cups.cert`: File containing the certificate for the client.
* `cups.key`: File containing the client certificate key of the gateway to connect to the CUPS server or the API key.

**NOTE**: remember that, when using CUPS, `tc.uri`, `tc.trust` and `tc.key` are retrieved automatically from the CUPS server.

**NOTE**: files in the config folder take precedence over variables, so if you mount a `config` folder with a `station.conf` file, the `DEVICE` or `GATEWAY_EUI` variables will not be used. If you want to change any of them, you will have to modify the file manually or delete it so it will be recreated form the variables again.

Example slave configuration for a device using 2 radios for antenna divertisy (sectorial antennas, for instance). Note that you can mix different type of radios (SX1202/SX1203 or USB/SPI) as long as you don't mix SX1301 with SX1302/3 radios (they use different binaries).

```
$ cat config/slave-0.conf 
{
    "SX1302_conf": {
        "device": "usb:/dev/ttyACM0",
        "pps": true
    }
}
$ cat config/slave-1.conf 
{
    "SX1302_conf": {
        "device": "spi:/dev/spidev0.0",
        "pps": false
    }
}
```

When running from an existing `config` folder the service log will show `Mode: STATIC` otherwise it will show `Mode: DYNAMIC`.


### Running with less privileges

You might have seen that on the examples above we are running docker in privileged mode and using host network. This is the simplest, more straight-forward way, but there are ways to run it without these. Let's see how.

On one side, the host network is required to access the MAC of the host interface instead of that of the virtual interface. This MAC is used to create the Gateway EUI. The virtual MAC changes everytime the container is created, so we need to access the physical interface because that one does not change. But if you set the Gateway EUI manually, using the `GATEWAY_EUI` variable, then this is not needed anymore.

On the other side privileged mode is required to access the port where the concentrator is listening to (either SPI or USB) and the GPIOs to reset the concentrator for SPI modules. You can get rid of these too by sharing the right device in the container and also the `/dev/gpiochip0` device so the container can reset the concentrator.

Therefore, an example of this workaround for an SPI concentrator would be:

```
version: '2.0'

services:

  basicstation:
    image: xoseperez/basicstation:latest
    container_name: basicstation
    restart: unless-stopped
    devices:
      - /dev/spidev0.0
      - /dev/gpiochip0
    environment:
      MODEL: "RAK5146"
      GATEWAY_EUI: "E45F01FFFE517BA8"
      TC_KEY: "..."
```

For a USB concentrator you would mount the USB port instead of the SPI port and you won't need to share the `/dev/gpiochip0` device.


### Using secrets

A more secure way to provide the different certificates to the service is using [docker secrets](https://docs.docker.com/compose/use-secrets/). Using secrets has a number of benefits over environment variables. Data is only accessible to the service where the secrets has been added to and the actual content is hidden from logs and container inspection.

You can start by modifying the `docker-compose.yml` file to define and use secret files within the basicstation container:

```
version: '2.0'

services:

  basicstation:
    image: xoseperez/basicstation:latest
    container_name: basicstation
    restart: unless-stopped
    secrets:
      - tc.key
    devices:
      - /dev/spidev0.0
      - /dev/gpiochip0
    environment:
      MODEL: "RAK5146"
      GATEWAY_EUI: "E45F01FFFE517BA8"

secrets:
  tc.key:
    file: ./tc.key

```

The service accepts the following secrets **named exactly** as the basicstation configuration files. Certificate files can hold a whole chain: every certificate is kept.

* tc.uri
* tc.trust
* tc.crt
* tc.key
* cups.uri
* cups.trust
* cups.crt
* cups.key
* tts.username
* tts.personal_key

The last two hold `TTS_USERNAME` and `TTS_PERSONAL_KEY` for autoprovisioning (see `Autoprovision your gateway on TTN or TTI`). A secret takes precedence over the variable of the same name. A trailing newline or CRLF in any of these files is fine.


### Check the configuration without a radio

`start --render` resolves your settings exactly like a normal start, and writes every file a normal start would write under `/app/config` (`station.conf`, `slave-0.conf`, `tc.*` or `cups.*`, `reset.sh`). It then prints the summary and exits, without launching Basics™ Station. A missing radio device is only a warning:

```
docker run --rm -e MODEL=RAK5146 -e TC_KEY="..." xoseperez/basicstation start --render
```

Mount a folder on `/app/config` to keep the files. Invalid settings make it exit with an error, the same one a normal start prints. It only probes hardware when the settings ask for it: `MODEL` or `DEVICE` unset or `AUTO` (auto-discover), or `GATEWAY_EUI_SOURCE` set to `chip`. With `MODEL` unset and no concentrator attached, it stops with an error. With `INTERFACE` set to `NET`, it opens the network link like a normal start.

With `TTS_USERNAME` and `TTS_PERSONAL_KEY` set, it does not autoprovision the gateway unless you add `--autoprovision` (`start --render --autoprovision`). Autoprovisioning revokes the gateway's previous key, so rendering next to a running gateway would disconnect it. Without the flag, the render says it skipped autoprovisioning and writes no `tc.key`: that output is for checking your settings, not ready to run.

### Auto-discover

The auto-discover feature is capable of finding connected concentrators to SPI and USB ports as long as they are Corecell or Picocell ones (SX1302, SX1303 and SX1308-based). 

This feature walks the corresponding interfaces until it finds the required concentrator and then resets the `DEVICE` and `INTERFACE` variables accordingly. Doing so takes some time on boot (up to 3 seconds for each device it checks), if you want to speed up the boot process you can set the `DEVICE` explicitly after looking for it with the `find_concentrator` utility (see `Find the concentrator` section below).

Auto-discovery is triggered in different situations:

* No `MODEL` defined or set to `AUTO`: It will search for a concentrator on all interfaces. Interfaces to check can be narrow by using the `INTERFACE` setting. Also the concentrator type to search for can be specified using the `DESIGN` setting (`corecell`, `picocell` or `2g4` are supported).
* `MODEL` defined but no `DEVICE` or set to `AUTO`:  It will search for the specific concentrator type (based on `MODEL`) on all interfaces. Interfaces to check can be narrow by using the `INTERFACE` setting. 

The following example will start a Corecell concentrator (RAK5146 is based on SX1303) on whatever first interface it finds it (SPI or USB).

```
version: '2.0'

services:

  basicstation:
    image: xoseperez/basicstation:latest
    container_name: basicstation
    restart: unless-stopped
    privileged: true
    network_mode: host
    environment:
      MODEL: "RAK5146"
      DEVICE: "AUTO"
```

This other example, the auto-discover feature will search for SPI concentrators and select the second one it finds.

```
version: '2.0'

services:

  basicstation:
    image: xoseperez/basicstation:latest
    container_name: basicstation
    restart: unless-stopped
    privileged: true
    network_mode: host
    environment:
      INTERFACE: "SPI"
      RADIO_NUM: 2
```

### Find the concentrator

The service comes with an utility that tries to find existing concentrators connected to the device. Unlike the auto-discover feature this tool can be run without actually running the packet forwarder service. It works with CoreCell concentrators only.

You can run the tool (with the service shut down) by: 

```
docker run --privileged --rm xoseperez/basicstation find_concentrator
```

You can also run it from a docker-compose.yml file folder:

```
docker compose run basicstation find_concentrator
```

By default it will reset the concentrator using GPIO6 and GPIO17, if you know the reset pin is connected to any other GPIO(S) you can use the RESET_GPIO environment variable:

```
docker run --privileged --rm -e RESET_GPIO="12 13" xoseperez/basicstation find_concentrator
```

Finally, you can also limit the interfaces to scan by setting SCAN_USB or SCAN_SPI to 0, so this command below will only scan for USB concentrators:

```
docker run --privileged --rm -e SCAN_SPI=0 xoseperez/basicstation find_concentrator
```

The output will be a list of concentrators with the port they are connected to and the EUI:

```
DEVICE             DESIGN             ID           
---------------------------------------------------------
/dev/spidev0.0     corecell           0016C001FF1E5008   
/dev/ttyACM0       corecell           0016C001FF1BA2BE 
```

### Raspberry Pi 5

The new Raspberry Pi 5 requires using the `gpiod` library to access the GPIO to reset SPI concentrators. The service automatically detects the Raspberry Pi 5 and sets these default like in the example below, but you can still override them:

```
version: '2.0'

services:

  basicstation:
    image: xoseperez/basicstation:latest
    container_name: basicstation
    restart: unless-stopped
    devices:
      - /dev/spidev0.0
      - /dev/gpiochip4
    environment:
      MODEL: "RAK5146"
      GPIO_CHIP: "gpiochip4"
```

### Multiple GPIO chips

Some embedded boards expose multiple `gpiochip` devices (e.g. one per pinctrl controller). If the reset and power enable signals are routed to different gpiochips, use the specific overrides:

```
version: '2.0'

services:

  basicstation:
    image: xoseperez/basicstation:latest
    container_name: basicstation
    restart: unless-stopped
    devices:
      - /dev/spidev0.0
      - /dev/gpiochip3
      - /dev/gpiochip4
    environment:
      MODEL: "SX1303"
      RESET_GPIO_CHIP: "gpiochip3"   # chip where reset pin lives
      ENABLE_GPIO_CHIP: "gpiochip4"  # chip where power enable pin lives
      RESET_GPIO: 12
      POWER_EN_GPIO: 8
```

Run `gpiodetect` on your host to find the available gpiochip names, and `gpioinfo <name>` to list which pins are available on each.

### Whitelisting

From version 2.8.1, the service supports message filtering via white lists. There are two whitelists: by NetID and by OUI.

To filter only devices belonging to your network you can add the NetID of your LNS to the `WHITELIST_NETIDS` setting. More than one NetID can be added (comma or space separated), up to 16. They can be added in decimal (TTN is 19) or hexadecimal with leading `0x` (TTN is 0x000013), up to 3 bytes (0xFFFFFF). If `WHITELIST_NETIDS` is not set or empty, no filtering happens.

A list with more than 16 entries, or an entry that isn't a valid 3-byte number, stops the service with an error naming it. A decimal entry can't start with a zero: `000013` is rejected, with a hint to write it as `0x000013` if you meant hex. (Older versions read such entries as octal, so `000013` silently became 0x00000B.) If you provide your own `station.conf`, its `whitelist_netids` and `whitelist_ouis` are used instead, and station ignores any entry after the 16th, with a warning in its log.

The example below filters out all messages from devices not belonging to TTN/TTI:

```
version: '2.0'

services:

  basicstation:
    image: xoseperez/basicstation
    container_name: basicstation
    restart: unless-stopped
    privileged: true
    network_mode: host
    environment:
      MODEL: "RAK5146"
      GATEWAY_EUI: "E45F01FFFE517BA8"
      WHITELIST_NETIDS: "0x000013"
      TC_KEY: "..."
```

The NetID is identified by the device address (DevAddr). But if the device has not yet joined the network it does not have a DevAddr. If you want to filter join requests from unknown devices you can do so filtering by OUI. OUI, or Organizational Unique Identifier, are the first 3 bytes of the DevEUI and identfies the manufacturer. To accept join requests from certain devices you can add the OUI of their manufacturer to the `WHITELIST_OUIS` variable like in the eample below:

```
version: '2.0'

services:

  basicstation:
    image: xoseperez/basicstation
    container_name: basicstation
    restart: unless-stopped
    privileged: true
    network_mode: host
    environment:
      MODEL: "RAK5146"
      GATEWAY_EUI: "E45F01FFFE517BA8"
      WHITELIST_OUIS: "0xA81758,0xA91555"
      TC_KEY: "..."
```

## Troubleshoothing

* It's possible that on the TTN Console the gateway appears as Not connected if it's not receiving any LoRa message. Sometimes the websockets connection among the LoRa Gateway and the server can get broken. However a new LoRa package will re-open the websocket between the Gateway and TTN or TTI.

* The RAK833-SPI/USB concentrator has both interfaces and they are selected using a SPDT switch in the module. Since this is an SX1301-based concentrator only the SPI interface is supported so you will have to assert pin 17 in the MiniPCIe gold-finger of the concentrator LOW. This can be done using the `POWER_EN_GPIO` and `POWER_EN_LOGIC` variables. If using a [RAK 2247 Pi Hat](https://store.rakwireless.com/collections/wishat/products/rak2247-pi-hat) or [RAK 2287 Pi Hat](https://store.rakwireless.com/collections/wishat/products/rak2287-pi-hat) this pin is wired to GPIO20 in the Raspberry Pi. So a working configuration for this concentrator would be:

```
version: '2.0'

services:

  basicstation:
    image: xoseperez/basicstation:latest
    container_name: basicstation
    restart: unless-stopped
    privileged: true
    network_mode: host
    environment:
      MODEL: "RAK833"
      POWER_EN_GPIO: 20
      POWER_EN_LOGIC: 0
      TC_KEY: "..."
```


Feel free to introduce issues on this repo and contribute with solutions.

### Known issues

* **PicoCell downlinks are logged as failed.** With a PicoCell concentrator (SX1308 over USB, such as the MikroTik R11e-LR8), Basics™ Station logs every downlink as `radio is not emitting frame - abandoning TX`, sometimes after `Slave (0) did not send reply data`. The frame is sent anyway, and devices receive it: joins and confirmed downlinks work. The radio only answers station's transmit check once the frame is out, so station thinks it never started. Because of that, station doesn't tell the network server the downlink was sent. This is in Basics™ Station itself, and earlier releases of this image have it too.

### Connect to a concentrator remotely

From version 2.8.0, you have the option to connect to a remote concentrator via a TCP link. This is useful to use the service with MacOS since Docker Desktop for MacOS does not let you passthrough USB devices. Therefore you can bypass the USB device as a TCP connection using `ser2net` and mount it back as a UART device inside the container.

First step is to stream the USB device as a TCP connection using `ser2net`. An example configuration file is provided but you will have to change the port of your USB device accordingly:

```
connection: &con3333
    accepter: tcp,0.0.0.0,3333
    enable: on
    options:
      kickolduser: true
    connector: serialdev,
              /dev/ttyACM1,
              115200n81,local
```

In the example above (`ser2net.yaml` file provided with this repo) port `/dev/ttyACM1` is mapped to `0.0.0.0:3333` using 115200bps, 8N1. 

**Attention: any machine with network access to port 3333 will be able to access the USB device, ser2net does not provide any security features. A more secure approach would be to link the service to your host docker IP.**

You can run it as `ser2net -c ser2net.yaml`. 

Once the USB device is available as a TCP stream, we can instruct Basics™ Station for Docker to use this connection. An example `docker-compose.yml` file can be as follows:

```
version: '2.0'

services:

  basicstation:
    image: xoseperez/basicstation:latest
    container_name: basicstation
    restart: unless-stopped
    environment:
      MODEL: "RAK5146"
      INTERFACE: "NET"
      (...)
```

If the TCP connection drops while Basics™ Station is running (ser2net restarts, the network goes down), the service stops with exit code 143 so the container can start again with a new link. Keep a restart policy such as `restart: unless-stopped`, or the container stays stopped.

When the service boots you will see the information about the network device being used in the summary. By default it will try to reach port 3333/tcp at the host. You can also specify a different connection in the `DEVICE` variable:

```
version: '2.0'

services:

  basicstation:
    image: xoseperez/basicstation:latest
    container_name: basicstation
    restart: unless-stopped
    environment:
      MODEL: "RAK5146"
      INTERFACE: "NET"
      DEVICE: "192.168.0.150:4321"
      (...)
```

## Releases

Images are built, tested and published by the `Docker release` GitHub Actions workflow (`.github/workflows/docker-release.yml`), not from a developer machine. It needs the `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` repository secrets.

* To release, add the version to `CHANGELOG.md`, tag the commit `v<major>.<minor>.<patch>` (for example `v3.0.1`) and publish a GitHub release for it. The workflow checks the tag, builds the three platforms, runs `smoke-test.sh` on each, and only then pushes the image and its tags.
* To package a new Basics™ Station release, change `BASICSTATION_VERSION` in `docker-bake.hcl` and release that as a new version.
* To bump the base image, change `ARG BASE_IMAGE` at the top of the `Dockerfile` (for example to `alpine:3.25`). Then run `smoke-test.sh`, `smoke/gpio-sim-check.sh` (it needs root and the `gpio-sim` kernel module) and the hardware checks, and update the end-of-support date under "Base image".
* The floating tags (`v3.0`, `v3`, `latest`) move only for the newest release, so rebuilding an older one never moves them back.
* The workflow refuses to overwrite a published version. To rebuild one, run it by hand (Actions, `Docker release`, `Run workflow`) with its tag and `replace` ticked.
* Before tagging, run it by hand on the branch with `dry_run` ticked. It builds and smoke-tests the three platforms and shows how long each took, without checking tags, logging in to Docker Hub or pushing anything.

## Parsers

Parsers that used to be available under the `tools` folder have been moved to their own repo: https://github.com/xoseperez/packet-forwarder-loggers

## Attribution

- This is an adaptation of the [Semtech Basics™ Station repository](https://github.com/lorabasics/basicstation). Read the [documentation](https://doc.sm.tc/station).
- This is in part working thanks of the work of Jose Marcelino from RAK Wireless, Xose Pérez from Allwize & RAK Wireless and Marc Pous from balena.io. Original work can be found here: https://github.com/mpous/basicstation.
- This is in part based on excellent work done by Rahul Thakoor from the Balena.io Hardware Hackers team.


## License

The contents of this repository (not of those repositories linked or used by this one) are under BSD 3-Clause License.

Copyright (c) 2021-2026 Xose Pérez <xose.perez@gmail.com>
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice,
   this list of conditions and the following disclaimer.
2. Redistributions in binary form must reproduce the above copyright
   notice, this list of conditions and the following disclaimer in the
   documentation and/or other materials provided with the distribution.
3. Neither the name of this project nor the names of its
   contributors may be used to endorse or promote products derived from
   this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE
LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
POSSIBILITY OF SUCH DAMAGE.
