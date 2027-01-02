# AK Piano

実物のピアノの振動を計算で再現する、**無料のピアノ音源**です。
単体で動くアプリと、DAW で使うプラグインが入っています。録音した音は使っていないので、サイズが小さく、弾く強さに合わせて音がなめらかに変わります。

![AK Piano の画面](images/ak-piano.png)

## ダウンロード

| | 入っているもの | 対応 |
|---|---|---|
| **[Windows 版](https://github.com/r-akasako/ak-piano/releases/latest/download/AK-Piano-Windows.zip)**（約 9 MB） | アプリ・VST3 | Windows 10 / 11（64 ビット） |
| **[Mac 版](https://github.com/r-akasako/ak-piano/releases/latest/download/AK-Piano-Mac.zip)**（約 35 MB） | アプリ・VST3・Audio Units | macOS 11 以降（Intel / Apple シリコン） |

Mac 版は、自動検査で動作を確かめていますが、実際の Mac での演奏はまだ確認できていません。うまく動かないときは、[Issues](https://github.com/r-akasako/ak-piano/issues) から教えていただけると助かります。

**[サンプル音を聴く](https://github.com/r-akasako/ak-piano/raw/main/audio/AK-Piano-demo.mp3)**（約 60 秒の MP3。Grand S、プリセット「Pop」）

## 特長

- **3 つのピアノ**：Grand S、Grand Y、Upright
- **すぐ使えるプリセット**：Pop、Ballad、Jazz、Concert など 17 種類
- **ハーフペダル対応**：ペダルを踏む深さで、響きの長さが変わります
- **音作り**：明るさ、強弱の幅、共鳴、イコライザー、リバーブなどをつまみで調整できます

## インストール

### Windows

1. ダウンロードした ZIP を右クリックして「すべて展開」を選びます
2. **AK-Piano-Setup.exe** を実行します
3. 「Windows によって PC が保護されました」と出たら、**「詳細情報」→「実行」** を押します
4. 画面の案内に沿って進めます。場所は、通常はそのままで大丈夫です

### Mac

1. ダウンロードした ZIP を開き、**AK-Piano.pkg** をダブルクリックします
2. 開けないという表示が出たら、その表示を閉じます
3. **「システム設定」→「プライバシーとセキュリティ」** を開き、下のほうにある **「このまま開く」** を押します
4. 画面の案内に沿って進めます

### 警告が出る理由

個人制作の無料ソフトなので、有料の「発行元の署名」や「Apple の公証」をつけていません。そのため、Windows と Mac は「発行元を確認できないソフト」として警告を出します。
安全のため、必ずこのページからダウンロードしてください。ファイルが本物かどうかは、[配布ページ](https://github.com/r-akasako/ak-piano/releases/latest)に載せている SHA-256 の値でも確かめられます。

## 使いはじめ

- **アプリ**：左上の Options → Audio/MIDI Settings で、音の出力先と MIDI 鍵盤を選びます。鍵盤がなくても、画面の鍵盤をマウスで弾けます
- **DAW**：楽器（インストゥルメント）の一覧から AK Piano を選びます。ブランド名は AK Soft と表示されます。出てこないときは、プラグインを再スキャンしてください
- **音が途切れるとき**：Eco ボタンを押すか、Audio buffer size を大きくしてください

## 推奨スペック

- CPU：2018 年以降の Core i5 / Ryzen 5 以上、または Apple シリコン
- メモリー：8 GB 以上（最低 4 GB）
- 空き容量：100 MB
- 画面：1280 × 720 以上
- 遅れを少なく弾くには、オーディオインターフェースの使用をおすすめします

## ほかのソフト

[AK Soft のホームページ](https://r-akasako.github.io/)で、全部のソフトをまとめて見られます。

- [AK Comp](https://github.com/r-akasako/ak-comp)：つまみ 1 つの無料コンプレッサー
- [AK Reverb](https://github.com/r-akasako/ak-reverb)：歌と各楽器用のプリセットが 107 種類入った、無料のリバーブ
- [AK Master](https://github.com/r-akasako/ak-master)：曲全体に入れるだけで、音を整えてちょうどいい音量にする、無料のマスタリング用エフェクト
- [AK Crazy FX](https://github.com/r-akasako/ak-crazy-fx)：音をめちゃくちゃに変える飛び道具を 15 個集めた、無料のエフェクト集
- [AK Pump](https://github.com/r-akasako/ak-pump)：曲のテンポに合わせて音量を動かし、ダンス曲のような「うねり」を付ける、無料のエフェクト
- [AK Sound Position](https://github.com/r-akasako/ak-sound-position)：楽器が部屋のどこで鳴っているかを、絵を見ながら決める、無料のエフェクト

## 権利について

AK Piano は R.Akasako が制作した無料のソフトです。
音の計算に使った録音の作者とライセンスは [CREDITS.txt](CREDITS.txt)、組み込んでいるソフトウェア部品のライセンスは [LICENSES.txt](LICENSES.txt) に書いてあります。

このソフトは現状のまま提供します。使用したことで生じた損害について、制作者は責任を負いません。

VST は Steinberg Media Technologies GmbH の登録商標です。
