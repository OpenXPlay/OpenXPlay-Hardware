<p align="center"><b>English</b> · <a href="README-zh.md">简体中文</a></p>

# OpenXPlay-Hardware

Device support for running the OpenXPlay relay on specific hardware.

| Directory | Device | Guide |
| --- | --- | --- |
| [`UFI003`](./UFI003) | UFI003 msm8916 4G USB dongle with the OpenStick Debian 11 image | [openxplay.org/ufi003-relay](https://openxplay.org/ufi003-relay) |
| [`PhicommN1`](./PhicommN1) | Phicomm N1 TV box (Amlogic S905D) with ophub Armbian | [openxplay.org/phicomm-n1](https://openxplay.org/phicomm-n1) |

## Contributing

Contributions are accepted under the [OpenXPlay Contributor License Agreement](https://github.com/OpenXPlay/OpenXPlay/blob/main/CLA.md). Accept it
once by replying on a pull request to any OpenXPlay repository; the CLA check then passes in all of
them.

## License

OpenXPlay-Hardware supports devices that run [OpenStick](https://github.com/OpenStick/OpenStick)
and follows its terms: fully open source, but commercial use is prohibited. It is licensed under
the [OpenXPlay-Hardware License 1.0](./LICENSE), which adds one condition: whoever distributes it
or a derivative must publish the complete source under the same license. Commercial use includes:

- selling any system image, package or bundle that contains these files, or any derivative of one;
- distributing build outputs for a fee;
- selling devices with these files installed, in batches or at scale.

Files taken from or built from the Linux kernel keep their original license, the
[GNU General Public License v2.0](./LICENSE-GPL-2.0) only; each device directory lists them.
Other software installed with these files, such as the OpenXPlay relay and Debian packages, keeps
its own license.

MyLink and MyLife are OpenXPlay’s own connection methods. Some features happen to work with the built-in CarLink and CarLife connectivity features on some head units. Compatibility is partial, and the experience falls well short of native support on Android phones. OpenXPlay is an independent project. It has no affiliation with the manufacturers or organizations behind these features and has received no endorsement or certification from them. Names such as CarLink and CarLife belong to their respective rights holders.

Trademark notice. Apple, iPhone, CarPlay, AirPlay, Siri, TestFlight, Apple Music, Bonjour, Mac, Safari, and Xcode are trademarks of Apple Inc., registered in the U.S. and other countries and regions. App Store is a registered service mark of Apple Inc. iOS is a trademark or registered trademark of Cisco. Android and Google are trademarks of Google LLC. CarLink, CarLife, Tesla, DLNA, Bluetooth, Wi-Fi, WeChat, WeChat Pay, Telegram, NetEase Cloud Music, Amap, NIO, Leapmotor, Honda, Roewe, XPeng, MG, GWM, Geely, Mazda, Zeekr, and any other vehicle brands, model names, app names, and third-party marks mentioned here are trademarks or registered trademarks of their respective owners. OpenXPlay is an independent project. It has no affiliation with these companies or organizations and has received no endorsement, sponsorship, or certification from them. These names are used solely to describe compatibility.
