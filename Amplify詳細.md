## Amplify概要
- Amplify CLI
- Amplify Framework
- Amplify Console

## 環境構築
下記をローカル環境にインストール
- AWS CLI
- Amplify CLI

### インストール方法
#### AWS CLI
`
curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"  
sudo installer -pkg ./AWSCLIV2.pkg -target /  
`
インストール確認
`
$ which aws  
/usr/local/bin/aws   
$ aws --version  
aws-cli/2.0.0 Python/3.7.4 Darwin/18.7.0 botocore/2.0.0  
`
#### Amplify CLI
https://aws-amplify.github.io/docs/

## 参考記事
React + AppSync + DynamoDB  
この記事に書いてある内容でだいたいいけます  
[【爆速】React+Amplify+AppSyncでリアルタイム掲示板アプリを15分で作り上げる　〜これが最高のDeveloper Experienceだ〜](https://qiita.com/G-awa/items/a5b2cc7017b1eceeb002)

フロントのデプロイ  
https://aws.amazon.com/jp/getting-started/tutorials/deploy-react-app-cicd-amplify/  
https://dev.classmethod.jp/articles/amplify-react-cicd-tutorial/