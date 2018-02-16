## 小野流、今回のプロトタイプの方針と結果

1. できるだけAWSを使う → すべてAWSで実装しました。PCで使用したのはブラウザのみ。
1. 公開APIを使う → 楽天APIを使いました。

## AWS(Amazon Web Service)

[AWS入門](https://qiita.com/modokkin/items/fc1280eda4356816a3f9)

### 今回使ったAWSのサービス

#### [Amazon S3](https://aws.amazon.com/jp/s3/?hp=tile&so-exp=below) (ストレージ) 
スタティックWebサイト機能を利用しました。

1. [AWS Lambda](https://aws.amazon.com/jp/lambda/?hp=tile&so-exp=below) (イベント発生時にコードを実行) FROM と DEST を Python で書きました。
1. [Amazon API Gateway](https://aws.amazon.com/jp/api-gateway/?hp=tile&so-exp=below) (API構築) FROMのLambdaを呼び出すエンドポイントURLを作りました。
1. [Amazon DynamoDB](https://aws.amazon.com/jp/dynamodb/?hp=tile&so-exp=below) (NoSQL DB) FROMとDESTの糊付け的役割をもたせました。FROMで受け渡しデータをUPDATEして、UPDATE終了を契機にDESTが起動されます。
1. [Amazon CloudWatch](https://aws.amazon.com/jp/cloudwatch/?hp=tile&so-exp=below) (モニタリング) アプリケーションログを見ることができます。Pythonのprint()の出力は全てログに出力されます。

## FROM

[楽天API](https://webservice.rakuten.co.jp/document/)

## トリガー

## アクション

## DEST