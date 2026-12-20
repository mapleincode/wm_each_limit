# EachLimit
like async.eachLimit.for async/await or promise.

并发受限的异步遍历工具（npm 包名：`wm-each-limit`），零依赖，另附串行 `each`、并行 `all`、失败重试 `retry`。

## Install

```bash
npm install wm-each-limit --save
```

私有源安装：

```bash
npm install git+ssh://git@git.vvcat.cn:private-module/wm_each_limit.git --save
# 或
npm install git+ssh://git@github.com:mapleincode/wm_each_limit.git --save
```

## Usage

### 1. eachLimit

```javascript
const { eachLimit } = require('wm-each-limit');
// 默认导出即 eachLimit，也可：const eachLimit = require('wm-each-limit');

function sleep(time) {
    return new Promise(function(resolve) {
        setTimeout(() => {
            resolve();
        }, time);
    });
}

const done = async function(item) {
  await sleep(3000);
  return item * 2;
}

async function main() {
    const items = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

    const results = await eachLimit(items, 2, done, {
      noerror: true,                    // 单项失败不中断，结果记为 { err }
      out: item => console.log(item.msg) // 进度回调
    });

    console.log(results);
    // should get [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]
}

main()
    .catch(err => console.log(err))
```

#### eachLimit(items, limit, func[, options])

- `items`：待处理数组。
- `limit`：最大并发数。
- `func`：`async (item) => result`，必须返回 Promise（或返回一个可调用得到 Promise 的函数）。
- `options.noerror`：默认 `false`，任一任务失败立即 reject；为 `true` 时失败项在结果数组中记为 `{ err }`，其余继续执行。
- `options.out`：进度回调，收到 `{ msg, doingIndexList, index? }`，`msg` 形如 `pending: 8, doing: 0,1`、`0 has done.`、`1 has error.`。
- 返回值：`Promise<result[]>`，结果按原始索引顺序排列。

### 2. each & all & retry

```javascript
const { each, all, retry } = require('wm-each-limit');
const done = async function(item = 1) {
  await sleep(3000);
  return item * 2;
}

async function eachFunc() {
  const items = [1, 2, 3, 4];
  await each(items, done);          // 串行逐个 await，返回结果数组
}

async function allFunc() {
  await all([done, done, done]);    // 等价 Promise.all，元素为无参函数
}

async function retryFunc() {
  await retry(done, 3);             // 最多执行 3 次，成功即返回
}
```

- `each(items, func[, options])`：串行执行；`options.noerror` 为 `true` 时跳过失败项继续（失败项不计入结果数组），默认失败即抛出。
- `all(funcs)`：对函数数组逐个调用并 `Promise.all`，任一失败即 reject。
- `retry(func[, retryTimes=1])`：失败自动重试，`retryTimes` 为总尝试次数（负数按 1 处理）；全部失败时抛出最后一次错误，且 `err.errs` 附带历次错误数组。

以上方法同时挂在默认导出上：`eachLimit.each` / `eachLimit.all` / `eachLimit.retry` / `eachLimit.eachLimit`。

## 示例脚本

仓库内 `test.js` 为 100 项、并发 10 的完整示例：

```bash
node test.js
```