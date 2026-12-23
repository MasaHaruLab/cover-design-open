# 封面构图与提示词 · Cover Design

一篇文章先选构图，再写画面。比如做一张夏日书单封面，可以先定人物站哪边、书堆放在哪、标题留多大，再把这些选择交给绘图工具。

主流程在 SKILL.md，列了十种构图和对应模板。基于 [feitangyuan/oh-my-cover-design](https://github.com/feitangyuan/oh-my-cover-design)，这个版本另带小红书脚本。原作与脚本标注 MIT。

**离线试小红书脚本**。下载 main 分支 ZIP 并解压，在含 SKILL.md 的目录运行。需要 Node.js 24、npm 和 Bash。安装依赖需要联网。下面把网络请求换成本机模拟，检查主题进入提示词，以及脚本能否解出返回的数据。

```bash
cd xiaohongshu
npm ci --ignore-scripts --no-audit --no-fund
node --import tsx --input-type=module <<'JS'
import https from 'node:https'
import { syncBuiltinESMExports } from 'node:module'
import { EventEmitter } from 'node:events'
import { strict as assert } from 'node:assert'
https.request = (url, options, done) => {
  const req = new EventEmitter()
  req.write = body => assert.ok(body.includes('夏日书单'))
  req.end = () => {
    const res = new EventEmitter()
    res.statusCode = 200
    done(res)
    const content = '![image](data:image/png;base64,b2s=)'
    res.emit('data', JSON.stringify({choices:[{message:{content}}]}))
    res.emit('end')
  }
  return req
}
syncBuiltinESMExports()
const {generate} = await import('./scripts/handler.ts')
const result = await generate({topic:'夏日书单',apiKey:'offline'})
assert.equal(result.toString(), 'ok')
console.log('OK')
JS
```

末行应是 OK。模拟返回是两个测试字节，不会生成图片。真正的脚本在 `xiaohongshu/scripts/handler.ts`，包里的 npm start 少写了一层 scripts 目录。实际出图需配置 CANGHE_API_KEY，调用外部接口，会发送主题和所用参考素材，可能收费。本例没调用该接口。

## English

Choose a composition and build an image prompt with the ten templates in SKILL.md. This adaptation of feitangyuan/oh-my-cover-design adds a Xiaohongshu script. Download the main branch ZIP and run the block above in the extracted folder with Node.js 24, npm and Bash. Installation requires internet access. The test mocks HTTPS and prints OK after verifying the prompt and decoding two test bytes. It produces no image. The entry point is xiaohongshu/scripts/handler.ts. Live generation requires CANGHE_API_KEY and may send content to a paid service. It was not tested. MIT.
