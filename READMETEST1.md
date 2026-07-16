<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/50967139/1767602109046-72db3789-9f71-434d-af1f-9129481b9049.png)

## YOLO源代码准备
**1.下载****<font style="background-color:#BA9BF2;">Ultralytics</font>****源代码**

仓库地址：

[**https://github.com/ultralytics/ultralytics**](https://github.com/ultralytics/ultralytics)



统一版本：<font style="background-color:#FBDE28;">8.3.163</font>

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/50967139/1767603775428-70e35512-900e-4605-a7a3-8ec68bc4a9b7.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/50967139/1767603790576-71acde02-ec5b-49cf-b9f7-6814efbd6deb.png)

下载后解压缩源码

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/50967139/1767604041094-d87b3cb0-63b7-406d-9bdf-bd10b0e7cb78.png)



**2.下载需要的预训练模型**

仓库assets地址：

[**https://github.com/ultralytics/assets/releases**](https://github.com/ultralytics/assets/releases)

注意和源码版本对应，选择<font style="background-color:#FBDE28;">v8.3.0</font>

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/50967139/1767604230569-707b074b-3663-4580-8884-79ca2c8a6dad.png)

[**https://github.com/ultralytics/assets/releases/tag/v8.3.0**](https://github.com/ultralytics/assets/releases/tag/v8.3.0)

根据任务分类选择自己想要的YOLO预训练模型

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/50967139/1767604181000-ccb2f41e-5895-4be4-964d-790c0b48605c.png)

下载完成后放到源代码根目录

## 安装Anaconda
**1.下载安装Annaconda**

清华源Anaconda下载地址：

[**https://mirrors.tuna.tsinghua.edu.cn/anaconda/archive/**](https://mirrors.tuna.tsinghua.edu.cn/anaconda/archive/)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/50967139/1767604815267-199ee517-e5b0-4375-987c-820df603cd03.png)

使用**<font style="background-color:#FBDE28;">2024.06-1</font>**版本，统一尽量避免问题



安装时建议选择<font style="background-color:#FBDE28;">Just me（只为自己安装）</font>选项，安装路径选非C盘，其余选项默认

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/50967139/1767605060130-50779c86-fdc0-4825-97c3-49ca661148a4.png)



**2.设置conda和pip镜像**

设置conda镜像

打开Anaconda Prompt，输入以下指令

```shell
notepad .condarc
```



[**https://mirrors.tuna.tsinghua.edu.cn/help/anaconda/**](https://mirrors.tuna.tsinghua.edu.cn/help/anaconda/)

在弹出的文本编辑器中输入以下清华镜像第三方源

```shell
channels:
  - defaults
show_channel_urls: true
default_channels:
  - https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/main
  - https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/r
  - https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/msys2
custom_channels:
  conda-forge: https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud
  pytorch: https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud
```

保存后关闭

测试，在Anaconda Prompt中输入以下指令

```shell
type .condarc
```

看是否输出刚才保存的第三方源链接内容，输出成功则下一步

若输出

```shell
系统找不到指定文件。
```

则输入

```shell
type .condarc.txt
```

能打印出来说明是文件后缀保存问题，则输入以下指令重新命名文件

```shell
ren .condarc.txt .condarc
```

设置pip镜像

[**https://mirrors.tuna.tsinghua.edu.cn/help/pypi/**](https://mirrors.tuna.tsinghua.edu.cn/help/pypi/)

输入以下指令，更改默认的清华源

```shell
pip config set global.index-url https://mirrors.tuna.tsinghua.edu.cn/pypi/web/simple
```

## 安装YOLO环境
所有的Python项目，都是**<font style="background-color:#FBDE28;">源码</font>**和**<font style="background-color:#FBDE28;">Pyhon+一堆包</font>**

不同项目版本的python和包的版本不一样，所以需要再Anaconda下创建管理不同环境

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/50967139/1767678889535-6bdc9e17-615c-41a0-9c4d-160400bbd5fc.png)

Anaconda Prompt中常用的命令及作用

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/50967139/1767679177594-b2cb3a75-16e4-4635-bbf4-6b5b26ac61f0.png)



<details class="lake-collapse"><summary id="u1cc7e661"><strong><span class="ne-text">1.创建YOLO虚拟环境</span></strong></summary><p id="ua4dd0f66" class="ne-p"><span class="ne-text">在</span><span class="ne-text" style="background-color: #D8DAD9">Anaconda Prompt</span><span class="ne-text">中开始，输入</span></p><p id="u02e849f4" class="ne-p"><span class="ne-text">conda env list</span></p><p id="uabd9c668" class="ne-p"><span class="ne-text">会返回当前所有环境列表</span></p><p id="ub8f3c9ff" class="ne-p"><span class="ne-text">开始创建新环境，命名为</span><span class="ne-text" style="background-color: #FBDE28">yolo</span><span class="ne-text">，环境python版本为</span><span class="ne-text" style="background-color: #FBDE28">3.11</span></p><p id="u5b5ef918" class="ne-p"><span class="ne-text">conda create -n yolo python=3.11</span></p><p id="u3412f712" class="ne-p"><span class="ne-text">返回确认安装内容：</span></p><p id="u60790d21" class="ne-p"><img src="https://cdn.nlark.com/yuque/0/2026/png/50967139/1767679870296-f5266c20-1920-497e-a342-3c4fe240ff9b.png" width="1073" title="" crop="0,0,1,1" id="ued13de6f" class="ne-image"></p><p id="u7fbb3f85" class="ne-p"><span class="ne-text">按</span><span class="ne-text" style="background-color: #FBDE28">y</span><span class="ne-text">确认</span></p><p id="u1ac011e9" class="ne-p"><img src="https://cdn.nlark.com/yuque/0/2026/png/50967139/1767679951757-c40df3b5-df77-4f4f-9c92-061c4ebfc8b5.png" width="520" title="" crop="0,0,1,1" id="ue207087c" class="ne-image"></p><p id="uc19f144a" class="ne-p"><span class="ne-text">滚动结束后，done表示安装完成，此时输入</span></p><pre data-language="shell" id="EUErN" class="ne-codeblock language-shell"><code>conda env list</code></pre><p id="u8c65f3df" class="ne-p"><span class="ne-text">出现多个环境</span></p><p id="u8744ede2" class="ne-p"><img src="https://cdn.nlark.com/yuque/0/2026/png/50967139/1767680078993-1d26087b-aba0-4ea4-be8a-a1f3f81f6708.png" width="579" title="" crop="0,0,1,1" id="u29704101" class="ne-image"></p><p id="ua7ff011f" class="ne-p"><span class="ne-text">激活环境</span></p><pre data-language="shell" id="iVsYl" class="ne-codeblock language-shell"><code>conda activate yolo</code></pre><p id="ue97975cc" class="ne-p"><span class="ne-text">括号显示环境名字后表示环境切换成功</span></p><p id="u7fe7e64d" class="ne-p"><img src="https://cdn.nlark.com/yuque/0/2026/png/50967139/1767680193150-edad609a-a936-43b6-8b17-fc792c09cc00.png" width="282" title="" crop="0,0,1,1" id="u0d71870c" class="ne-image"></p></details>
<details class="lake-collapse"><summary id="u873b7f20"><strong><span class="ne-text">2.安装Pytroch</span></strong></summary><p id="u0ef8be9d" class="ne-p"><span class="ne-text">打开</span><span class="ne-text" style="background-color: #D8DAD9">Anaconda Prompt</span><span class="ne-text">并切换到刚刚创建的yolo环境</span></p><p id="u9e9aa453" class="ne-p"><img src="https://cdn.nlark.com/yuque/0/2026/png/50967139/1767680193150-edad609a-a936-43b6-8b17-fc792c09cc00.png?x-oss-process=image%2Fformat%2Cwebp" width="282" title="" crop="0,0,1,1" id="GVqcS" class="ne-image"></p><p id="uc8b196d7" class="ne-p"><span class="ne-text">进入Pytorch官网，根据CUDA版本找到对应的安装命令</span></p><p id="u329e3313" class="ne-p"><a href="https://pytorch.org/" data-href="https://pytorch.org/" target="_blank" class="ne-link"><span class="ne-text">https://pytorch.org/</span></a></p><p id="ub3596475" class="ne-p"><br></p><p id="u55abd568" class="ne-p"><span class="ne-text" style="background-color: #C1E77E">50系显卡</span></p><p id="u472efa7b" class="ne-p"><img src="https://cdn.nlark.com/yuque/0/2026/png/50967139/1767682614306-638eb774-7126-4c4c-98c8-6d19732d03b6.png" width="1040" title="" crop="0,0,1,1" id="u47c2487e" class="ne-image"></p><p id="u9786bb19" class="ne-p"><span class="ne-text">Pytorch版本不重要，50系需要选择CUDA12.8及以上</span></p><p id="ue3e16520" class="ne-p"><span class="ne-text">复制命令到开</span><span class="ne-text" style="background-color: #D8DAD9">Anaconda Prompt</span><span class="ne-text">中回车安装，如下所示安装完成</span></p><p id="uce35bb96" class="ne-p"><img src="https://cdn.nlark.com/yuque/0/2026/png/50967139/1767682908561-8da48b3b-a223-4aea-ab4c-29a8e8119c56.png" width="1452" title="" crop="0,0,1,1" id="ua8fcfa62" class="ne-image"></p><p id="ue4db8247" class="ne-p"><br></p><p id="ub7e3990c" class="ne-p"><span class="ne-text" style="background-color: #C1E77E">非50系显卡</span></p><p id="ua1239656" class="ne-p"><span class="ne-text">检查显卡驱动是否符合要求（CUDA&gt;11.8）</span></p><p id="u30ade498" class="ne-p"><span class="ne-text">在</span><span class="ne-text" style="background-color: #D8DAD9">Anaconda Prompt</span><span class="ne-text">并下输入</span></p><pre data-language="shell" id="vrqY5" class="ne-codeblock language-shell"><code>nvidia-smi</code></pre><p id="u13c06365" class="ne-p"><span class="ne-text">在返回的信息查看CUDA版本，若没到11.8，则要去更新驱动</span></p><p id="u16841dc4" class="ne-p"><img src="https://cdn.nlark.com/yuque/0/2026/png/50967139/1767683713838-f2b00b34-431b-4ebf-8992-155268077380.png" width="699" title="" crop="0,0,1,1" id="u4f0d341a" class="ne-image"></p><p id="u285fa311" class="ne-p"><span class="ne-text">更新完毕后到Pytorch官网选择以前的安装包</span></p><p id="u19e15e7e" class="ne-p"><img src="https://cdn.nlark.com/yuque/0/2026/png/50967139/1767684851973-2dc0d60b-94b3-4f6e-b05e-a7cdae22692b.png" width="860" title="" crop="0,0,1,1" id="uef0117f1" class="ne-image"></p><p id="u5a55d0c5" class="ne-p"><span class="ne-text">搜索定位到</span><span class="ne-text" style="background-color: #FBDE28">2.5.0</span><span class="ne-text">，找到pip下（Wheel）的安装命令</span></p><p id="u2f8e92c7" class="ne-p"><img src="https://cdn.nlark.com/yuque/0/2026/png/50967139/1767685065434-3aae49ab-1cc3-4e47-94fc-45839888fe26.png" width="1000" title="" crop="0,0,1,1" id="u7611bfd6" class="ne-image"></p><p id="ub0f6b1b7" class="ne-p"><span class="ne-text">复制后在</span><span class="ne-text" style="background-color: #D8DAD9">Anaconda Prompt</span><span class="ne-text">中回车安装，如下所示安装完成</span></p><p id="u8fb30339" class="ne-p"><img src="https://cdn.nlark.com/yuque/0/2026/png/50967139/1767686577501-e480423b-1b61-4a22-affd-727b5b1ee594.png" width="1457" title="" crop="0,0,1,1" id="u2c40160a" class="ne-image"></p></details>
<details class="lake-collapse"><summary id="u3aab1cbc"><strong><span class="ne-text">3.测试Pytroch</span></strong></summary><p id="u7a5d98b6" class="ne-p"><span class="ne-text">输入以下指令，测试cuda版本是否正常</span></p><pre data-language="shell" id="v2ioS" class="ne-codeblock language-shell"><code>pip show torch</code></pre><p id="u8fee2338" class="ne-p"><img src="https://cdn.nlark.com/yuque/0/2026/png/50967139/1767688574594-e43d8940-bc5c-4cd8-a375-31f80ec41f8d.png" width="1000" title="" crop="0,0,1,1" id="u3b085db8" class="ne-image"></p><p id="ua3bf54fc" class="ne-p"><span class="ne-text">进入python命令模式</span></p><pre data-language="shell" id="jgRRz" class="ne-codeblock language-shell"><code>python</code></pre><p id="u719c14b3" class="ne-p"><span class="ne-text">插入torchvison和torch看是否报错</span></p><p id="ufac88a8c" class="ne-p"><img src="https://cdn.nlark.com/yuque/0/2026/png/50967139/1767688843821-0dc931c0-aa46-4551-a40f-707a9d14a5ae.png" width="291" title="" crop="0,0,1,1" id="u700f7533" class="ne-image"></p><p id="u6c129894" class="ne-p"><span class="ne-text">无报错后输入</span></p><pre data-language="shell" id="XhTh9" class="ne-codeblock language-shell"><code>&gt;&gt;&gt;torch.cuda.is_available()</code></pre><p id="u28a4f1ec" class="ne-p"><span class="ne-text">返回True则表示GPU版本可用</span></p><p id="u5db1a6b6" class="ne-p"><span class="ne-text">再输入</span></p><pre data-language="shell" id="dV33g" class="ne-codeblock language-shell"><code>&gt;&gt;&gt;torch.randn(1).cuda()</code></pre><p id="u442689d1" class="ne-p"><span class="ne-text">返回如下则表示GPU版本的Pytorch安装正常</span></p><p id="u287f364c" class="ne-p"><img src="https://cdn.nlark.com/yuque/0/2026/png/50967139/1767689087835-87193410-ec05-4e95-9a01-5f6c8f9caee0.png" width="423" title="" crop="0,0,1,1" id="u595d177f" class="ne-image"></p><p id="ua27edcfe" class="ne-p"><span class="ne-text">Ctrl+Z退出python命令模式</span></p></details>
<details class="lake-collapse"><summary id="u0872de2d"><strong><span class="ne-text">4.安装其他包</span></strong></summary><p id="u14bc52d2" class="ne-p"><span class="ne-text">在</span><span class="ne-text" style="background-color: #D8DAD9">Anaconda Prompt</span><span class="ne-text">并激活环境</span></p><p id="udf1554c1" class="ne-p"><span class="ne-text">通过pushd命令切换到Ultralytics源码根目录（pip源码方式安装）</span></p><p id="u08350444" class="ne-p"><img src="https://cdn.nlark.com/yuque/0/2026/png/50967139/1767690229294-f062d7da-7991-41ae-a5e1-f6807fe82f19.png" width="489" title="" crop="0,0,1,1" id="u2cbdd235" class="ne-image"></p><p id="ucfd00602" class="ne-p"><span class="ne-text">使用如下指令把当前Ultralytics包安装到环境中</span></p><pre data-language="shell" id="NpqGI" class="ne-codeblock language-shell"><code>pip install -e</code></pre><p id="ud0b2accf" class="ne-p"><span class="ne-text">出现如下信息说明安装成功</span></p><p id="u41a1ceee" class="ne-p"><img src="https://cdn.nlark.com/yuque/0/2026/png/50967139/1767690438056-8595e946-e9b9-48fd-aac7-a7a662d334a3.png" width="1455" title="" crop="0,0,1,1" id="u21d68e62" class="ne-image"></p><p id="u723110cb" class="ne-p"><span class="ne-text">至此环境搭建成功</span></p><p id="u99d6162a" class="ne-p"><span class="ne-text"></span></p></details>
## 在VsCode里面运行YOLO
1.配置

配置默认终端-CMD

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/50967139/1767762785936-673d3024-ce26-493e-bf78-26a51d597c68.png)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/50967139/1767766561990-d70dcae4-ea03-4854-ae9c-f97f40e32685.png)

配置默认环境（之前为YOLO创建的环境）

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/50967139/1767766572698-2cafe080-f954-4ff0-a7a0-4eed23f410c0.png)



