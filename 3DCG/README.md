# 高専祭2026 3DCG映像制作 / KOSEN Festival 2026: 3DCG Production

[日本語](#日本語) | [English](#english)

## 日本語

### 概要

宇部工業高等専門学校の高専祭2026「制御科監修スープ研究所」で使用する3DCG映像を、5名で制作しました。3体のキャラクターと調理器具などのモデリング、リギング、アニメーション、映像制作を行いました。

当初は距離センサで来場者との距離を検出し、動画を切り替える構成を計画していましたが、**距離に応じた動画切り替えは実装に至りませんでした**。一方、**Raspberry Pi上で動作するデジタルサイネージシステム「Anthias」の導入**は実現しました。

### ディレクトリ構成

```text
3DCG/
├── assets/
│   ├── Characters/       # キャラクターの3Dアセット
│   └── props/            # 小物・調理器具など
│       ├── Carrot/       # ニンジン関連のアセット
│       ├── CuttingBoard.fbx
│       ├── Kitchen.fbx
│       ├── nabe.fbx
│       └── shelf.fbx
├── doc/                  # 制作資料
├── tests/                # 試作・動作確認用の動画
│   ├── Carrot.mp4
│   ├── Carrot_fly.mp4
│   ├── LadleTeins_Walk_没.mp4
│   ├── LadleTwins_Walk.mp4
│   ├── Shader_test1.mp4
│   └── Shader_test2.mp4
├── videos/               # 展示用映像
│   ├── Cooking.mp4
│   └── PreShow.mp4
├── LICENSE.md            # 利用条件
└── README.md             # 本ファイル（追加先）
```

`assets/Characters/` にはキャラクター関連データ、`assets/props/` には小物のデータをまとめています。FBXに加え、Alembic (`.abc`) 形式のデータも扱います。MayaやUE5のネイティブプロジェクトは公開対象に含めません。

- [キャラクターアセット](assets/Characters/)
- [小物アセット](assets/props/)
- [制作資料](doc/)
- [テスト動画](tests/)
- [展示用映像](videos/)

### 制作体制

| 担当 | 役割 |
| --- | --- |
| メンバー1 | 全キャラクターおよび棚のモデリング |
| メンバー2 | 鍋のモデリング |
| メンバー3 | まな板のモデリング |
| メンバー4 | 制作全体の補助 |
| メンバー5 | 全キャラクターのリギング・アニメーション、映像制作、総監督 |

### 使用ツール・機材

- Autodesk Maya
- Unreal Engine 5 (UE5)
- Blender
- AviUtl2
- Raspberry Pi / Anthias

### 計画と結果

| 項目 | 結果 |
| --- | --- |
| 3DCGモデル・アニメーション・映像制作 | 実施 |
| 距離センサに応じた動画切り替え | 未実装 |
| Raspberry PiによるAnthiasの導入 | 実現 |

### 利用条件

**All Rights Reserved.** 本リポジトリの作品は展示・ポートフォリオ目的で公開しています。権利者の許可のない再配布、転載、再公開、改変作品の公開、商用利用は認めていません。ただし、適用法令やGitHubの利用規約に基づき認められる行為は除きます。詳細は [LICENSE.md](LICENSE.md) を参照してください。

---

## English

### Overview

This 3DCG video project was created by a five-member team for the **“Soup Laboratory Supervised by the Control Engineering Department”** exhibition at Ube National College of Technology's 2026 KOSEN Festival. Production covered modeling three characters and various kitchen props, character rigging, animation, and video production.

The original concept was to switch videos according to a visitor's distance measured by a distance sensor. **Distance-triggered video switching was not implemented.** However, the team **successfully introduced Anthias, a digital signage system running on Raspberry Pi**.

### Repository Structure

```text
3DCG/
├── assets/
│   ├── Characters/       # Character assets
│   └── props/            # Props and kitchen objects
│       ├── Carrot/
│       ├── CuttingBoard.fbx
│       ├── Kitchen.fbx
│       ├── nabe.fbx
│       └── shelf.fbx
├── doc/                  # Production documents
├── tests/                # Test and work-in-progress videos
│   ├── Carrot.mp4
│   ├── Carrot_fly.mp4
│   ├── LadleTeins_Walk_没.mp4
│   ├── LadleTwins_Walk.mp4
│   ├── Shader_test1.mp4
│   └── Shader_test2.mp4
├── videos/               # Exhibition videos
│   ├── Cooking.mp4
│   └── PreShow.mp4
├── LICENSE.md            # Usage terms
└── README.md             # This file (to be added)
```

Character assets are stored in `assets/Characters/`, while props are in `assets/props/`. Exported assets include FBX and Alembic (`.abc`) files. Native Maya and UE5 project files are not part of this public release.

- [Character assets](assets/Characters/)
- [Props](assets/props/)
- [Documentation](doc/)
- [Test videos](tests/)
- [Exhibition videos](videos/)

### Team Responsibilities

| Member | Responsibility |
| --- | --- |
| Member 1 | Modeling all characters and the shelf |
| Member 2 | Modeling the pot |
| Member 3 | Modeling the cutting board |
| Member 4 | General production support |
| Member 5 | Rigging and animation for all characters, video production, and overall direction |

### Tools and Hardware

- Autodesk Maya
- Unreal Engine 5 (UE5)
- Blender
- AviUtl2
- Raspberry Pi / Anthias

### Planned Features and Outcomes

| Item | Outcome |
| --- | --- |
| 3DCG modeling, animation, and video production | Completed |
| Distance-sensor-based video switching | Not implemented |
| Anthias on Raspberry Pi | Introduced |

### Usage and Rights

**All Rights Reserved.** This work is published for exhibition and portfolio purposes. Redistribution, reposting, republication, publication of modified works, and commercial use without permission from the rights holders are prohibited, except where permitted by applicable law or GitHub's Terms of Service. See [LICENSE.md](LICENSE.md) for details.
