## Anaconda中创建统一的基础环境
> [!NOTE]
>
> + 此环境**不安装**`ultralytics`，仅保留基础依赖。
> + 依赖版本需**兼容所有 Ultralytics 版本**（建议选择较新的稳定版，如 PyTorch 2.0+）。

```shell
# 创建基础环境（以 Python 3.11 为例）
conda create -n yolo-base python=3.11
conda activate yolo-base

# 使用UV管理器一键自动安装pytorch
pip install uv

# 安装Pytorch
# 选择CU126（指定版本）
uv pip install torch torchvision --index-url https://download.pytorch.org/whl/cu126

# 安装Pytorch
# （自动识别版本）
uv pip install torch torchvision torchaudio --torch-backend=auto

# 安装其他依赖库
uv pip install onnx onnxruntime opencv-python-headless numpy matplotlib
```



## 用Git管理Ultralytics源码版本

#### 1.Git bash中克隆官方仓库并关联多个版本
```shell
git clone https://github.com/ultralytics/ultralytics.git
cd ultralytics

# 拉取所有远程标签（含历史版本）
git fetch --tags
```

#### 2.为需要的版本创建本地分支

```shell
# 例如：创建 v8.4.78 版本分支
git checkout -b v8.4.78 tags/v8.4.78

# 创建最新主分支
git checkout -b main origin/main
```

> [!TIP]
>
> + 使用 `git tag` 查看所有可用版本（如 `v8.0.0`, `v8.2.0`），**避免手动修改源码**。
> + 每个版本对应独立分支，切换分支即切换代码。

#### 3.克隆基础环境
##### （1）克隆基础环境到新版本环境
```shell
conda create --clone yolo-base -n yolo-v8.4.78
```

##### （2）在新版本环境下安装Ultralytics源码
```shell
conda activate yolo-v8.4.78

# Path为Git上克隆下来的本地仓库位置
uv pip install -e Path\ultralytics
```

> [!TIP]
>
> 💡 **关于磁盘空间**：conda 克隆使用**硬链接（hard link）**，相同文件在磁盘上只存一份。即使你克隆 10 个环境，PyTorch 也只占一份磁盘空间。

完成后可进入python命令模式验证

```shell
python

print(ultralytics.__version__)  # 应输出 对应git checkout 的版本

ultralytics.checks() # 应输出各资源版本
```



## 日常切换版本的流程

### 1. 激活对应环境
```plain
conda activate yolo-v8.4.78  
```

### 2. Git下切换 Ultralytics 源码版本（无需重装环境）
```plain
cd /path/to/ultralytics

#同步远程所有新标签/分支
git fetch --tags

git checkout -b v8.4.63 tags/v8.4.63  # 切换到目标版本并创建本地分支
```

> [!NOTE]
>
> + 由于使用 `-e`可编辑安装**，环境会**自动加载当前分支的源码**，**无需每次重新安装Ultralytics包。
> + 所有环境共享同一份源码仓库，仅通过 Git 分支区分版本。
