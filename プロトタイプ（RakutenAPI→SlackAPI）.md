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

### 楽天API
[楽天API](https://webservice.rakuten.co.jp/document/)

[楽天商品ランキングAPI](https://webservice.rakuten.co.jp/api/ichibaitemranking/)

### AWS Lambdaのソースコード（Python）

	import boto3
	import json
	import time
	import decimal
	from botocore.vendored import requests
	
	def lambda_handler(event, context):
	
		url = 'https://app.rakuten.co.jp/services/api/IchibaItem/Ranking/20170628'
		payload = {
			'format': 'json',
			'applicationId': '1a9e7fed3a2e4411d1bb8df4e1adcc30',
			'age': event['queryStringParameters']['age'],
			'sex': event['queryStringParameters']['sex'],
		}
		api_res = requests.get(url, params=payload)
		api_json = api_res.json()
		title = api_json['title']
		items = []
		for api_item in api_json['Items'][:10]:
			api_item = api_item['Item']
			items.append({
				'rank': api_item['rank'],
				'item_name': api_item['itemName'],
				'item_price': api_item['itemPrice'],
				'medium_image_url' : api_item['mediumImageUrls'][0]['imageUrl'],
				'item_url': api_item['itemUrl']
			})
		
		delivery_data = {
			'title':  api_json['title'],
			'items':  items
		}
	
		dynamodb = boto3.resource('dynamodb')
		table = dynamodb.Table("Gluing")
		table.put_item(
			Item = {
				'id': 'RecipeId_00001',
				'DeliveryData': delivery_data,
				'updated_at': decimal.Decimal(str(time.time()))
			}
		)
		
		return {
			'statusCode': '200',
			'body': json.dumps(
				{
					'result': 'ok',
					'delivery_data': delivery_data
				},
				ensure_ascii=False
			),
			'headers': {
				'Content-Type': 'application/json; charset=utf-8',
			},
		}

## トリガー
[http://z-ifttt.s3-website-us-east-1.amazonaws.com](http://z-ifttt.s3-website-us-east-1.amazonaws.com) (Amazon S3で作った静的Webサイト)

## アクション

### AWS Lambdaのソースコード（Python）
	import json
	from botocore.vendored import requests
	
	def lambda_handler(event, context):
		print("### {} ###".format(dir(context)))
		print("### {} ###".format(context.aws_request_id))
		url = 'https://hooks.slack.com/services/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'
	
		for cnt, record in enumerate(event['Records']):
			if cnt > 0:
				break
			print("{}: {} {}".format(cnt, record['eventName'], record['dynamodb'].keys()))
			if record['eventName'] == 'MODIFY':
				data = record['dynamodb']['NewImage']['DeliveryData']['M']
				text = data['title']['S']
				attachments = []
				for item in data['items']['L']:
					attachment = {
						'color': 'good',
						"title": "第 {} 位 - ¥{:,d}".format(item['M']['rank']['N'], int(item['M']['item_price']['S'])),
						"title_link": item['M']['item_url']['S'],
						'thumb_url': item['M']['medium_image_url']['S'],
						'fields': [
							{
								"value": item['M']['item_name']['S'],
							}
						]
					}
					attachments.append(attachment)
			
				payload = {
					'text': text,
					'username': 'Z-IFTTT by Koji ONO',
					'channel': '#notify-ifttt',
					'attachments': attachments
				}
				r = requests.post(url, data=json.dumps(payload))
		return True
	
## DEST
[SlackのWebhook URL取得手順 - Qiita](https://qiita.com/vmmhypervisor/items/18c99624a84df8b31008)