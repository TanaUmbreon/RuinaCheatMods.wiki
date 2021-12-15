# Ruina Cheat MODs Wiki

ゲーム「Library Of Ruina」のMOD第3弾です。以下のMODを個別に追加します。

- [Book Drop Rate Changer](#Book-Drop-Rate-Changer)
- [Testing Assist Gift](#Testing-Assist-Gift)

## Book Drop Rate Changer

敵が落とす本の数を倍増させるチート系MODです。  
初期設定では落とす本の数が2倍になります。

当MODに付属する設定ファイル `ModSettings.json` をメモ帳などで開いて編集することで、ドロップする本の数を `0.0` ～ `10.0` 倍の範囲で変更することができます。  
倍率をどれだけ小さくしても、本は最低1冊ドロップします。

倍率の変更はゲームの起動中でも可能で、変更すれば即適用されます。

## Testing Assist Gift

敵味方全てのキャラクターに対して、個別に以下の効果を与えるチート系MODです。

- 体力、混乱抵抗値、光の最大値を増加させることができます。
- 幕の開始時に、体力、混乱抵抗値、光を一定量回復させることができます。
- 幕の開始時に、一部の状態(パワー、虚弱、火傷など)を付与させることができます。

MOD制作者に向けて接待での動作テストをアシストする想定で作成しています。

### 仕様

- セーブデータをロードした時、**各階層の指定司書**に以下の戦闘表象を追加します。  
  |戦闘表象名|装備位置|効果|
  |:--|:--|:--|
  |月光の輪|目|全てのキャラクターに対してカスタマイズされた様々な効果を発揮する|
- この戦闘表象を装着した指定司書が舞台に参加した時、設定ファイル `ModSettings.json` に従って敵味方それぞれのキャラクターに効果を適用します。  
  効果が適用されているキャラクターには以下の状態が付与されます。  
  |状態名|アイコン|効果|
  |:--|:-:|:--|
  |月光の輪|<img src="https://github.com/TanaUmbreon/RuinaCheatMods/blob/main/TestingAssistGift/ArtWork/BufIcon/MoonlightRingBuf.png" alt="[月光の輪]" width="24px" height="24px">|カスタマイズされた様々な効果を発揮する<br>(効果名：*{適用中の効果名}*)|
- 設定ファイルの変更はゲームの起動中でも可能で、変更すれば次の舞台の開始時に適用されます。
- 接待に参加した各司書に以下の特殊バトルページを追加します。これを使用することでも設定ファイルの変更を即座に適用されます。  
  |ページ名|コスト|性能|
  |:--|:-:|:--|
  |設定リロード<br><img src="https://github.com/TanaUmbreon/RuinaCheatMods/blob/main/TestingAssistGift/ArtWork/Cards/Reload.png" alt="[設定リロード]" width="140px">|0|[装着時発動] 設定リロードを行う|
- ~~戦闘表象と効果アイコンが某ブ○ッキーの額の輪っかなのは作者の趣味(殴~~