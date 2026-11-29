# 2048 · kaula-game-2048

纯 **Kaula** 编写的终端 TUI 2048，作为 [`kaulac arcade`](https://github.com/kaula-universe/Kaula_language_compiler/blob/master/docs/tools/arcade.md)
游戏包分发：编译超过 10 秒时，可以在等待期间玩一局，编译在后台继续。

```
  2048   score=1024  best=8192   WASD/hjkl  R restart  Q quit
  +------+------+------+------+
  |     .|     2|     .|     4|
  +------+------+------+------+
  |     8|    16|    32|    64|
  +------+------+------+------+
  |   128|   256|   512|  1024|
  +------+------+------+------+
  |     2|     4|     8|    16|
  +------+------+------+------+
```

## 安装

```bash
kaulac arcade install 2048

# 或直接安装本仓库
kaulac pkg add https://github.com/kaula-universe/kaula-game-2048.git --name kaula-game-2048
```

## 游玩

```bash
kaulac --arcade main.kl              # 超过 10s 按 g
kaulac --arcade-game 2048 main.kl    # 到阈值直接开始
kaulac arcade play 2048              # 立即开玩
```

操作：`WASD` / `hjkl` 滑动，`R` 重开，`Q` 退出。合成 2048 后可继续冲更高分。

## 实现（现代 Kaula 语法，v1.1.0）

- `class Game2048` 封装 4×4 定长数组棋盘、分数与渲染；
- `interface Scorer` 统一计分接口；
- `enum Move/Phase` + `match`（class 方法内匹配状态、按键分派）；
- lambda：捕获停止文件路径、生成方块显示文本；
- 字符串方法链：`raw.trim().to_upper()`；
- 棋盘滑动按方向计算索引，存档格式与 v1.0 兼容。

## 存档与统计

- 进度：`~/.kaula/arcade/saves/2048.save`（最高分、当前分、4×4 棋盘，**下次启动自动续玩**）
- 统计：`score` / `best` / `status`
- 编译结束或收到 `KAULA_ARCADE_STOP` 时自动存档退出

## 构建

```bash
kaulac game2048.kl       # 需要 kaulac >= 1.1.0
```

游戏包标识见 `kaula-game.json`（`kind = "kaula-game"`）。许可证：Apache-2.0。
