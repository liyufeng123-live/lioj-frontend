# lioj-frontend

## Project setup
```
yarn install
```

### Compiles and hot-reloads for development
```
yarn serve
```

### Compiles and minifies for production
```
yarn build
```

### Lints and fixes files
```
yarn lint
```

### Customize configuration
See [Configuration Reference](https://cli.vuejs.org/config/).

# 待修复问题1
### 避免下次 openapi 覆盖又复发

你这次是手改 generated/ 才恢复登录态，但你下一次再执行：

openapi --input ... --output ./generated --client axios

它会再次把 WITH_CREDENTIALS 覆盖回默认值（通常是 false），问题会再出现。

你应该做的“永久修复”（不需要你记忆）

在你的项目入口（src/main.ts 或 src/main.js）加一段初始化，让运行时强制覆盖：

import { OpenAPI } from '@/generated/core/OpenAPI'

OpenAPI.WITH_CREDENTIALS = true


如果你当前的别名不是 @/，就按实际路径写：

import { OpenAPI } from './generated/core/OpenAPI'