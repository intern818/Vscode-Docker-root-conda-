# <font face = "Times New Roman" font color = "red"> VS Code +Docker </font> <font face = "楷体" font color = "purple"> 正确使用 </font>
## <center><font face ="Yu Gothic" font color = "green" size =5> Intern-8 </font> </center>

- [ VS Code +Docker   正确使用 ](#-vs-code-docker---正确使用-)
  - [ Intern-8  ](#-intern-8--)
  - [一. 准备工作](#一-准备工作)
  - [二. linux服务器上使用docker搭建conda环境](#二-linux服务器上使用docker搭建conda环境)

## 一. 准备工作

1. **安装 VS Code**  

   [vscode 官网下载地址](https://code.visualstudio.com/)

2. **下载必要的插件**
- **Code Runner**
- **Python Debugger**
- **python**
- **python Environments**
- **Dev Containers**
注意：Dev Containers是用于连接Docker里面的组件，每个组件中一定要显示**Microsoft**才算正确安装。

<img src="./pic/Microsoft.png" alt="lion" style="display: block; margin: 0 auto; width: 200px;"/>

- 打开**terminal**，使用命令`doker ps`查看目标容器是否在运行，如果没有运行，使用命令`docker start 容器名`启动容器。
- 在Vscode中点击左下角两相对三角图标，选择`Add to Runnning Container`进入已经部署好环境的容器。
<img src="./pic/2.png" alt="lion" style="display: block; margin: 0 auto; width: 300px;"/>
按下`Ctrl+Shift+P`在容器中选择`python`环境。就可以正确代码运行。


## 二. linux服务器上使用docker搭建conda环境
- 使用`curl -fsSL https://get.docker.com | sh`命令安装docker
- 使用`docker --version`查看是否正确安装。
- 使用命令`docker pull continuumio/miniconda3`拉取一个conda镜像
- 使用命令`docker run -it --name (conda环境名称) continuumio/miniconda3 /bin/bash`启动容器
- 使用命令`conda creat -n (conda环境名称) .....`在docker里创建conda环境。
- `docker exec -it 容器名称 bash`是进入容器的命令，`exit`是退出命令

