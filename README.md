# linebot

千葉県の Go To Eat で食事券を使える店を、LINE で話しかけて探せる BOT の試作です。「海鮮 居酒屋」のような文章から、近い内容の店を3つ返します。

作った過程は Qiita の連載「[千葉県Go To EAT向けに店舗検索BOT（AI LINE BOT）を作った話](https://qiita.com/Haradasn/items/3078bbca437a4046aab5)」に書いています。

> 2020年11月に作ったもので、今は動かしていません。

## ファイル

| ファイル | 役割 |
| --- | --- |
| `scraping1.py` / `scraping2.py` | 店舗一覧に、店の情報を付け足す |
| `traning.py` | 店の情報から、文章の近さを測るモデル（Doc2Vec）を作る |
| `search.py` | 手元で検索を試す |
| `python_daemon.py` | LINE からのメッセージに答えるサーバー（Flask） |

## 技術

Python / MeCab / gensim（Doc2Vec）/ Flask / LINE Messaging API

店舗データと学習済みモデルは含めていません。LINE のトークンは、各自のものを設定する必要があります。
