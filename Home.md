# コレスル

## プロダクト概要
master環境URL：[https://master.dt678zee5ktsj.amplifyapp.com/](https://master.dt678zee5ktsj.amplifyapp.com/)

### どんなプロダクト？
- 自分の1日のスケジュールを登録すると円グラフを作成してくれてSNSにシェアできる
- 今日は「コレスル！」と宣言することでモチベーションも上がる
- 人が投稿したコレスルを見ることもできる

## 技術スタック
- React
- AWS Amplify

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
