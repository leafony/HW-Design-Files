# Leafony HW Design Files

Leafonyの各リーフの回路図・基板レイアウト・3Dデータ・仕様書をまとめたリポジトリです。各リーフの説明は [Leafony Docsのリーフ一覧](https://docs.leafony.com/leaf/) にあります。

Schematics, PCB layouts, 3D data and spec sheets for Leafony leaves. See [Leafony Docs](https://docs.leafony.com/en/leaf/) for details of each leaf.

## ファイルの種類

各フォルダには、リーフごとに次のファイルが入っています（リーフによって一部がない場合があります）。

| ファイル名の末尾 | 内容 |
| --- | --- |
| `_Schematic.pdf` | 回路図 |
| `_PCBLayout.zip` | 基板レイアウト（図研CADのPCBデータ） |
| `_PCBLayout_dxf.zip` | 基板レイアウト（DXF） |
| `_3D.zip` | 3Dデータ |
| `_ComponentMarking.pdf` | 部品配置図 |
| `_SpecSheet_JA.pdf` / `_SpecSheet_EN.pdf` | 仕様書（日本語 / 英語） |

PCBデータの開き方は [Zuken Board Viewer](./ZukenBoardViewer.md) を参照してください。

## リーフ一覧

| フォルダ | 解説ページ |
| --- | --- |
| [2.54x6P_through_hole](./2.54x6P_through_hole) | — |
| [AC02_BLE_Sugar](./AC02_BLE_Sugar) | [AC02 BLE Sugar](https://docs.leafony.com/leaf/communication/ac02/) |
| [AC03_LoRa_Easy](./AC03_LoRa_Easy) | [AC03 LoRa Easy](https://docs.leafony.com/leaf/communication/ac03/) |
| [AC04_LTE-M_King_M](./AC04_LTE-M_King_M) | [AC04 LTE-M King M（生産終了）](https://docs.leafony.com/leaf/communication/ac04/) |
| [AC05_LTE-M_King_S](./AC05_LTE-M_King_S) | [AC05 LTE-M King S（生産終了）](https://docs.leafony.com/leaf/communication/ac05/) |
| [AC06_Wi-Fi_Mary](./AC06_Wi-Fi_Mary) | [AC06 Wi-Fi Mary（生産終了）](https://docs.leafony.com/leaf/communication/ac06/) |
| [AC07_LoRa_Mary](./AC07_LoRa_Mary) | [AC07 LoRa Mary](https://docs.leafony.com/leaf/communication/ac07/) |
| [AC08_LTE-M_Mary](./AC08_LTE-M_Mary) | [AC08 LTE-M Mary](https://docs.leafony.com/leaf/communication/ac08/) |
| [ACxx_LTE-M_Ver4](./ACxx_LTE-M_Ver4) | — |
| [AI01_4-Sensors](./AI01_4-Sensors) | [AI01 4-Sensors｜温湿度・照度・加速度センサ](https://docs.leafony.com/leaf/io/ai01/) |
| [AI02_SP&PIR](./AI02_SP%26PIR) | [AI02 SP&PIR](https://docs.leafony.com/leaf/io/ai02/) |
| [AI03_MIC&VR&LED](./AI03_MIC%26VR%26LED) | [AI03 MIC&VR&LED](https://docs.leafony.com/leaf/io/ai03/) |
| [AI04_LCD](./AI04_LCD) | [AI04 LCD](https://docs.leafony.com/leaf/io/ai04/) |
| [AIx1_Motor](./AIx1_Motor) | [AIx1 Motor](https://docs.leafony.com/leaf/io/aix1/) |
| [AP01_AVR_MCU](./AP01_AVR_MCU) | [AP01 AVR MCU](https://docs.leafony.com/leaf/processor/ap01/) |
| [AP02_ESP32_MCU](./AP02_ESP32_MCU) | [AP02 ESP32 MCU](https://docs.leafony.com/leaf/processor/ap02/) |
| [AP03_STM32_MCU](./AP03_STM32_MCU) | [AP03 STM32 MCU｜Arduino対応マイコンリーフ](https://docs.leafony.com/leaf/processor/ap03/) |
| [AP04_STM32_MCU_2Bus](./AP04_STM32_MCU_2Bus) | — |
| [AV01_CR2032](./AV01_CR2032) | [AV01 CR2032](https://docs.leafony.com/leaf/power/av01/) |
| [AV02_CR2450](./AV02_CR2450) | [AV02 CR2450](https://docs.leafony.com/leaf/power/av02/) |
| [AV03_AA_BAT](./AV03_AA_BAT) | [AV03 AA BAT](https://docs.leafony.com/leaf/power/av03/) |
| [AV04_2V~4.5V](./AV04_2V~4.5V) | [AV04 2V～4.5V](https://docs.leafony.com/leaf/power/av04/) |
| [AV06_1.8V～5.5V](./AV06_1.8V%EF%BD%9E5.5V) | [AV06 1.8V～5.5V](https://docs.leafony.com/leaf/power/av06/) |
| [AV07_1.8V～5.5V](./AV07_1.8V%EF%BD%9E5.5V) | — |
| [AX01_Shield](./AX01_Shield) | [AX01 Shield](https://docs.leafony.com/leaf/extension/ax01/) |
| [AX02_29pin](./AX02_29pin) | [AX02 29 pin](https://docs.leafony.com/leaf/extension/ax02/) |
| [AX03_Leaf_x2](./AX03_Leaf_x2) | [AX03 Leaf x2](https://docs.leafony.com/leaf/extension/ax03/) |
| [AX04_Spacer](./AX04_Spacer) | [AX04 Spacer](https://docs.leafony.com/leaf/extension/ax04/) |
| [AX05_I_Meas](./AX05_I_Meas) | [AX05 I Meas](https://docs.leafony.com/leaf/extension/ax05/) |
| [AX06_Grove&5V](./AX06_Grove%265V) | [AX06 Grove&5V](https://docs.leafony.com/leaf/extension/ax06/) |
| [AX07_Back_to_back](./AX07_Back_to_back) | [AX07 Back to back](https://docs.leafony.com/leaf/extension/ax07/) |
| [AX08_29pin_header](./AX08_29pin_header) | [AX08 29pin header](https://docs.leafony.com/leaf/extension/ax08/) |
| [AZ01_USB](./AZ01_USB) | [AZ01 USB](https://docs.leafony.com/leaf/others/az01/) |
| [AZ02_RTC&MicroSD](./AZ02_RTC%26MicroSD) | [AZ02 RTC&microSD](https://docs.leafony.com/leaf/others/az02/) |
| [AZ62_Connector_Cover](./AZ62_Connector_Cover) | [AZ62 Connector Cover](https://docs.leafony.com/leaf/others/az62/) |
| [AZ63_Nut_Plate](./AZ63_Nut_Plate) | [AZ63 Nut Plate](https://docs.leafony.com/leaf/others/az63/) |
| [AZ66_Basic_kit_case](./AZ66_Basic_kit_case) | [AZ66 Basic Kit Case](https://docs.leafony.com/leaf/others/az66/) |
| [Basic Kit](./Basic%20Kit) | — |
| [Solar-charger-debugger-Leaf](./Solar-charger-debugger-Leaf) | — |

## リーフごとのリポジトリで公開しているもの

新しいリーフの設計データ（KiCad）は、リーフごとのリポジトリで公開しています。

| リーフ | リポジトリ |
| --- | --- |
| AI05 Env Sensors | [ai05-env-sensors](https://github.com/leafony/ai05-env-sensors) |
| AP03B STM32 | [ap03b-stm32](https://github.com/leafony/ap03b-stm32) |
| AP05 STM32N6 | [ap05-stm32n6](https://github.com/leafony/ap05-stm32n6) |
| AP06 RA4M1 | [ap06-ra4m1](https://github.com/leafony/ap06-ra4m1) |
| AV06 1.8V〜5.5V | [av06-1v8-5v5](https://github.com/leafony/av06-1v8-5v5) |
| AX02B 29-pin | [ax02b-29-pin](https://github.com/leafony/ax02b-29-pin) |
| AX05B Current Measure | [ax05b-current-measure](https://github.com/leafony/ax05b-current-measure) |
| AZ01C USB-C | [az01c-usb-c](https://github.com/leafony/az01c-usb-c) |
| AZ61 Connector | [az61_connector](https://github.com/leafony/az61_connector) |

自作リーフ用のテンプレートは [cad-template](https://github.com/leafony/cad-template)、作り方は [自作リーフ開発](https://docs.leafony.com/pcb/) を参照してください。

## お問い合わせ

質問や不具合の報告は [Leafony Docsの質問フォーム](https://docs.leafony.com/questions/ask/) からお寄せください。

## License

These files are licensed under a [Creative Commons Attribution license (CC BY 4.0)](LICENSE).

「Leafony」の名称とロゴは商標であり、このライセンスの対象外です。[Leafonyのライセンス・商標表記](https://docs.leafony.com/license/)
