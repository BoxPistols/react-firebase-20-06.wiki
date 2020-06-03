# React Firebase 20-06

- WorkPath
  - Windows:
- E:\Develop\React
- /e/Develop/React/react-2020-06 

```git
git remote add origin https://github.com/BoxPistols/react-2020-06.git
git push -u origin master
```

## Create

FireBase
https://console.firebase.google.com/?hl=ja

### Firebse

- 初期設定
  - コンソール サービス作成
  - Webアプリ作成
  - アジア圏 north1 選択
- データベースの作成

- 本番環境

- Trminal on work path
  -  `yarn add firebase-tools`
  -  firebase login --interactive

     -  参考 https://qiita.com/musatarosu/items/27eecf963ced917dc74f
  -  firebase init
     -  (  ) Database: Deploy Firebase Realtime Database Rules

     -  ( * ) Firestore: Deploy rules and create indexes for Firestore

     -  ( * ) Functions: Configure and deploy Cloud Functions

     -  ( * ) Hosting: Configure and deploy Firebase Hosting sites

     -  ( * ) Storage: Deploy Cloud Storage security rules

     -  (  ) Emulators: Set up local emulators for Firebase features

     -  ![](https://i.gyazo.com/9d779a3d913ff78587801a9f460387d7.png)

     -  Use ex (既存のプロジェクト)

     -  セキュリティ -> デフォルト

     -  json -> enter

     -  JavaScript

     -  eslint -> No

     -  色々インストール OK

     -  public -> build

     -  SPA -> Yes

     -  ※デフォルトバケットを作成しておく

npm install --save @material-ui/core @material-ui/icons @material-ui/styles connected-react-router firebase history react-redux react-router redux redux-actions redux-logger redux-thunk reselect