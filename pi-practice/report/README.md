# 实践课1：Pi Agent 安装与基础使用实验报告

后续报告：[实践课2：组织建仓与源码分析](practice-02/README.md) ｜ [实践课3：Pi Agent 源码安装与编译](practice-03/README.md)

## 基本信息
- GitHub登录名：Juliet977
- 实验报告地址：https://github.com/Juliet977/my-docs1/blob/main/pi-practice/report/README.md

## 任务1 本地安装并启动Pi
操作：Windows PowerShell执行官方Pi安装命令 powershell -c "irm https://pi.dev/install.ps1 | iex"，安装完成后新建 pi‑test 练习文件夹，进入该目录执行 pi 启动客户端。
现象：Pi客户端成功启动，显示版本信息、当前工作目录，提示 No models available，代表客户端安装成功，等待配置模型密钥。
![安装成功图片](images/01.png)

## 任务2 配置模型，完成一次会话
操作：前往DeepSeek API平台创建API‑Key；进入Pi交互终端，输入 /login，选择 Sign in with an API key，填入密钥完成模型登录。输入提示词：你好，完成一次基础对话。
结果：模型认证配置成功，大模型正常返回回答，会话功能可用，未泄露密钥信息。
![会话正常](images/02.png)

## 任务3 切换模型和模型思考级别
操作：
1. 使用命令 /model 打开模型选择器，记录切换前模型名称，选择另外一个可用模型完成切换；发送简短问题验证对话可用。
2. 使用 /thinking 命令切换思考级别，记录切换前后思考等级。

说明：高思考级别适合复杂推理任务，会增加token消耗与等待时间；低思考级别适合简单问答，响应速度更快。
结果：模型切换、思考级别设置均生效，模型可以正常输出回答。
![思考级别为low](images/03low.png)
![思考级别为max](images/03max.png)

## 任务4 使用@引用代码文件 + 粘贴图片测试
### 4.1 @引用代码文件
在pi‑test目录创建test.py，代码：
def add(a, b):
    return a + b

print(add(10, 20))
在pi会话输入@test.py选中目标文件，发送提示：请解释 @test.py 的功能，说明运行后输出什么。只解释，不修改文件。
结果：Pi成功读取引用文件内容，正确解释add函数，给出运行输出结果30。
![测试用例](images/04-1-1.png)
![测试用例续](images/04-1-2.png)

### 4.2 粘贴小图片测试
准备一张测试小图片，复制图片内容到剪贴板，在Pi输入框粘贴图片，发送提示：请描述这张图片。
结果：图片附件加载成功，模型能够识别图片内容并给出对应描述。
![小猫原图](images/04-2-cat.png)
![AI回复](images/04-2-describe.png)

## 任务5 Pi Packages插件安装与试用
- 插件名称：pi-web-access
- 来源：NPM
- 安装命令：pi install npm:pi-web-access -l --approve
- 作用：网页搜索、URL 内容获取、GitHub 仓库克隆、PDF 提取、视频理解等

操作：执行插件安装命令；完全退出pi会话，重新执行pi启动客户端，查看启动输出中[Extensions]确认插件加载成功；
测试指令：请获取 https://example.com 的页面标题，调用插件获取网页内容。
结果：插件加载成功，网页访问功能正常执行，获取到网页标题信息。
![安装成功输出](images/05-1.png)
![重新运行Pi后的加载信息](images/05-2.png)
![调用结果1](images/05-3.png)
![调用结果2](images/05-4.png)

## 任务6 PPT Skill（选做，已完成）
操作：在项目目录启动pi，发送提示词，让AI从 https://github.com/anthropics/skills 下载 skills/pptx 完整目录，安装到当前项目 .pi/skills/pptx，保留SKILL.md、LICENSE.txt、scripts等全部文件。
完全退出会话后重新启动pi，确认Skill被Pi发现加载；执行调用命令 /skill:pptx 请说明这个 Skill 的名称、用途和所在目录，验证skill调用可用。

结果：目录完整生成，包含SKILL.md、LICENSE.txt以及scripts子文件夹；重启Pi后成功发现pptx技能，调用命令正常返回技能信息，并走 /skill:pptx 让 Pi 生成了一个简单两页 PPT
![文件夹截图](images/06-1.png)
![skill的调用回复](images/06-2.png)
![skill生成PPT1](images/06-3.png)
![skill生成PPT2](images/06-4.png)

## 问题与解决
本次实操流程顺利，未出现报错，全部任务按照实践指导要求完成。操作过程中注意保护API密钥，没有将密钥截图或提交到代码仓库。

## 小结
本次实践完成Pi Agent客户端安装、API‑Key模型登录配置、模型切换与思考级别调整、@引用本地代码文件、剪贴板图片输入、Pi‑package插件安装试用、PPT Skill技能部署调用。熟悉Pi Agent命令行交互模式，理解扩展插件与Skill技能的区别与使用方式。
