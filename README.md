# ARスタンプラリー(大分県内の小学校向け・提案用デモ)

## ▶ すぐ試す(カメラなし・パソコンでもOK)

| 試したいこと | 開くページ |
|---|---|
| ゲームを選んで遊ぶ | [スポットを選ぶ画面](https://ivyc259005kaku.github.io/ar-stamp-rally-demo/?debug&skip) |
| ゆずの実験ゲーム | [スポット6](https://ivyc259005kaku.github.io/ar-stamp-rally-demo/?debug&skip&spot=6) |
| 梨のミニゲーム | [スポット1](https://ivyc259005kaku.github.io/ar-stamp-rally-demo/?debug&skip&spot=1) |
| エンディングを見る | [エンディング](https://ivyc259005kaku.github.io/ar-stamp-rally-demo/?debug&skip&end) |
| 最初から(オープニングつき) | [オープニングから](https://ivyc259005kaku.github.io/ar-stamp-rally-demo/?debug) |
| カメラで本番を試す | [ARマーカー一覧](https://ivyc259005kaku.github.io/ar-stamp-rally-demo/markers.html)(画面のマーカーにスマホやiPadを向けます) |

本番では、iPadのカメラで目印(マーカー)を読みとって遊びます。上のリンクは、マーカーがなくても画面のボタンで各ゲームを試せる「確認用」のページです。

> **提案用デモです。無断使用・無断転載を禁じます。** 詳しくは [LICENSE.txt](LICENSE.txt) を見てください。
> Copyright (c) 2026 賀来 らら (Lara Kaku). All rights reserved.

## これは何?
小学校5・6年生が、学校のiPad(横向き)で遊ぶ、スタンプラリーです。
iPadのカメラで、9か所に貼った「目印(マーカー)」を読みとると、ミニゲームとクイズが始まります。
由布市庄内町の特産品(梨・千両なす・いちご・トマト・ほうれんそう・ゆず・ブルーベリー・由布岳・ミツマタ)を、遊びながら学べます。
アプリのインストールは不要です。ブラウザ(Safari)で開くだけで動きます。

## 公開ページ
- 本番用(iPadのカメラを使います):https://ivyc259005kaku.github.io/ar-stamp-rally-demo/
- ARマーカー一覧:https://ivyc259005kaku.github.io/ar-stamp-rally-demo/markers.html
- パソコンで本番用のページを開くと、右下に「カメラなしで試す」と「マーカー一覧」のボタンが出ます。

## 遊び方の流れ
1. オープニング(かぐらちゃんが、庄内神楽祭りの前に町を案内)
2. 9か所のマーカーにiPadをむける → ミニゲーム → クイズ → スタンプ
3. 9つそろうと、神楽のぶたいのじゅんび(最後のゲーム)
4. エンディング

## カメラなしで試すには(確認用)
ページのURLのうしろに、次の文字を付けて開きます。

| 付ける文字 | できること |
|---|---|
| `?debug` | 画面に1〜9と「さいご」のボタンが出て、好きなゲームを選べる |
| `?debug&skip` | オープニングと「あそびかた」を飛ばす |
| `?debug&skip&spot=1` 〜 `spot=9` | そのスポットのゲームだけを開く |
| `?debug&skip&end` | エンディングだけを見る |

## 使っている技術
HTML / CSS / JavaScript、A-Frame 1.4.2(3Dの表示)、MindAR 1.2.5(カメラで目印の絵を見つける部品。中で TensorFlow.js を使用)、GitHub Pages(ページの公開)。
スタンプの記録は、そのiPadの中にだけ保存します。個人情報は集めません。

## 制作について
大分県内の高校から、小学生向けARスタンプラリーの依頼があり、提案用のデモとして個人で制作しました(今回は不採用)。
企画・キャラクターの設計・問題づくり・動作確認は、賀来 らら が行いました。
プログラムと素材づくりの一部は、AI(Claude)の支援を受けています。内容と動きは、自分で確認しています。
