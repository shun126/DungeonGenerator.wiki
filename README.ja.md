# Dungeon Generator チュートリアル索引

このディレクトリには、初めてプラグインを触る方向けの手順書と、アセット/クラスごとの参照ページをまとめています。
非エンジニアや Unreal Engine 初心者の方は、まず「最初に読む」の順番で進めてください。

自前のメッシュで見た目を作りたい場合は、`QuickStart` の次に **メッシュパーツの準備ページ** から読むと流れをつかみやすくなります。

## 基本データの関係
最初に作ることが多いアセットと、どこへ割り当てるかの関係です。

```mermaid
graph TD;
    Level["Level"] --> GenerateActor["ADungeonGenerateActor"]
    GenerateActor --> Parameter["Generate parameter<br/>UDungeonGenerateParameter"]
    Parameter --> RoomMeshDb["部屋用 Mesh Set Database"]
    Parameter --> AisleMeshDb["通路用 Mesh Set Database"]
    Parameter --> InteriorDb["Interior Database<br/>任意"]
    Parameter --> SensorDb["Gameplay Room Sensor<br/>任意"]
    Parameter --> SubLevelDb["SubLevel Database<br/>任意"]
    RoomMeshDb --> RoomVisuals["部屋の床、壁、天井、シャンデリア"]
    AisleMeshDb --> AisleVisuals["通路の床、壁、天井"]
    InteriorDb --> Decoration["家具、装飾、植生"]
    SensorDb --> Gameplay["部屋に入った時のゲームプレイ処理"]
    SubLevelDb --> SpecialRooms["手作りの開始、ゴール、特殊部屋"]
```

## 最初に読む
1. [Dungeon Generator クイックスタート](QuickStart.ja)
   最短でダンジョンを 1 つ生成する手順です。
2. [ADungeonGenerateActor ガイド](ADungeonGenerateActor.ja)
   レベルに配置して使う生成アクターの役割と設定項目です。
3. [UDungeonGenerateParameter ガイド](UDungeonGenerateParameter.ja)
   マップ形状、開始位置、各種データベース指定をまとめて調整する中心アセットです。

## 見た目を整える
- [メッシュパーツを用意する](PrepareMeshParts.ja)
  自前メッシュを使い始めるための入口です。必須の床 / 壁 / 天井、スロープが必要になる条件、正しい向きと原点を初心者向けに説明します。
- [メッシュフィットツールを使う](StaticMeshFitTool.ja)
  選択した Static Mesh が Dungeon Generator のグリッド寸法に合うか確認し、補正済みコピーを生成する手順です。
- [UDungeonMeshSetDatabase ガイド](UDungeonMeshSetDatabase.ja)
  床・壁・天井・シャンデリアなど、見た目のテーマをまとめて管理します。
- [FDungeonMeshParts 説明書](FDungeonMeshParts.ja)
  単体メッシュの登録方法です。
- [FDungeonRandomActorParts リファレンス](FDungeonRandomActorParts.ja)
  確率付きでアクターを置くパーツです。
- [FDungeonDoorActorParts 説明書](FDungeonDoorActorParts.ja)
  ドア用アクターパーツです。

## 特殊部屋と演出を追加する
- [ADungeonSubLevelScriptActor ガイド](ADungeonSubLevelScriptActor.ja)
  特別な部屋用サブレベルを作るためのレベルスクリプト親クラスです。
- [UDungeonSubLevelDatabase ガイド](UDungeonSubLevelDatabase.ja)
  スタート部屋、ゴール部屋、ランダム特殊部屋を登録します。
- [ADungeonRoomSensorBase ガイド](ADungeonRoomSensorBase.ja)
  部屋侵入イベント、トラップ、BGM 切り替えなどの基底クラスです。
  どの部屋にどのセンサーを置くかを管理します。
- [UDungeonInteriorDatabase ガイド](UDungeonInteriorDatabase.ja)
  タグを使って家具、装飾、植生を配置します。

## 応用
- [ランタイム処理負荷を軽減する](LoadReduction.ja)
  `ADungeonMainLevelScriptActor` と `UDungeonComponentActivatorComponent` を使い、遠くの Actor、ライト、AI、collision、Tick の負荷を抑えて大きなランタイムダンジョンを快適にします。
- [ミニマップを生成する](GenerateMinimapTexture.ja)
  生成したダンジョンからミニマップを作り、テクスチャ保存や Widget 表示へつなげるガイドです。
- [MissionGraph を適用する](ApplyMissionGraph.ja)
  鍵付き扉と鍵配置を使った攻略ルートを MissionGraph で構成するガイドです。
- [カスタムセレクターガイド](CustomSelector.ja)
  組み込みまたは Blueprint のセレクターオブジェクトで、Mesh Set や各パーツの選択ルールを差し替えます。
- [ロビー接続ガイド](LobbyConnection.ja)
  既存ロビーや開始部屋サブレベルとダンジョンを接続する手順です。

## 最低限必要なアセット
- `Generate parameter` アセット
- `Mesh set database` アセット 2 つ
  1 つは部屋用、もう 1 つは通路用として使うのが基本です。
- 生成結果を確認するためのレベル
  エディタの `Window > DungeonGenerator` でプレビューするか、`ADungeonGenerateActor` をレベルに配置します。

## よくある詰まり方
- 部屋用または通路用の `Mesh set database` が未設定
- `Mesh set database` に床 / 壁 / 天井メッシュが 1 つも入っていない
- サブレベルの `GridSize` が `UDungeonGenerateParameter` の `Theme.HorizontalGridSize` / `Theme.VerticalGridSize` と一致していない
- データベースを編集したのに `Build` を実行していない

## 次に読む
- [Dungeon Generator クイックスタート](QuickStart.ja)
  最短手順でダンジョンを 1 つ生成したい場合の入口です。
- [メッシュパーツを用意する](PrepareMeshParts.ja)
  自前の床 / 壁 / 屋根 / スロープを作り始めたい場合の入口です。
- [メッシュフィットツールを使う](StaticMeshFitTool.ja)
  作成済み Static Mesh のサイズ確認や、グリッドに合わせたコピー生成を行いたい場合はこちらです。
- [ADungeonGenerateActor ガイド](ADungeonGenerateActor.ja)
  レベルに組み込んでゲーム中に生成したい場合はこちらです。
- [ランタイム処理負荷を軽減する](LoadReduction.ja)
  敵、ライト、装飾、コリジョンの多いランタイムダンジョンを快適にしたい場合はこちらです。
- [UDungeonGenerateParameter ガイド](UDungeonGenerateParameter.ja)
  Generate parameter で何を設定するかをまとめて確認できます。

