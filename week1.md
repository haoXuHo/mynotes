# Week1-2 笔记

## 一、李宏毅视频

看了P1-P9，因为之前也系统性的学习过，这次也针对视频简单回顾一下

### 机器学习

就是让机器自己学规律，不用人一条条写规则。

- 传统方式：数据 + 规则 → 答案
- 机器学习：数据 + 答案 → 规律（模型）

三种类型：
- 监督学习：有标签的数据，比如给猫狗图片标好谁是猫谁是狗
- 无监督学习：没标签，让机器自己找规律，比如聚类
- 强化学习：做对了有奖励，像训练狗狗一样

### ChatGPT

主要流程：
1. 先在海量文字上预训练，学会说话的基本能力
2. 用人写的问答对微调一下，让它学会对话格式
3. 训练一个评分模型，判断哪个回答好
4. 用强化学习让它越来越会说人话

---

## 二、Git操作

之前没怎么用过版本控制，所以这次认真学习了一下。

### 最常用的几个命令

```bash
git init                    # 初始化
git add .                   # 加进去
git commit -m "说明"        # 提交
git push origin main        # 推到远程
git pull                    # 拉下来
```
### GitHub 仓库导入 Gitee

1. 登录 Gitee
2. 点击右上角 "+" → "从 GitHub/GitLab 导入仓库"
3. 粘贴 GitHub 仓库 URL
4. 填写仓库名称
5. 点击"导入"

### 同步更新（Gitee ↔ GitHub）

```bash
# 同时添加两个远程仓库
git remote add github https://github.com/用户名/仓库.git
git remote add gitee https://gitee.com/用户名/仓库.git

# 推送到两个平台
git push github main
git push gitee main
```

### SSH 密钥配置

```bash
# 1. 生成 SSH 密钥
ssh-keygen -t ed25519 -C "你的邮箱"

# 2. 查看公钥
cat ~/.ssh/id_ed25519.pub

# 3. 将公钥添加到 Gitee
#    设置 → SSH 公钥 → 粘贴公钥 → 确定

# 4. 测试连接
ssh -T git@gitee.com
```

---
### 实际操作

在github上建了笔记仓库，https://github.com/haoXuHo/mynotes，并用git工具进行版本控制


## 三、机器学习基本原理
之前有学习过

## 四、Linux环境配置以及基本命令
之前有配置过wsl,这次在新设备上重新配置了一次wsl

### WSL2 常用命令

```powershell
# 查看已安装的 WSL 发行版
wsl -l -v

# 启动 WSL
wsl

# 关闭 WSL
wsl --shutdown

# 设置默认发行版
wsl --set-default Ubuntu-22.04

# 导出/导入发行版（迁移用）
wsl --export Ubuntu-22.04 D:\backup\ubuntu.tar
wsl --import Ubuntu-22.04 D:\WSL D:\backup\ubuntu.tar
```

### 初始化 Ubuntu 环境

```bash
# 更新软件包列表
sudo apt update

# 升级已安装的软件包
sudo apt upgrade -y

# 安装常用工具
sudo apt install -y build-essential git curl wget vim python3 python3-pip
```

---

### Linux 文件系统

#### 目录结构

```
/           # 根目录
├── /bin    # 基本命令二进制文件
├── /boot   # 启动文件
├── /dev    # 设备文件
├── /etc    # 系统配置文件
├── /home   # 用户主目录
│   └── /home/username  # 特定用户的主目录
├── /lib    # 共享库文件
├── /mnt    # 挂载点
├── /opt    # 可选应用软件包
├── /proc   # 进程和系统信息
├── /root   # root 用户主目录
├── /tmp    # 临时文件
├── /usr    # 用户程序和数据
│   ├── /usr/bin
│   ├── /usr/lib
│   └── /usr/local
└── /var    # 可变数据（日志、缓存等）
```

#### 路径表示

- **绝对路径**：从根目录 `/` 开始，如 `/home/user/file.txt`
- **相对路径**：从当前目录开始，如 `./file.txt` 或 `../parent/file.txt`
- `.`：当前目录
- `..`：上级目录
- `~`：当前用户的主目录
- `-`：上一次所在的目录

---

### Linux 基本命令

#### 文件与目录操作

```bash
# 列出目录内容
ls                  # 列出当前目录
ls -l               # 详细列表（长格式）
ls -a               # 显示隐藏文件（以 . 开头）
ls -la              # 详细列表 + 隐藏文件
ls -lh              # 人类可读的文件大小
ls -R               # 递归列出子目录

# 切换目录
cd <目录路径>        # 进入指定目录
cd                  # 进入主目录
cd ..               # 回到上级目录
cd -                # 回到上一次的目录

# 查看当前路径
pwd                 # 打印当前工作目录

# 创建目录
mkdir <目录名>       # 创建单个目录
mkdir -p a/b/c      # 递归创建多级目录

# 删除空目录
rmdir <目录名>       # 删除空目录

# 创建文件
touch <文件名>       # 创建空文件，或更新文件时间戳

# 复制文件/目录
cp <源文件> <目标>   # 复制文件
cp -r <源目录> <目标>  # 递归复制目录
cp -i <源> <目标>    # 覆盖前确认

# 移动/重命名文件
mv <源> <目标>       # 移动或重命名
mv -i <源> <目标>    # 覆盖前确认

# 删除文件/目录
rm <文件名>          # 删除文件
rm -r <目录名>       # 递归删除目录
rm -rf <目录名>      # 强制递归删除（危险！谨慎使用）
rm -i <文件名>       # 删除前确认

# 查看文件内容
cat <文件名>         # 显示全部内容
less <文件名>        # 分页查看（q 退出）
head <文件名>        # 显示前 10 行
head -n 20 <文件名>  # 显示前 20 行
tail <文件名>        # 显示最后 10 行
tail -f <文件名>     # 持续显示新增内容（查看日志）
```

#### 文件权限

```bash
# 查看权限
ls -l               # 查看文件权限

# 权限格式：-rwxrwxrwx
# 第1位：文件类型（- 文件，d 目录，l 链接）
# 第2-4位：所有者权限（r读 w写 x执行）
# 第5-7位：所属组权限
# 第8-10位：其他用户权限

# 修改权限
chmod 755 <文件>     # rwxr-xr-x
chmod 644 <文件>     # rw-r--r--
chmod +x <文件>      # 添加执行权限
chmod -w <文件>      # 移除写权限

# 权限数字含义：
# r = 4, w = 2, x = 1
# 755 = rwx(7) + r-x(5) + r-x(5)

# 修改文件所有者
chown <用户> <文件>
chown <用户>:<组> <文件>
```

#### 文本处理

```bash
# 搜索文本
grep "关键词" <文件>        # 在文件中搜索
grep -i "关键词" <文件>     # 忽略大小写
grep -r "关键词" <目录>     # 递归搜索目录
grep -n "关键词" <文件>     # 显示行号
grep -v "关键词" <文件>     # 反选（不包含关键词的行）

# 文本编辑器
nano <文件名>       # 简单文本编辑器
vim <文件名>        # 强大的文本编辑器

# 输出重定向
command > file      # 输出重定向到文件（覆盖）
command >> file     # 输出重定向到文件（追加）
command 2> file     # 错误输出重定向
command &> file     # 所有输出重定向

# 管道
command1 | command2  # 将 command1 输出作为 command2 输入
# 例如：ls -la | grep ".txt"
```

#### 系统信息

```bash
# 系统信息
uname -a            # 系统全部信息
df -h               # 磁盘使用情况
du -sh <目录>       # 目录大小
free -h             # 内存使用情况
uptime              # 系统运行时间

# 网络
ping <地址>         # 测试网络连通性
curl <URL>          # 获取网页内容
wget <URL>          # 下载文件
ifconfig            # 查看网络配置
ip addr             # 查看 IP 地址
```

#### 压缩与解压

```bash
# tar 打包
tar -cvf archive.tar <目录>     # 打包
tar -xvf archive.tar            # 解包
tar -czvf archive.tar.gz <目录>  # 打包并 gzip 压缩
tar -xzvf archive.tar.gz        # 解压 tar.gz

# zip
zip -r archive.zip <目录>       # 压缩为 zip
unzip archive.zip               # 解压 zip

# gzip
gzip <文件>                     # 压缩
gunzip <文件>.gz                # 解压
```


### Vim 基本操作

#### Vim 三种模式

| 模式 | 说明 | 进入方式 |
|------|------|---------|
| 普通模式（Normal） | 浏览、删除、复制等 | 按 `Esc` |
| 插入模式（Insert） | 输入文本 | 按 `i` / `a` / `o` |
| 命令模式（Command） | 保存、退出等 | 按 `:` |

#### 常用操作

```bash
# 基本操作
i        # 进入插入模式（光标前）
a        # 进入插入模式（光标后）
o        # 在下一行进入插入模式
Esc      # 回到普通模式
:w       # 保存
:q       # 退出
:wq      # 保存并退出
:q!      # 强制退出（不保存）

# 移动光标
h/j/k/l  # 左/下/上/右
0        # 行首
$        # 行尾
gg       # 文件开头
G        # 文件末尾
:n       # 跳转到第 n 行

# 编辑操作
dd       # 删除当前行
yy       # 复制当前行
p        # 粘贴
u        # 撤销
Ctrl+r   # 重做
/关键词  # 搜索（n 下一个，N 上一个）
```
---
