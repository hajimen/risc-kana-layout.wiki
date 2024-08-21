# RISCかな配列 Wikiホーム

お問い合わせ等は[issue](https://github.com/hajimen/risc-kana-layout/issues)にお願いします。

## ローマ字テーブルファイル

Google日本語入力用: [google-risc-roman-table.txt](https://github.com/user-attachments/files/16683754/google-risc-roman-table.txt)

他のIME用のファイルにコンバートされたかたは、[issue](https://github.com/hajimen/risc-kana-layout/issues)にお寄せいただけると幸いです。

## RISCかな配列練習器

RISCかな配列を覚えるためのブラウザゲームです。[開く](http://kaoriha.org/risc-kana-layout/)

配列表を印刷して、英単語のように覚えるのがお勧めです。

- [Basic配列表.pdf](https://github.com/user-attachments/files/16683756/basic.pdf)
- [Advanced配列表.pdf](https://github.com/user-attachments/files/16683758/advanced.pdf)
- [Practical配列表.pdf](https://github.com/user-attachments/files/16683759/practical.pdf)
- [Maniac配列表.pdf](https://github.com/user-attachments/files/16683762/maniac.pdf)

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
|あ f l|い _ j|う _ o|え b k|お d j|
|ぁ v m|ぃ ef k|ぅ vd l|ぇ t u|ぉ t p|
|   |うぃ t n|   |うぇ dw k|うぉ ef i|
|ゔぁ ef j|ゔぃ wd u|ゔ ef p|ゔぇ vd o|ゔぉ wd p|
|か _ l|き _ h|く d l|け e l|こ s j|
|きゃ c p|   |きゅ q i|   |きょ w i|
|が v k|ぎ s p|ぐ b n|げ e n|ご r o|
|ぎゃ ef l|   |ぎゅ r m|   |ぎょ t i|
|さ g l|し _ n|す c j|せ w k|そ t j|
|しゃ r k|   |しゅ e j|しぇ dw o|しょ x j|
|ざ x l|じ w n|ず c n|ぜ r l|ぞ f i|
|じゃ w h|   |じゅ fe j|じぇ w p|じょ x i|
|た f k|ち e k|つ g k|て w l|と _ i|
|ちゃ d h|   |ちゅ e i|ちぇ fe l|ちょ s i|
|だ q k|ぢ dv o|づ t k|で v n|ど b j|
|な d k|に w j|ぬ dv k|ね x n|の _ p|
|にゃ dw j|   |にゅ v u|   |にょ ef m|
|は f n|ひ r j|ふ c l|へ t l|ほ q j|
|ひゃ dv j|   |ひゅ fe k|   |ひょ g u|
|ふぁ dw l|ふぃ vd j|   |ふぇ t m|ふぉ v h|
|ば b l|び v o|ぶ r n|べ d p|ぼ v i|
|びゃ dv p|   |びゅ s u|   |びょ q u|
|ぱ w o|ぴ b h|ぷ s o|ぺ b p|ぽ q n|
|ぴゃ dv h|   |ぴゅ c h|   |ぴょ e u|
|ま v l|み f p|む f u|め q l|も g j|
|みゃ ef n|   |みゅ vd i|   |みょ x u|
|や c k|   |ゆ b i|   |よ d i|
|ゃ wd o|   |ゅ r p|   |ょ fe h|
|ら s l|り d n|る v j|れ g n|ろ g i|
|りゃ w m|   |りゅ w u|   |りょ c i|
|わ s n|ゐ wd h|   |ゑ c m|を s k|
|   |   |   |   |   |

|   |   |
|---|---|
|っ|f j|
|ゎ|dv u|
|ん|_ k|
|ー|d o|
|   |   |

|   |   |
|---|---|
|てぃ|s h|
|でぃ|f h|
|でゅ|d u|
|とぅ|wd k|
|どぅ|dw h|
|   |   |

|   |   |
|---|---|
|います|r i|
|された|t o|
|ている|e o|
|である|c o|
|という|v p|
|ました|b o|
|ません|g o|
|ように|x k|
|わたし|e m|
|   |   |

|   |   |
|---|---|
|あります|x o|
|ください|q o|
|   |   |

|   |   |
|---|---|
|、|_ m|
|。|_ u|
|「|d m|
|」|f o|
|『|s m|
|』|g p|
|・|e h|
|（|g h|
|）|e p|
|   |   |

## 広告

RISCかな配列は[DecentKeyboards](https://decentkeyboards.booth.pm/)の宣伝として設計されました。