# 实践项目2：个人实验报告

## 1. 基本信息
- GitHub 登录名：【Juliet977】
- 个人仓库地址：【https://github.com/Juliet977/my-docs1】
- 最终网站地址：【https://juliet977.github.io/my-docs1/】

## 2. 实践过程与关键截图
### 2.1 仓库创建
操作：在GitHub网页端新建公开仓库，勾选添加README，仓库名称为my-docs1。
结果：仓库创建成功，获得仓库地址。
![个人仓库](images/01-repository.png)

### 2.2 项目结构与 MkDocs 配置
操作：本地克隆仓库，新建docs目录，编写mkdocs.yml配置文件，设置网站名称、导航栏。
结果：搭建好MkDocs基础项目结构，配置导航页面。
- docs：存放所有网页对应的 Markdown 源文件，是我们写内容的地方。
- nav：在 mkdocs.yml 里用来配置网站顶部导航栏，定义页面名称和跳转关系。
- site/：mkdocs 构建后自动生成的静态网页文件夹，不要手动修改。
![项目配置](images/02-mkconfig.png)

### 2.3 本地构建或预览
操作：PowerShell中安装mkdocs，执行`mkdocs serve`本地预览。
结果：本地可以正常打开站点，查看页面效果。
检查内容：确认服务正常启动、本地访问链接可以打开；核对导航菜单、页面文字、排版样式是否和预期一致，检查md文档有没有语法报错。
![本地预览](images/03-local-serve.png)

### 2.4 Pages 设置
操作：进入仓库Settings→Pages，配置GitHub Pages部署来源。
结果：开启Pages服务，准备自动部署。
![Pages设置](images/04-pages-setting.png)

### 2.5 Actions 首次构建和部署
操作：添加.github/workflows工作流文件，推送代码触发Actions。
结果：Actions自动执行build、deploy，首次部署成功。
![首次部署](images/05-actions-first.png)

### 2.6 网站访问与四页导航检查
操作：打开部署好的网页，依次点击导航菜单四个页面。
结果：页面跳转正常，导航可用。
![导航页面1](images/06-nav-check1.png)
![导航页面2](images/06-nav-check2.png)
![导航页面3](images/06-nav-check3.png)
![导航页面4](images/06-nav-check4.png)

### 2.7 第二次推送与自动更新验证
操作：修改docs/index.md，增加一行测试文字，提交推送。
结果：推送后自动触发部署，网站内容更新。
- 对应提交链接：https://github.com/Juliet977/my-docs1/commit/95f9f9277b65c45c6de7f6628b2ed13faaefb9d6
- 对应 Actions 运行链接：https://github.com/Juliet977/my-docs1/actions/runs/45002330777
![第二次部署运行记录](images/07-second-deploy-actions.png)
![修改后的网页](images/07-second-deploy-page.png)

## 3. 问题与解决
本次实践操作过程中没有遇到报错。
我依次核对了mkdocs配置文件、Actions工作流日志、GitHub Pages权限设置，确认各项配置都正常，推送代码后自动部署流程顺利执行。


## 4. 原理理解
1. docs/存放我们编写的Markdown源文档；site/是mkdocs build自动生成的静态网页文件。不能手动修改site/，因为每次构建都会覆盖重写这个目录里的内容，手动改动会丢失。
2. 工作流在代码push到main分支的时候自动运行。
3. build任务：把md源码编译成静态网页；deploy任务：把编译好的网页发布到GitHub Pages，对外提供访问。
4. 只修改report/README.md不会触发部署。因为工作流监听的是站点源码改动，report是实验报告目录，不属于mkdocs站点内容。
5. 这个方案使用GitHub Actions直接发布到github-pages环境，不需要单独维护gh-pages分支，由action自动处理发布产物。
