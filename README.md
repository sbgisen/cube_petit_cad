# CubePetit CAD

**CubePetit CAD** は、CubePetit の筐体・機構部品・3Dモデルなど、メカ設計に関する情報と CAD データの利用条件をまとめるリポジトリです。

CubePetit は、ROS 2 に対応した小型の自律走行ロボットキットです。
このリポジトリでは、CubePetit の機構設計に関する情報、CAD データの利用規約、関連ドキュメントへのリンクを管理します。

CAD データ本体は、本 public repository では直接公開していません。
利用を希望される場合は、利用規約をご確認のうえ、お問い合わせください。

> **CubePetit CAD** provides information about mechanical design resources, CAD data availability, and terms of use for CubePetit, a compact ROS 2 mobile robot kit.
> The CAD data itself is not publicly distributed in this repository. Please contact us if you would like to request access.

## 概要 / Overview

CubePetit は、学習、プロトタイピング、展示、インタラクティブロボット開発を目的とした小型ロボットプラットフォームです。

このリポジトリは、以下の情報を提供することを目的としています。

* CubePetit の CAD データに関する情報
* CAD データの利用規約
* メカ設計・組み立てに関する注意事項
* 関連する CubePetit ドキュメント・リポジトリへのリンク

CAD データは、CubePetit の筐体構造の確認、部品配置や干渉の確認、組み立て前の検討などに利用することを想定しています。

This repository provides information about CubePetit CAD data, terms of use, mechanical design notes, and related documentation.

## CAD データの提供について / CAD Data Availability

CubePetit の CAD データは、現在 **申請制** で提供しています。

意図しない再配布、商用利用、無断複製を防ぐため、CAD データ本体はこの public repository では直接公開していません。

CAD データの利用を希望される方は、利用目的を添えて以下までお問い合わせください。

* Contact: [airi.yokochi@g.softbank.co.jp](mailto:airi.yokochi@g.softbank.co.jp)

CAD データは、利用規約に同意いただいた方にのみ個別に提供します。

CubePetit CAD data is currently provided **by request only**.
The CAD data is not directly published in this public repository in order to prevent unintended redistribution, commercial use, or uncontrolled copying.

If you would like to use the CAD data, please contact us with your intended purpose of use.

## 利用規約 / Terms of Use

CAD データを申請・利用する前に、必ず以下の利用規約を確認してください。

* [CubePetit CAD データ利用規約（Japanese）](./TERMS_OF_USE_ja.md)
* [CubePetit CAD Terms of Use（English）](./TERMS_OF_USE_en.md)

本 CAD データは、自由な複製、再配布、変更、商用利用を許可するものではありません。
利用可能な目的、複製、変更、再配布、保証、免責に関する条件は、必ず利用規約を確認してください。

The CAD data is **not** provided under a license that allows unrestricted copying, redistribution, modification, or commercial use.
Please read the terms of use carefully before requesting or using the CAD data.

## データ内容 / Data

提供される CAD データには、以下のようなファイルが含まれる場合があります。

* Autodesk Inventor 2022 project files
* Assembly files
* Part files
* Exported 3D model files
* Reference images
* Mechanical design notes

実際に提供されるファイルは、バージョンや利用目的に応じて異なる場合があります。

The actual files provided may vary depending on the version and purpose of use.

## リポジトリ構成 / Repository Structure

この public repository には、主にドキュメントと利用規約を配置します。

```text
cube_petit_cad/
├── README.md
├── TERMS_OF_USE_ja.md
├── TERMS_OF_USE_en.md
└── docs/
    └── notes.md
```

Inventor project files、assembly files、part files、STEP、STL などの CAD データ本体や製造に利用できるデータは、この public repository には含めません。

CAD files such as Inventor project files, assembly files, part files, STEP files, STL files, or other manufacturing data are not included in this public repository.

## 関連リンク / Related Links

| Link                                                             | Description                        |
| ---------------------------------------------------------------- | ---------------------------------- |
| [CubePetit Portal](https://sbgisen.github.io/cube_petit_portal/) | CubePetit の全体入口、関連ドキュメント、デモ、リンク集   |
| [CubePetit DIY](https://sbgisen.github.io/cube_petit_diy/)       | 部品リスト、組み立て、配線、ソフトウェアセットアップ         |
| [cube_petit](https://github.com/sbgisen/cube_petit)              | CubePetit の概要、仕様、開発履歴              |
| [cube_petit_ros](https://github.com/sbgisen/cube_petit_ros)      | ROS 2 パッケージ、Gazebo、bringup、音声、表情制御 |

## 注意事項 / Notes

* CAD データ上の寸法や構造は、実機と完全に一致しない場合があります。

* 実際に製作する場合は、部品の寸法、干渉、強度、配線、電源まわりを必ず確認してください。

* モーター、バッテリー、電源、配線を扱う場合は、ショートや極性間違いに注意してください。

* CAD データは予告なく変更または削除される場合があります。

* CAD データの利用から生じるすべての危険は、使用者が負担するものとします。

* Dimensions and structures in the CAD data may not perfectly match the actual robot.

* Please check component dimensions, interference, strength, wiring, and power supply requirements before building the robot.

* Be careful when handling motors, batteries, power supplies, and wiring.

* The CAD data may be changed or removed without prior notice.

* All risks arising from the use of the CAD data are borne by the user.

## お問い合わせ / Contact

CAD データおよび利用規約に関するお問い合わせは、以下までお願いいたします。

For questions about the CAD data or terms of use, please contact:

[airi.yokochi@g.softbank.co.jp](mailto:airi.yokochi@g.softbank.co.jp)
