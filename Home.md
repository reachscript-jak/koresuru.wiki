# コレスル
## プロダクト概要
master環境URL：[https://master.dt678zee5ktsj.amplifyapp.com/](https://master.dt678zee5ktsj.amplifyapp.com/)

### どんなプロダクト？
- 自分の1日のスケジュールを登録すると円グラフを作成してくれてSNSにシェアできる
- 今日は「コレスル！」と宣言することでモチベーションも上がる
- 人が投稿したコレスルを見ることもできる

## 技術スタック
- React
  - [フロントエンド詳細](https://github.com/freelance-jak/koresuru/wiki/%E3%83%95%E3%83%AD%E3%83%B3%E3%83%88%E3%82%A8%E3%83%B3%E3%83%89%E8%A9%B3%E7%B4%B0)
- AWS Amplify
  - [Amplify詳細](https://github.com/freelance-jak/koresuru/wiki/Amplify%E8%A9%B3%E7%B4%B0)

## 開発ルール
### Git関連
- [Git Feature Flow](https://developers.gnavi.co.jp/entry/GitFeatureFlow/koyama)を使用(テスト環境は今はなし)
  - masterからfeatureブランチを切って作業し、プルリクをあげる
- featureブランチ命名規則
  - 基本的に「feature/修正内容概要」の形で
    - ex) feature/create-detail-page
- 作業担当者は自分でプルリクを作成する
  - 特別局所的でない場合Reviewerには基本全員を指定(見れる人がレビュー)
  - Asigneesには自分を指定
- 作業担当者はApprove後、ブランチのマージが可能になるので自分でマージをする

## メモ
### フロントエンド
- [AmplifyでのReactの組み方３パターン](https://bagelee.com/programming/step-by-step-aws-amplify-graphql-api/)
- [Tweet Web Intentを使ったツイートボタンの作り方](https://blog.ikunaga.net/entry/twitter-com-intent-tweet/)
- [GraphQL code-generator](https://github.com/dotansimha/graphql-code-generator)
- [appsyncを使ったServerlessアーキテクチャ](https://d1.awsstatic.com/webinars/jp/pdf/services/appsync_serverless_tsukagoshi.pdf)

### AWS Amplify
- [DynamoDBにテーブルを作成する](https://dev.classmethod.jp/articles/serverless-first-dynamodb/)