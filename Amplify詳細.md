## Amplify概要
- Amplify CLI
- Amplify Framework
- Amplify Console

## 環境構築
以下をローカル環境にインストール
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
$ which aws  `  
`
/usr/local/bin/aws   
`  
`
$ aws --version
`  
`
aws-cli/2.0.0 Python/3.7.4 Darwin/18.7.0 botocore/2.0.0  
`
#### Amplify CLI
[Amplify CLI をインストールしてユーザーを設定する手順](https://dev.classmethod.jp/articles/aws-cli-install/)

## 構築手順
基本的にリソースの作成〜CI/CDを含めたデプロイ、ホスティングまでここに書いてある方法でやろうと思ってます
- [React + Amplify + AppSync + DynamoDB でサーバレスなWebアプリを作成する公式チュートリアルをやってみた](https://dev.classmethod.jp/articles/react-amplify-appsync-dynamodb-tutorial/)

### 参考記事
- [【爆速】React+Amplify+AppSyncでリアルタイム掲示板アプリを15分で作り上げる　〜これが最高のDeveloper Experienceだ〜](https://qiita.com/G-awa/items/a5b2cc7017b1eceeb002)
- https://aws.amazon.com/jp/getting-started/tutorials/deploy-react-app-cicd-amplify/  
- [
AmplifyでReactアプリのデプロイ、CI/CDをする公式チュートリアルをやってみた](https://dev.classmethod.jp/articles/amplify-react-cicd-tutorial/)