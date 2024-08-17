# RISCかな配列 Wikiホーム

お問い合わせ等は[issue](https://github.com/hajimen/risc-kana-layout/issues)にお願いします。

## ローマ字テーブルファイル

Google日本語入力用: [google-risc-roman-table.txt](https://github.com/user-attachments/files/16462822/google-risc-roman-table.txt)

他のIME用のファイルにコンバートされたかたは、[issue](https://github.com/hajimen/risc-kana-layout/issues)にお寄せいただけると幸いです。

## RISCかな配列練習器

RISCかな配列を覚えるためのブラウザゲームです。[開く](http://kaoriha.org/risc-kana-layout/)

配列表を印刷して、英単語のように覚えるのがお勧めです。

- [Basic配列表.pdf](https://github.com/user-attachments/files/16517117/basic.pdf)
- [Advanced配列表.pdf](https://github.com/user-attachments/files/16517118/advanced.pdf)
- [Practical配列表.pdf](https://github.com/user-attachments/files/16517119/practical.pdf)
- [Maniac配列表.pdf](https://github.com/user-attachments/files/16517120/maniac.pdf)

Practicalで全ステージ「たいへんよくできました」を出せば、ローマ字よりだいぶ速くなります。
おそらく200～2000時間かかるでしょう。

### 攻略のヒント

- QとPは薬指で打ちます。
- かな→打鍵列と同時に打鍵列→かなも覚えるのが早道。
- 全部で157個しかないのに、呪われてるんじゃないかと思うほど、覚えるのが難しい配列です。覚えられないのは、あなただけではありません。

## RISCかな配列とは

ローマ字入力を打ちやすく改良したのがRISCかな配列です。

Google日本語入力のローマ字テーブルをカスタマイズすることで、WindowsやmacOSで使えます。

残念ながら、iOSやAndroidのIMEにはそのカスタマイズ機能がないので使えません。

ローマ字の規則性をなくすことで、一般的なQWERTY配列キーボードで打ちやすくなるよう最適化してあります。

規則性がないので、覚えるのはローマ字よりずっと難しくなっています。

設計に用いたコードは[このレポジトリ](https://github.com/hajimen/risc-kana-layout)に、設計の詳細は[RISC-kana-layout.md](https://github.com/hajimen/risc-kana-layout/tree/main/doc/RISC-kana-layout.md)にあります。

## 配列表

RISCかな配列は、左手0～2打→右手1打の打鍵列で1モーラを出力します。"_"は、右手だけで完結すること、すなわち左手で打つキーがないことを示しています。

|   |   |   |   |   |
|---|---|---|---|---|
|あ d n|い _ j|う _ o|え g j|お f p|
|ぁ c h|ぃ vd j|ぅ ef u|ぇ wd n|ぉ wd m|
|   |うぃ ef j|   |うぇ dw k|うぉ ef n|
|ゔぁ dw p|ゔぃ x i|ゔ v u|ゔぇ wd p|ゔぉ wd l|
|か _ n|き d j|く d k|け q o|こ b k|
|きゃ b m|   |きゅ g i|   |きょ b p|
|が f o|ぎ d i|ぐ v m|げ s l|ご t k|
|ぎゃ ef o|   |ぎゅ x h|   |ぎょ f i|
|さ s o|し f j|す q k|せ d o|そ v p|
|しゃ r j|   |しゅ q p|しぇ fe k|しょ w p|
|ざ b o|じ q j|ず c n|ぜ x o|ぞ s p|
|じゃ x m|   |じゅ r p|じぇ b i|じょ t j|
|た s k|ち b j|つ w k|て w o|と _ p|
|ちゃ g n|   |ちゅ t p|ちぇ fe o|ちょ x p|
|だ v o|ぢ t h|づ w i|で w j|ど e p|
|な v k|に v j|ぬ d h|ね q l|の _ l|
|にゃ vd m|   |にゅ s i|   |にょ wd j|
|は e j|ひ g o|ふ f n|へ e n|ほ x j|
|ひゃ dv n|   |ひゅ dw o|   |ひょ e i|
|ふぁ dw n|ふぃ dv l|   |ふぇ r i|ふぉ dv p|
|ば v n|び f l|ぶ e o|べ c m|ぼ dw j|
|びゃ f u|   |びゅ dv k|   |びょ c i|
|ぱ w n|ぴ g m|ぷ b l|ぺ q n|ぽ w m|
|ぴゃ dw l|   |ぴゅ t m|   |ぴょ q i|
|ま _ h|み d m|む f m|め c o|も e k|
|みゃ ef m|   |みゅ vd k|   |みょ fe j|
|や w h|   |ゆ ef p|   |よ d p|
|ゃ vd l|   |ゅ t u|   |ょ dv m|
|ら s n|り s j|る c k|れ c j|ろ g p|
|りゃ s h|   |りゅ t i|   |りょ c p|
|わ x k|ゐ wd o|   |ゑ vd n|を g k|
|   |   |   |   |   |

|   |   |
|---|---|
|っ|f k|
|ゎ|fe i|
|ん|_ k|
|ー|d l|
|   |   |

|   |   |
|---|---|
|てぃ|q m|
|でぃ|s m|
|でゅ|t o|
|とぅ|dv o|
|どぅ|vd o|
|   |   |

|   |   |
|---|---|
|います|r k|
|された|t l|
|ている|w l|
|である|g l|
|という|v l|
|ました|b n|
|ません|c l|
|ように|x n|
|わたし|ef k|
|   |   |

|   |   |
|---|---|
|あります|e m|
|ください|t n|
|   |   |

|   |   |
|---|---|
|、|_ i|
|。|_ m|
|「|_ u|
|」|e l|
|『|r n|
|』|r m|
|・|r o|
|（|x l|
|）|r l|
|   |   |

## 広告

RISCかな配列は[DecentKeyboards](https://decentkeyboards.booth.pm/)の宣伝として設計されました。