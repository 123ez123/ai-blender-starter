# 零基础学 Blender · 分集练习包

点下表的文件名下载，先完整解压，再看文件夹里的「先看这里」或「先读我」。想先看效果，可以直接打开图片或视频。第 09、10 集共用一份，下载一次就够了。

| 集数 | 下载 | 第一次打开看哪里 |
| --- | --- | --- |
| 01 小狗晚半秒起跑 | [01.zip](https://github.com/123ez123/ai-blender-starter/releases/download/v1.0.0/01.zip) | 打开「晚半秒.blend」，按空格播放。按说明把延迟从 12 帧改成 0 帧，再看第 31 帧小狗跑到了哪儿。 |
| 05 猫爪金币 | [05.zip](https://github.com/123ez123/ai-blender-starter/releases/download/v1.0.0/05.zip) | 先看三张以 `05_view_` 开头的图。第 72 帧从侧面看，哪枚金币上的猫爪凸起来了？ |
| 06 挡光板 | [06.zip](https://github.com/123ez123/ai-blender-starter/releases/download/v1.0.0/06.zip) | 对比三张以 `06_view_` 开头的图。鸡蛋没动，哪颗最亮？ |
| 08 积木碰撞 | [08.zip](https://github.com/123ez123/ai-blender-starter/releases/download/v1.0.0/08.zip) | 分别打开 `4.3cm.blend` 和 `15cm.blend`，拖到第 120、160、481 帧，看金色积木倒没倒。 |
| 09 滚球 · 10 翻牌 | [09-10.zip](https://github.com/123ez123/ai-blender-starter/releases/download/v1.0.0/09-10.zip) | 先看 `A.mp4`、`B.mp4`，再看 `early.mp4`、`late.mp4`。听到鼓声时，球和牌子分别在做什么？ |

第 02 集的公园在视频简介里可以在线体验。第 03、04、07 集跟着视频做小实验，没有单独的工程包。

## 打开工程

- 用 Blender 打开解压后的 `.blend` 文件。这里用 Blender 5.2.2 LTS 测试，查看现成工程不需要 AI 账号或插件。
- 第 05、06 集想自己出图，打开工程后选第 1、36 或 72 帧，点「渲染 → 渲染图像」。第 09、10 集请让 `hit.wav` 和工程留在同一文件夹里，避免听不到鼓声。
- 修改前先另存副本。只看现成结果不用运行 `.py` 脚本。要用脚本重建场景，请按包内说明把所需文件复制到新的空文件夹，用 Blender 后台运行，避免覆盖同名文件。尤其别把「积木.py」粘进正在编辑的工程。

## 09　用中文让 Codex 做滚球动画

从头练习时，先让 Codex 新建脚本，再执行。想直接改包里的文件，可以跳到本节末尾。

**想自己做一遍**，新建空文件夹「滚球」，用 Codex 打开，按顺序发下面三段话。

> ① 请检查能否在后台启动本机 Blender，告诉我版本号。练习文件只写入当前空文件夹。遇到同名文件先停下，不覆盖。

> ② 请先在空文件夹中新建 Python 脚本 roll.py，写好后再用本机 Blender 后台执行。固定侧面机位，拍全积木搭的直斜坡和一颗斜条纹球。每秒 24 帧，第 1 到 192 帧。在脚本开头分两行写 `start_frame = 24  # 出发帧` 和 `fps = 24  # 每秒帧数`，第三行写 `stop_frame = 168  # 停球帧`。用关键帧让球从出发帧起沿坡匀速滚动，第 168 帧到坡底停住。移动和旋转共用出发帧，转角按走过的距离除以球的半径计算。出发前和停球后，球和条纹都别动。在本机合成一声短鼓，存为 hit.wav，把声音开头对准第 168 帧画面起点，保留在工程音轨里。运行时能指定新文件名。请保存 A.blend 和带声音的 8 秒预览 A.mp4。

用纯文本打开 `roll.py`，找到有“出发帧”注释的那行。要是脚本没有注释，直接搜索 `start_frame`。只把 `start_frame = 24` 改成 `start_frame = 36`，保存。`fps = 24` 和 `stop_frame = 168` 都别动。再发最后一段。

> ③ 我已把出发帧改为 36。请重跑 roll.py，沿用 hit.wav 和第 168 帧的鼓点，其他设置不变。另存 B.blend 和带声音的 8 秒预览 B.mp4，保留 A 版。请重新打开两版，检查第 30 帧谁先动，第 168 帧是否同时停球、响鼓，之后条纹有没有偷偷转。

**只想试着改数字**，把包里的 `roll.py` 和 `preview.py` 单独复制到另一个空文件夹。出发帧可填 1 到 167 的整数。改好后给 Codex 这句话就行。

> 请在本机 Blender 后台运行 roll.py，脚本名后加上 -- 试跑，生成试跑.blend。再用 Blender 后台打开试跑.blend，执行 preview.py，生成带声音的试跑_预览.mp4。若文件已存在就停下。

片中展示自制工程回放，操作界面为示意。快速预览用工作台渲染，光影和片中不同。

## 10　安装动画技能和制作两个结尾

先解压本页最上方的 09-10.zip。用到的是 B.blend 和 hit.wav。

这集用 [EL4CTEO 的 blender-skills](https://github.com/EL4CTEO/blender-skills) 里的 [blender-animation](https://github.com/EL4CTEO/blender-skills/blob/71f20f214239fa50b39b5a5fce7bc374899c9848/skills/blender-animation/SKILL.md)。先摆关键姿势，补中间动作，再回放。翻牌的时间是我自己挑的。

下面按 [本集版本的安装说明](https://github.com/EL4CTEO/blender-skills/blob/71f20f214239fa50b39b5a5fce7bc374899c9848/README.md#install) 做项目内安装。需要 Blender 5.2 LTS 或更新版、Git 和 Codex。如果 Codex 已能读取 blender-core 和 blender-animation，就跳过安装，另建一个空的 `lesson` 文件夹做练习。

在 Mac 上新建一个空文件夹，用 Codex 打开。以下命令会下载这版技能，只在新文件夹里安装。把这段话和命令一起交给 Codex。

> 请先检查 Git、Blender 版本和当前目录。目录里有文件就停下。确认版本后，先下载并核对这个提交的安装脚本。只给新建的 lesson 项目装 blender-core 和 blender-animation。按连接符依次执行，任何一步失败就停止。不要改全局设置，也不要删除、覆盖已有目录。

```bash
git clone --no-checkout https://github.com/EL4CTEO/blender-skills.git helper &&
git -C helper checkout --detach 71f20f214239fa50b39b5a5fce7bc374899c9848 &&
mkdir lesson &&
bash helper/install/install.sh --agent codex --project lesson --skills blender-core,blender-animation --copy
```

[安装脚本](https://github.com/EL4CTEO/blender-skills/blob/71f20f214239fa50b39b5a5fce7bc374899c9848/install/install.sh) 会先移除目标下的同名技能。保留 `mkdir lesson &&`，旧目录已经存在时就停下。只复制练习包里的 `B.blend` 和 `hit.wav` 到新项目，重新用 Codex 打开 `lesson`，再发下面这段。

> 请确认能读到 blender-core 和 blender-animation，先读动画手册。用本机 Blender 和 Python 只改 B.blend 的副本。每秒 24 帧，把播放范围延长到第 240 帧。保留球的动作、条纹、坡道、机位和第 168 帧的鼓声。先确认能显示中文“慢”。在坡底加块不挡球的慢字牌，绕底部固定合页从平躺弹起，6 帧立起，略微过头，晃两下停稳。早版从第 156 帧起牌，晚版从第 180 帧起牌。只把翻牌动作整体推迟 24 帧。分别保存两份工程和带声的十秒 MP4，保留原文件。请复开核对时长、鼓声和合页，确认停球后条纹也不再转。

示例工程里的“慢”字已做成立体模型。片中展示工程回放，操作步骤用二维动画说明。

[Blender 下载](https://download.blender.org/release/Blender5.2/) · [Codex 入口](https://openai.com/codex/) · [Git 下载](https://git-scm.com/install/)

在线服务需登录，用量和费用以账户显示为准。
