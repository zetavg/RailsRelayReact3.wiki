[Exponent](https://getexponent.com/) 是個開發、測試 React Native 專案的好工具，只要你的 React Native 專案沒有使用額外的 native modules，就可以免裝 Xcode、Android Studio 自己編譯發佈 app，只要在手機上裝 Exponent ([iOS](https://itunes.apple.com/tw/app/exponent/id982107779)/[Android](https://play.google.com/store/apps/details?id=host.exp.exponent))，再讓他連線到電腦上跑著的 React Native Packager，馬上就能在手機上試玩剛做好的的東東，甚至還能把寫好的 app 發佈到 Exponent 平台上，一樣不需要上架就能分享給朋友玩。

不過若是要享受 Exponent 帶來的方便，也會隨著有一些附加限制，除了無法使用包含 native 程式碼的 modules 之外，你還需要改用 exponent 自行 patch 過的 react-native 才可以。如果是使用 Exponent 的桌面開發工具：[Exponent XDE](https://docs.getexponent.com/versions/latest/introduction/installation.html) 建立出的新專案，一切都會幫你設定好，但如果要在原有專案使用 Exponent 就必須做一些修改，才可以用 Exponent XDE 開啟專案來測試或發佈。

在這個專案上，可以參考以下步驟，將 React Native App 發佈到 Exponent 平台上，方便 show off：

### 1. 在專案上加裝 `exponent` 並改用 `exponent` 版的 `react-native`

`cd RelayReact`、編輯 `package.json`：

```diff
   },
   "dependencies": {
     "babel-relay-plugin": "^0.9.2",
+    "exponent": "^8.0.6",
     "react": "15.2.1",
-    "react-native": "^0.31.0",
+    "react-native": "github:exponentjs/react-native#sdk-8.0.1",
     "react-relay": "^0.9.2"
   }
 }
```

然後重跑 `npm install`。

### 2. 在 React Native 專案目錄底下加入 Exponent 的專案描述檔：`exp.json`

範例：

```json
{
  "name": "Relay React",
  "slug": "rrf1",
  "sdkVersion": "8.0.0"
}
```

其中 `"slug"` 是公開發佈 project 時會獲得的網址，例如 https://exp.host/@pokaichang72/rrf1 ，`"sdkVersion"` 必須符合上一步在 `package.json` 使用的 exponent module 版本 (次版本號有差異沒關係，例如 `8.0.3` 可以就填入 `8.0.0`)。詳細可以參考[官方文件](https://docs.getexponent.com/versions/latest/guides/configuration.html)。


### 3. 建立 `index.js`

Exponent 不會讀 index.ios.js 或 index.android.js 當進入點，他只吃 `index.js`。(但是在程式碼中使用 `import` 或 `require` 是仍然支援 `.ios.js` 以及 `.android.js` 的，這點完全不需要擔心)

所以我們需要建立它：

```js
import { AppRegistry } from 'react-native';

import App from './app';

AppRegistry.registerComponent('main', () => App);
```

注意在 `AppRegistry.registerComponent` 的第一個參數必須使用 `'main'`，這是 Exponent 規定好的。

### 4. 用 Exponent XDE 開啟修改後的 React Native 專案

這時就可以打開 Exponent XDE，登入後選擇 Project → Open Project，直接把剛剛的 React Native 專案打開。開啟專案後 Exponent XDE 會自己跑起一個 React Packager，然後給你一個專屬網址可以貼到手機上執行。

### 6. 新的 `.gitignore`

```diff
 node_modules/
 npm-debug.log
+.exponent/**/*
```

### 7. 修改 Relay 後端網址

`app/index.js`:

```diff
 Relay.injectNetworkLayer(
-  new DefaultNetworkLayer('http://localhost:3000/graphql')
+  new DefaultNetworkLayer('https://rrr-forum.herokuapp.com/graphql')
 );
```

可以參考 [[如何將 Rails App 部署到 Heroku 上]]。

### 8. 完成

這時就可以按下 Publish 把專案打包發佈到 Exponent 平台上給其他人玩了。
