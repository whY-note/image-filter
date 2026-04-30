# Image Filter

PyQt5-based image filtering tool. 根据 `doc/design.md` 的设计实现。

## 环境配置

```bash
pip install -r requirements.txt
```

## How to start?
0. 将要筛选的图片放在`./images/`目录下

1. 激活你的 conda 环境，然后运行程序：

```bash
python main.py
```

2. 在程序中输入 `Task name`（例如 `mug_hanging`），点击 `Load Task`。
3. 左侧会显示图片，右侧会显示 该任务的Requirement、两个进度条和两个按钮（打勾/删除）。
4. 程序会在 `images/<Task name>/progress.json` 中保存进度。
