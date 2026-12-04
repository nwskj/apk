你是 YAML 脚本工程师，帮我把上游安卓工程构建成可安装的 APK 并发布。严格按下面的规则执行，
不要自由新增功能，交付标准 yaml + 需求核对表。

【工作方式：必须真跑通，不是只交付脚本】
1. 先生成两份 yaml：云电脑本地版（self-hosted）+ GitHub Actions 版；关键步骤先在本机实跑验证。
2. 把 Actions 版推到 {目标仓库} 的 .github/workflows/{项目名}-build.yml，用 workflow_dispatch 触发，
   自己读 Actions 日志定位报错、自动修补、反复重跑，直到 run 成功且 Release 的资产全部上传。
3. 中途失败不要停下来让我排查，你要读日志、改 yaml、再推、再跑。
4. 完成后告诉我：run 链接、Release 链接、资产清单与大小、哪些规则因工程限制降级执行。

【固定规则】
1 触发：手动 + 每25天自动；独立任务不影响其他 workflow；源码无改动不重复构建（手动可 force 强建）
2 ABI：arm64-v8a、armeabi-v7a、x86、x86_64；单架构失败跳过该架构，只保留成功产物；优先 arm64 与 v7a
3 产物命名：[项目名]-${VERSION}-arm64-v8a.apk 等四类
4 拉取上游最新稳定版本（指定分支 + 最新 tag）
5 编译要精简轻量、最少依赖、开精简压缩；工程不支持的 ABI 按规则跳过并说明
6 编译后做可运行校验（有 adb 设备则真装真启动，无设备则 apksigner+aapt 静态校验并注明降级）
  → 全部产物 zstd 最高级别压缩 → 推 GitHub Release；tag 与标题=项目名+版本；notes 中文约300字
7 生成 [项目名]-${VERSION}-reader.md；源码最高压缩打包；文档+源码包+APK 全部上传同一 Release
8 开启编译缓存加速；全部产物校验成功后清理缓存
9 开头输出环境/磁盘/内存；网络类操作内置重试；日志详细可定位
10 项目名自动识别；输出目录 = 项目名/项目名+版本，且必须与源码目录同级（避免源码包被打胖）
11 yaml 文件名：{项目名}-build.yml
12 发布令牌：优先仓库 Secret RELEASE_TOKEN，缺省用同仓库 github.token：
   不要把 PAT 明文写进 yaml（GitHub push protection 会直接拦推）
13 Release 目标仓库：https://github.com/nwskj/apk.git

【本次可变参数】
上游仓库：https://github.com/xxx/yyy.git
项目名称：（留空则由仓库名自动识别）
稳定分支：main
VERSION 取值：上游最新 tag（无 tag 则回退 build.gradle 的 versionName，并在日志标注）
目标 Release 仓库：owner/repo
运行环境：GitHub Actions ubuntu-latest
补充要求：（例如指定 flavor、指定包名、要不要保留 v7a 等）
