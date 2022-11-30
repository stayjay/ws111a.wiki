## 資料庫正規化

資料庫正規化，又稱正規化、標準化，是[資料庫](https://zh.wikipedia.org/wiki/%E6%95%B0%E6%8D%AE%E5%BA%93)[設計](https://zh.wikipedia.org/wiki/%E8%AE%BE%E8%AE%A1)的一系列原理和技術，以減少資料庫中數據冗餘，增進數據的一致性。[關係模型](https://zh.wikipedia.org/wiki/%E5%85%B3%E7%B3%BB%E6%A8%A1%E5%9E%8B)的發明者[埃德加·科德](https://zh.wikipedia.org/wiki/%E5%9F%83%E5%BE%B7%E5%8A%A0%C2%B7%E7%A7%91%E5%BE%B7)最早提出這一概念，並於1970年代初定義了[第一正規化](https://zh.wikipedia.org/wiki/%E7%AC%AC%E4%B8%80%E8%8C%83%E5%BC%8F)、[第二正規化](https://zh.wikipedia.org/wiki/%E7%AC%AC%E4%BA%8C%E8%8C%83%E5%BC%8F)和[第三正規化](https://zh.wikipedia.org/wiki/%E7%AC%AC%E4%B8%89%E8%8C%83%E5%BC%8F)的概念，還與Raymond F. Boyce於1974年共同定義了第三正規化的改進正規化——[BC正規化](https://zh.wikipedia.org/wiki/BC%E8%8C%83%E5%BC%8F)。

除外還包括針對[多值相依](https://zh.wikipedia.org/wiki/%E5%A4%9A%E5%80%BC%E4%BE%9D%E8%B5%96)的[第四正規化](https://zh.wikipedia.org/wiki/%E7%AC%AC%E5%9B%9B%E8%8C%83%E5%BC%8F)，[連接相依](https://zh.wikipedia.org/w/index.php?title=%E8%BF%9E%E6%8E%A5%E4%BE%9D%E8%B5%96&action=edit&redlink=1)的[第五正規化](https://zh.wikipedia.org/wiki/%E7%AC%AC%E4%BA%94%E8%8C%83%E5%BC%8F)、[DK正規化](https://zh.wikipedia.org/wiki/DK%E8%8C%83%E5%BC%8F)和[第六正規化](https://zh.wikipedia.org/wiki/%E7%AC%AC%E5%85%AD%E8%8C%83%E5%BC%8F)。

現在資料庫設計最多滿足3NF，普遍認為正規化過高，雖然具有對數據關係更好的約束性，但也導致數據關係表增加而令資料庫IO更易繁忙，原來交由資料庫處理的關係約束現更多在資料庫使用程序中完成。

正規化
正規化如下（從最不規範到規範排序）：

UNF: 非標準化形式
1NF: 第一正規化
2NF: 第二正規化
3NF: 第三正規化
EKNF: 主鍵正規化
BCNF: Boyce–Codd 正規化
4NF: 第四正規化
ETNF: 關鍵元組正規化
5NF: 第五正規化
DKNF: 域鍵正規化
6NF: 第六正規化