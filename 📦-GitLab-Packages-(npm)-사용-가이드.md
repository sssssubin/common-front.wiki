## 1. Personal Access Token 생성
- GitLab에서 Personal Access Token(PAT)을 생성합니다.

---

## 2. 패키지 프로젝트 설정

#### 📦 `package.json` 예시

```json
{
  "name": "@educo/common_front",
  "version": "1.0.0",
  "main": "dist/index.cjs.js",
  "module": "dist/index.es.js",
  "style": "dist/style.css",
  "exports": {
    ".": {
      "import": "./dist/index.es.js",
      "require": "./dist/index.cjs.js",
      "style": "./dist/style.css"
    }
  },
  "type": "module",
  "files": ["dist"],
  "scripts": {
    "build": "vite build",
    "release": "npm run build && npm version patch && npm publish && git push && git push --tags"
  },
  "publishConfig": {
    "registry": "https://devgit.educo.co.kr/api/v4/projects/<프로젝트ID>/packages/npm/" 
  },
  "repository": {
    "type": "git",
    "url": "https://devgit.educo.co.kr/educo/common_front.git"
  },
  "peerDependencies": {
    "vue": "^3.0.0"
  },
  "devDependencies": {
    "@vitejs/plugin-vue": "^5.0.0",
    "sass-embedded": "^1.89.0",
    "vite": "^5.0.0",
    "vue": "^3.5.15"
  }
}
```

***

#### 🔧 .npmrc 설정 (패키지 루트)
```less
@educo:registry=https://devgit.educo.co.kr/api/v4/projects/<프로젝트ID>/packages/npm/
//devgit.educo.co.kr/api/v4/projects/<프로젝트ID>/packages/npm/:_authToken=glpat-YourPersonalAccessToken
```
⚠️ ghp_YourPersonalAccessToken 부분은 실제 토큰으로 대체하세요.

***

#### ⚙️ vite.config.js 예시
```js
import { fileURLToPath } from "node:url";
import { dirname, resolve } from "path";
import { defineConfig } from "vite";
import vue from "@vitejs/plugin-vue";

const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);

export default defineConfig({
  plugins: [vue()],
  build: {
    target: "node18",
    lib: {
      entry: resolve(__dirname, "src/index.js"),
      name: "CommonFront",
      formats: ["es", "cjs"],
      fileName: (format) => `index.${format}.js`,
    },
    rollupOptions: {
      external: ["vue"],
      output: {
        globals: {
          vue: "Vue"
        }
      }
    }
  }
});
```
***

#### 📁 index.js 예시
```js
import BaseComponent from "./components/BaseComponent.vue";
import "./components/BaseComponent.scss";

export { BaseComponent };
```

***

## 3. 다른 프로젝트에서 패키지 설치 및 사용
#### 📄 .npmrc 설정 (사용 프로젝트 루트)
```less
@educo:registry=https://devgit.educo.co.kr/api/v4/projects/<프로젝트ID>/packages/npm/
//devgit.educo.co.kr/api/v4/projects/<프로젝트ID>/packages/npm/:_authToken=glpat-YourPersonalAccessToken

```

***

#### 📦 설치
```bash
npm install @educo/common_front
```
***

#### ⚙️ vite.config.js 예시
```js
import { fileURLToPath } from 'node:url'
import { dirname, resolve } from 'node:path'
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

const __filename = fileURLToPath(import.meta.url)
const __dirname = dirname(__filename)

export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: {
      '@common_front': resolve(__dirname, 'node_modules/@educo/common_front/dist'),
    },
  },
  optimizeDeps: {
    include: ['@educo/common_front'],
  },
  server: {
    port: 3000,
  },
})
```

#### ✅ 사용 예시
```js
import { BaseComponent } from '@educo/common_front';
import '@common_front/style.css';
```
