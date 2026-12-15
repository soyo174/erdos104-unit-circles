# 1.0 版的核对范围

## 读者可复查的项目

在本目录执行 `sha256sum -c SHA256SUMS`，校验本次分发的 5 份文件。对照原始形式化工程时，将 README 所指的原版 Erdos104-Lake.zip 置于本目录；以下命令核对存档和索引，不启动 Lean。

```sh
python3 - <<'PY'
from pathlib import Path
from zipfile import ZipFile
from hashlib import sha256
import csv
z = Path("Erdos104-Lake.zip")
assert sha256(z.read_bytes()).hexdigest() == "26b4b444a9d756d337c5263dd77e0db7179dc2623e2bfcb317b367c794ddf2c5"
with ZipFile(z) as a:
    assert a.testzip() is None
    lean = {Path(n).name:a.read(n) for n in a.namelist() if n.endswith(".lean")}
assert len(lean) == 555
with open("CROSSWALK.tsv", encoding="utf-8") as f:
    rows = list(csv.reader(f, delimiter="\t"))[1:]
for sec, fn, line, kind, name, digest in rows:
    b = lean[fn]
    assert sha256(b).hexdigest() == digest
    if kind != "module":
        assert name in b.decode().splitlines()[int(line)-1]
print(len(rows), len({row[1] for row in rows}), len({row[0] for row in rows}))
PY
```

输出为 `393 151 26`。索引含 99 项整文件入口，以及 294 项带行号的名字或命名空间。同一声明可以为多节所用。这项检查只核对定位与字节，不断言正文与 Lean 逐句同构。

## 已执行的检查

- 原工程 ZIP 摘要、CRC、555 个 Lean 源文件解压前后逐字节比对；全部索引项按上述办法核对。
- XeLaTeX 排版并复跑目录。49 页 A4，26 条章节书签，46 个显式公式编号无重号。末轮日志未见缺字、溢框或错误。用 Poppler 渲染全书，浏览拼页和关键页；抽取文字未出现 Unicode 替换字符。
- 原始 Lean 工程核验来自 README 所列公开回执。准备 1.0 说明稿时未再完整构建该工程。上列命令不能代替 Lean 构建，也不能检测数学转述错误。
