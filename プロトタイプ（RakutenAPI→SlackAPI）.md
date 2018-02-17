## 小野流、今回のプロトタイプの方針と結果

1. できるだけAWSを使う → すべてAWSで実装しました。PCで使用したのはブラウザのみ。
1. 公開APIを使う → 楽天APIを使いました。

## 何を作ったか

> 「なにから(FROM)/何が来たとき(トリガー)/何をして(アクション)/なにに出力(DEST)」

「楽天商品ランキングAPIから(FROM)/URLにアクセスしたとき(トリガー)/指定された年代性別のトップ10を抽出し(アクション)/SlackのIncoming WebHook に出力(DEST)」

## AWS(Amazon Web Service)

### AWSとは

[AWS(クラウド)超入門 第1回 - Qiita](https://qiita.com/modokkin/items/fc1280eda4356816a3f9)

### 今回使ったAWSのサービス

#### [Amazon S3](https://aws.amazon.com/jp/s3/?hp=tile&so-exp=below) (ストレージ) 
スタティックWebサイト機能を利用しました。サーバーなしで静的Webサイトを作ることができます。

#### [AWS Lambda](https://aws.amazon.com/jp/lambda/?hp=tile&so-exp=below) (イベント発生時にコードを実行) 
FROM と DEST を Python で書きました。サーバは用意する必要ありません。動いている時間で課金されます。リクエストのうち毎月最初の 1,000,000 件は無料。

#### [Amazon API Gateway](https://aws.amazon.com/jp/api-gateway/?hp=tile&so-exp=below) (API構築) 
FROMのLambdaを呼び出すエンドポイントURLを作りました。
#### [Amazon DynamoDB](https://aws.amazon.com/jp/dynamodb/?hp=tile&so-exp=below) (NoSQL DB) 
FROMとDESTの糊付け的役割をもたせました。FROMで受け渡しデータをUPDATEして、UPDATEトリガーでDESTが起動されます。
#### [Amazon CloudWatch](https://aws.amazon.com/jp/cloudwatch/?hp=tile&so-exp=below) (モニタリング) 
アプリケーションログを確認しました。Pythonのprint()の出力は全てログに出力されます。

### 今回のプロタイプでAWSの料金はいくらかかったのか（無料利用期限は終わっています）

2/1 - 2/16 1.68 USD, 換算額 180.00 JPY

## FROM

[楽天API](https://webservice.rakuten.co.jp/document/)

## トリガー

## アクション

## DEST