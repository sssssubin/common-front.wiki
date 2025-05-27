## 1. Personal Access Token 생성
- GitLab에서 Personal Access Token(PAT)을 생성합니다.

---

## 2. 패키지 프로젝트 설정

#### 📦 `package.json` 예시

```json
{
  "name": "@your-group/common-front",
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
    "prepublishOnly": "npm run build",
    "release": "npm version patch && npm publish"
  },
  "publishConfig": {
    "registry": "https://gitlab.com/api/v4/packages/npm/"
  },
  "repository": {
    "type": "git",
    "url": "https://gitlab.com/your-group/common-front.git"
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
@your-group:registry=https://gitlab.com/api/v4/packages/npm/
//gitlab.com/api/v4/packages/npm/:_authToken=glpat-YourPersonalAccessToken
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
import SalesTable from "./components/SalesTable.vue";
import "./components/SalesTable.scss";

export { SalesTable };
```

***

## 3. 패키지 업로드 (Publish)
```bash
npm login --registry=https://gitlab.com/api/v4/packages/npm/
// Username: GitLab 사용자명
// Password: GitLab Personal Access Token (glpat-...)
// Email: GitLab 계정 이메일

npm run release
```

***

## 4. 다른 프로젝트에서 패키지 설치 및 사용
#### 📄 .npmrc 설정 (사용 프로젝트 루트)
```less
@your-group:registry=https://gitlab.com/api/v4/packages/npm/
//gitlab.com/api/v4/packages/npm/:_authToken=glpat-YourPersonalAccessToken

```

***

#### 📦 설치
```bash
npm install @sssssubin/common-front
```
***

#### ✅ 사용 예시
```js
import { SalesTable } from '@sssssubin/common-front';
import '@common-front/style.css';
```

#### ✅ 참고사항
- GitLab의 NPM Registry는 프로젝트 단위 또는 그룹 단위로 설정할 수 있습니다.
- 토큰은 퍼블릭 저장소에서도 필요하며, CI/CD에서는 CI_JOB_TOKEN 사용도 가능합니다.
- @your-group은 실제 GitLab 그룹명이나 사용자명으로 바꿔주세요.
- 패키지명은 반드시 GitLab 그룹/사용자 네임스페이스와 일치해야 합니다.(`package.json` 파일의 "name" 속성에 패키지명을 지정)
