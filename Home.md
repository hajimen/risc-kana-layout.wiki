# RISCかな配列 Wikiホーム

お問い合わせ等は[issue](https://github.com/hajimen/risc-kana-layout/issues)にお願いします。

## RISCかな配列練習器

RISCかな配列を覚えるためのブラウザゲームです。[開く](http://kaoriha.org/risc-kana-layout/)

配列表を印刷して、キーの位置で文字を覚えるのがお勧めです。

- [Basic配列表.pdf](https://github.com/user-attachments/files/17946761/Basic.pdf)
- [Advanced配列表.pdf](https://github.com/user-attachments/files/17946764/Advanced.pdf)
- [Practical配列表.pdf](https://github.com/user-attachments/files/17946774/Practical.pdf)
- [Maniac配列表.pdf](https://github.com/user-attachments/files/17946782/Maniac.pdf)
- [全配列表.pdf](https://github.com/user-attachments/files/17946786/All.pdf)

なおBキーから単発で、Yキーから連続で、ローマ字が打てます。これを利用して、たとえば「ゔぁ」は"bva"で打ちます。

全レベル・全ステージで「たいへんよくできました」を出せば、ローマ字で人類最速の人よりも速くなっています。
おそらく500～2000時間かかるでしょう。

全部で112個しかないのに、呪われてるんじゃないかと思うほど、覚えるのが難しい配列です。覚えられないのは、あなただけではありません。
この配列を覚えるのが難しくなっているメカニズムを研究する価値があるのではないかと思います。
きっと生物の脳や認知機能についての発見があるでしょう。それほどまでに直感に反する難しさです。
この話の続きは[RISCかな配列を覚えるのはなぜそんなに難しいのか](https://github.com/hajimen/risc-kana-layout/wiki/RISC%E3%81%8B%E3%81%AA%E9%85%8D%E5%88%97%E3%82%92%E8%A6%9A%E3%81%88%E3%82%8B%E3%81%AE%E3%81%AF%E3%81%AA%E3%81%9C%E3%81%9D%E3%82%93%E3%81%AA%E3%81%AB%E9%9B%A3%E3%81%97%E3%81%84%E3%81%AE%E3%81%8B)にて。

## ローマ字テーブルファイル

Google日本語入力用: [google-risc-romantable.txt](https://github.com/user-attachments/files/17946894/google-risc-romantable.txt)

他のIME用のファイルにコンバートされたかたは、[issue](https://github.com/hajimen/risc-kana-layout/issues)にお寄せいただけると幸いです。

## RISCかな配列とは

ローマ字入力を打ちやすく改良したのがRISCかな配列です。

Google日本語入力のローマ字テーブルをカスタマイズすることで、WindowsやmacOSで使えます。

残念ながら、iOSやAndroidのIMEにはそのカスタマイズ機能がないので使えません。

ローマ字の規則性をなくすことで、一般的なQWERTY配列キーボードで打ちやすくなるよう最適化してあります。

規則性がないので、覚えるのはローマ字よりずっと難しくなっています。

設計に用いたコードは[このリポジトリ](https://github.com/hajimen/risc-kana-layout)に、設計の詳細は[RISC-kana-layout.md](https://github.com/hajimen/risc-kana-layout/tree/main/doc/RISC-kana-layout.md)にあります。

## 配列表

RISCかな配列は、左手0～2打→右手1打の打鍵列で1モーラを出力します。"_"は、右手だけで完結すること、すなわち左手で打つキーがないことを示しています。

|   |   |   |   |   |
|---|---|---|---|---|
|あ s l|い _ j|う _ o|え e k|お d l|
|か _ l|き v l|く d n|け x l|こ w j|
|きゃ ds n|   |きゅ s u|   |きょ s i|
|が v j|ぎ x o|ぐ w m|げ x n|ご w o|
|   |   |   |   |ぎょ v u|
|さ w k|し s j|す s o|せ e l|そ r j|
|しゃ x k|   |しゅ e i|   |しょ x j|
|ざ g k|じ e n|ず d m|ぜ g l|ぞ c o|
|じゃ r p|   |じゅ sd j|   |じょ r i|
|た _ i|ち c k|つ v k|て _ p|と d j|
|ちゃ df j|   |ちゅ f u|ちぇ sd l|ちょ g i|
|だ c l|   |づ c p|で c n|ど c j|
|な d k|に s n|ぬ sd k|ね g n|の _ n|
|   |   |にゅ w u|   |   |
|は _ m|ひ w n|ふ v m|へ r k|ほ g j|
|   |   |   |   |ひょ c u|
|ば r l|び f p|ぶ r n|べ fd j|ぼ ds i|
|ぱ e p|ぴ s p|ぷ w p|ぺ fe j|ぽ ds j|
|ま v o|み s m|む e u|め w l|も s k|
|や d o|   |ゆ g u|   |よ d i|
|ゃ f m|   |ゅ g p|   |ょ d u|
|ら f l|り v n|る f k|れ e j|ろ w i|
|   |   |りゅ x u|   |りょ c i|
|わ v i|ゐ sd h|   |ゑ fe p|を f n|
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
|でぃ|ef j|
|   |   |

|   |   |
|---|---|
|います|g o|
|された|e o|
|ている|f i|
|である|r o|
|という|d p|
|ました|x i|
|   |   |

|   |   |
|---|---|
|、|_ ,|
|。|_ u|
|「|g m|
|」|v p|
|『|r m|
|』|c m|
|・|_ h|
|（|x p|
|）|x m|
|   |   |

## 広告

RISCかな配列は[DecentKeyboards](https://decentkeyboards.booth.pm/)の宣伝として設計されました。