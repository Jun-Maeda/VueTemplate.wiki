# 初期設定

## node.jsインストール
以下のサイトからインストールをする
https://nodejs.org/ja/

[こちら](https://qiita.com/akipon0821/items/eaeffe79221cfcd4d258#:~:text=nvm-windows%20%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%201%20https%3A%2F%2Fgithub.com%2Fcoreybutler%2Fnvm-windows%2Freleases%20%E3%81%8B%E3%82%89%E4%BB%BB%E6%84%8F%E3%81%AE%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%81%AE%20nvm-setup.zip%20%E3%82%92%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89%E3%81%97%E3%81%BE%E3%81%99%E3%80%82%20...,3%20%E3%83%A9%E3%82%A4%E3%82%BB%E3%83%B3%E3%82%B9%E3%81%AB%E5%90%8C%E6%84%8F%E3%81%97%E3%80%81%E6%AC%A1%E3%81%B8%204%20%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E5%85%88%E3%82%92%E6%8C%87%E5%AE%9A%E3%81%97%E3%80%81%E6%AC%A1%E3%81%B8%205%20%E3%82%B7%E3%83%B3%E3%83%9C%E3%83%AA%E3%83%83%E3%82%AF%E3%83%AA%E3%83%B3%E3%82%AF%E3%81%AE%E4%BD%9C%E6%88%90%E5%85%88%E3%82%92%E6%8C%87%E5%AE%9A%E3%81%97%E3%80%81%E6%AC%A1%E3%81%B8%206%20%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%82%92%E5%AE%9F%E8%A1%8C%E3%81%97%E3%80%81%E5%AE%8C%E4%BA%86)からwindowsでのnodeバージョン管理ツールをインストールする
## 確認

```bash:
# 最新版をインストール
nvm install latest
# バージョン指定してインストール
nvm instal 使用するバージョン番号
# インストール済みのバージョン一覧
nvm list
# バージョン切り替え
nvm use バージョン番号
# バージョン確認とアップデート
node -v
npm update
```

## Webpackのインストール

```bash:
$ npm install -g webpack

```

## Vue-cliのインストール

```bash:
npm install -g @vue/cli
# バージョン確認
npm vue —version
```

## プロジェクトの作成と実行
```bash:
npm init vue@latest

# 作成後
cd プロジェクト名
npm install
npm run dev 
```

## 作成後
### IPアドレスでデバッグを公開する

```json:packege.json
{
  "name": "vuetify_sample",
  "version": "0.0.0",
  "private": true,
  "scripts": {
    ↓ここを変更
    "dev": "vite --host --mode development",
    "build": "vite build",
    "preview": "vite preview",
    "lint": "eslint . --ext .vue,.js,.jsx,.cjs,.mjs --fix --ignore-path .gitignore",
    "format": "prettier --write src/"
  },
  "dependencies": {
    "pinia": "^2.1.7",
    "vue": "^3.3.4",
    "vue-router": "^4.2.5"
  },
  "devDependencies": {
    "@rushstack/eslint-patch": "^1.3.3",
    "@vitejs/plugin-vue": "^4.4.0",
    "@vue/eslint-config-prettier": "^8.0.0",
    "eslint": "^8.49.0",
    "eslint-plugin-vue": "^9.17.0",
    "prettier": "^3.0.3",
    "vite": "^4.4.11"
  }
```

## Vuetifyとaxiosの入れ方

### axiosのインストール
``` bash:
npm install --save axios vue-axios
```

### Vuetifyのインストール
```bash:
npm install vuetify
npm install @mdi/font -D
```

### `src/plugins`ディレクトリを追加
```bash:
mkdir src/plugins
```

### `vuetify.js`を作成して内容追加

```js:src/plugins/vuetify.js
import "vuetify/styles";
import { createVuetify } from "vuetify";
import * as components from "vuetify/components";
import * as directives from "vuetify/directives";
import { aliases, mdi } from "vuetify/iconsets/mdi";
import "@mdi/font/css/materialdesignicons.css";

export const vuetify = createVuetify({
  components,
  directives,
  icons: {
    defaultSet: "mdi",
    aliases,
    sets: {
      mdi
    }
  }
});

export default vuetify;
```


### `src/main.js`に設定追加

```js:src/main.js
~
import axios from 'axios'
import VueAxios from 'vue-axios'
import vuetify from '@/plugins/vuetify.js'

~
app.use(VueAxios, axios)
app.use(vuetify)
```