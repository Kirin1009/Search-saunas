# REVIEW.md — 岐阜サウナマスタ v1 人間検収リスト

生成日: 2026-08-14 / 総件数: 72件

この指示書に基づき、v0 CSVが存在しなかったため実在施設のWeb検索から新規作成しました。
sauna-ikitai.comは使用せず、Googleマップのパネル/ピン座標も転記していません。

## サマリ
- address充足率: 70/72 (97.2%)
- bbox内: 72/72 (エラー: 0件)
- address_confidence: low: 15件
- 座標100m未満の近接候補(重複可能性): 3件

## 1. address_confidence: low (公式サイトが見つからず紹介・地図サイトの住所を暫定採用)

- `gifu005` 公園の湯（岐阜市）— source: https://www.mapion.co.jp/phonebook/M09017/21201/22130026694/
- `gifu006` 金太郎湯（岐阜市）— source: http://1010gifu.com/map/kintaroyu/
- `gifu007` かぎや温泉（岐阜市）— source: https://itp.ne.jp/info/210863630300000899/
- `gifu008` 松乃湯（岐阜市）— source: https://www.navitime.co.jp/poi?spot=00011-050023812
- `gifu009` ゆのヤマヨ（岐阜市）— source: https://www.mapion.co.jp/phonebook/M09017/21201/22130043149/
- `gifu018` 竹内浴場（大垣市）— source: https://www.navitime.co.jp/poi?spot=00011-050876225
- `gifu019` 都湯（大垣市）— source: http://mie-sento.com/list_file2/gifu/oogaki_miyakoyu.htm
- `gifu020` 湯の花湯（大垣市）— source: https://map.yahoo.co.jp/v3/place/ks-VN8y3ECE
- `gifu042` Villa Sanctuary（郡上市）— source: https://villa-sanctuary.com/
- `gifu043` sauna&villa Higenos（ヒゲノス）（郡上市）— source: https://www.airbnb.jp/rooms/1426425144745891523
- `gifu044` 四季の里（郡上市）— source: https://gujo-shikinosato.com/
- `gifu056` ゆうとぴあ稲荷湯（高山市）— source: https://yutopia-takayama.net/
- `gifu057` ひだまりの湯（高山市）— source: https://www.supersento.com/chubu/gifu/hi.html
- `gifu061` FAV LUX 飛騨高山（高山市）— source: https://fav-hotels.com/hotels/lux/hidatakayama/spa/
- `gifu068` クアガーデン露天風呂（下呂市）— source: https://www.gero-spa.com/spot/detail_4.html

## 2. 近接重複候補 (同一市町村内・座標100m未満)

- `gifu029` 天然温泉 池田温泉 本館 ⇔ `gifu030` 池田温泉 新館（池田町, 距離約0m）— 施設名の表記ゆれ/同一敷地の可能性。人手で名寄せ判断してください。
- `gifu032` ITADORI SAUNA ⇔ `gifu033` 寺子屋サウナ（関市, 距離約0m）— 施設名の表記ゆれ/同一敷地の可能性。人手で名寄せ判断してください。
- `gifu056` ゆうとぴあ稲荷湯 ⇔ `gifu061` FAV LUX 飛騨高山（高山市, 距離約0m）— ※どちらも住所不明で市町村中心にフォールバックした座標のため一致しているだけで、実際の重複ではない可能性が高い。住所確定後に再ジオコーディングが必要。

## 3. 必須フィールド欠損

- `gifu056` ゆうとぴあ稲荷湯（高山市）— 欠損: address
- `gifu061` FAV LUX 飛騨高山（高山市）— 欠損: address

## 4. bboxエラー（岐阜県範囲外の座標）

(該当なし)

## 5. その他の要検収事項

- `gifu059` 飛騨花里の湯 高山桜庵: 収集エージェントが当初sauna-ikitai.comを出典として温度情報(サウナ106℃/水風呂16℃)を記載していたため、絶対ルール違反として当該数値を削除しsource_urlを公式サイトに差し替え済み。温度の再確認が必要です。
- `gifu029/030`(池田温泉 本館/新館)、`gifu032/033`(ITADORI SAUNA/寺子屋サウナ)は国土地理院のジオコーディングで同一座標になっています。番地が異なるため実際には近接した別施設・別棟の可能性が高いですが、上記の近接重複候補と合わせて目視確認してください。
- 温泉・銭湯は公式サイトにサウナ室温・水風呂温度の記載がないケースが多く、`sauna_temp`/`mizu_temp`は多くの行でnullのままです（捏造回避のため意図的な空欄です）。
