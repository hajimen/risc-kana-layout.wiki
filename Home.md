# RISCかな配列 Wikiホーム

お問い合わせ等は[issue](https://github.com/hajimen/risc-kana-layout/issues)にお願いします。

## ローマ字テーブルファイル

Google日本語入力用: [google-risc-roman-table.txt](https://github.com/user-attachments/files/17359177/google-risc-roman-table.txt)

他のIME用のファイルにコンバートされたかたは、[issue](https://github.com/hajimen/risc-kana-layout/issues)にお寄せいただけると幸いです。

## RISCかな配列練習器

RISCかな配列を覚えるためのブラウザゲームです。[開く](http://kaoriha.org/risc-kana-layout/)

配列表を印刷して、キーの位置で文字を覚えるのがお勧めです。

- [Basic配列表.pdf](https://github.com/user-attachments/files/17428186/Basic.pdf)
- [Advanced配列表.pdf](https://github.com/user-attachments/files/17428185/Advanced.pdf)
- [Practical配列表.pdf](https://github.com/user-attachments/files/17428184/Practical.pdf)
- [Maniac配列表.pdf](https://github.com/user-attachments/files/17428183/Maniac.pdf)

なおBキーから単発で、Yキーから連続で、ローマ字が打てます。これを利用して、たとえば「ゔぁ」は"bva"で打ちます。

Practicalで全ステージ「たいへんよくできました」を出せば、ローマ字より3割ほど速くなります。
おそらく200～2000時間かかるでしょう。

### 攻略のヒント

- Pは薬指で打ちます。
- 全部で112個しかないのに、呪われてるんじゃないかと思うほど、覚えるのが難しい配列です。覚えられないのは、あなただけではありません。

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
|あ s l|い _ j|う _ o|え e k|お d l|
|か _ l|き v l|く d n|け x l|こ w j|
|きゃ v m|   |きゅ t i|   |きょ w i|
|が v j|ぎ s p|ぐ w m|げ x n|ご s i|
|   |   |   |   |ぎょ e i|
|さ w k|し s j|す s o|せ c l|そ r j|
|しゃ x k|   |しゅ x j|   |しょ g j|
|ざ t k|じ w n|ず d m|ぜ g l|ぞ c i|
|じゃ t m|   |じゅ dv j|   |じょ g i|
|た _ i|ち v n|つ c k|て _ p|と d j|
|ちゃ dw j|   |ちゅ d u|ちぇ wd l|ちょ x i|
|だ w l|   |づ c p|で c n|ど c j|
|な d k|に s n|ぬ dv k|ね t n|の _ n|
|   |   |にゅ e u|   |   |
|は _ m|ひ g n|ふ s m|へ g k|ほ t j|
|   |   |   |   |ひょ g u|
|ば r l|び f p|ぶ r n|べ vd j|ぼ ef i|
|ぱ e l|ぴ w p|ぷ e o|ぺ v p|ぽ e n|
|ま v o|み f m|む s u|め t l|も v k|
|や d o|   |ゆ x u|   |よ d i|
|ゃ g m|   |ゅ e p|   |ょ f u|
|ら f l|り f n|る f k|れ e j|ろ w o|
|   |   |りゅ w u|   |りょ r i|
|わ v i|ゐ t u|   |ゑ dv n|を s k|
|   |   |   |   |   |

|   |   |
|---|---|
|っ|f j|
|ん|_ k|
|ー|f o|
|   |   |

|   |   |
|---|---|
|てぃ|e m|
|でぃ|wd j|
|   |   |

|   |   |
|---|---|
|います|x o|
|された|g o|
|ている|f i|
|である|t o|
|という|d p|
|ました|r o|
|   |   |

|   |   |
|---|---|
|、|_ ,|
|。|_ u|
|「|x m|
|」|c o|
|『|r m|
|』|c m|
|・|_ h|
|（|x p|
|）|r k|
|   |   |

## 広告

RISCかな配列は[DecentKeyboards](https://decentkeyboards.booth.pm/)の宣伝として設計されました。