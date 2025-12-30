# API 服务：打通任督二脉 (V1.4 新增)

觉得只能在软件里生成太局限？V1.4 版本为您带来了 HTTP API 支持！现在你可以把 CosyVoiceDesktop 的能力接入到各种奇怪的地方了。

## 启动服务

1.  点击主界面的 **"API 服务"** 标签。
2.  点击 **"启动服务"** 按钮。
3.  如果模型没加载，它会自动加载。看着日志里跳动的字符，是不是感觉自己像个黑客？

![](https://raw.githubusercontent.com/Moeary/pic_bed/main/img/202512302250082.png)

💡 提示：启动成功后，你可以点击界面右上角的 ? 按钮查看详细的 API 接口文档（如果你是开发者的话）。

## 玩法一：SillyTavern (酒馆) 对接

赋予你的纸片人老婆/老公灵魂！

1.  打开酒馆，进入 扩展 (Extensions) -> TTS 设置。

2.  在 Provider 下拉菜单中，选择 "CosyVoice (Unofficial)"。

![](https://raw.githubusercontent.com/Moeary/pic_bed/main/img/202512302254047.png)

- 注：演示版本为 `SillyTavern 1.13.5`，如果你找不到这个选项，请尝试更新酒馆或寻找相关插件。

3.  API Url 填入：`http://127.0.0.1:9880` (这是默认地址，除非你改了端口)。
4.  点击 "Connect" 或 "获取角色列表"，你应该能看到你在 CosyVoice Desktop 里配置好的角色们出现在 Voice ID 列表里。

![](https://raw.githubusercontent.com/Moeary/pic_bed/main/img/202512302255107.png)

5.  配置好其他的部分,推荐按照这样设置,确保默认说话人是你选择好的角色

![](https://raw.githubusercontent.com/Moeary/pic_bed/main/img/202512302256639.png)

6.  点击这个小喇叭按钮 即可开始读文字(TTS服务)

![](https://raw.githubusercontent.com/Moeary/pic_bed/main/img/202512302257213.png)

演示的酒馆版本使用的是 SillyTavern 1.13.5 'release' (e9cd32a12) 不确保其他版本一定能够成功

## 玩法二：浏览器小说朗读

看小说眼睛累？让浏览器读给你听。

1.  安装浏览器扩展 **Tampermonkey (油猴)**。
2.  安装第三方脚本：
    *   [Pixiv 小说 TTS 阅读器](https://greasyfork.org/zh-CN/scripts/560779)
    *   [爱丽丝书屋 TTS 阅读器](https://greasyfork.org/zh-CN/scripts/560778)
3.  开始听书：
- 确保 CosyVoice Desktop 的 API 服务 正在运行。
- 打开对应的小说网站，你会发现页面上多了一个朗读悬浮窗。
- 点击播放，享受听书的乐趣吧。

![](https://raw.githubusercontent.com/Moeary/pic_bed/main/img/202512302259957.png)

> **注意**：本地API服务开启时会占用显存(大约4GB的显存占用)和CUDA进行推理计算。如果你同时在玩 3A 大作，你的显卡风扇可能会起飞，甚至导致显存溢出报错。建议专卡专用，或者在打游戏时暂停服务。