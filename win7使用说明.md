## win7使用说明
- 首先尝试直接使用，不过一般都是不能运行的
- win7使用需要添加python环境
也就是安装python，而安装python需要win7**sp1**
（暂未找到不需要sp1的python版本，也暂未找到可以直接补丁而不用安装python的方法）
安装请在此链接（[百度网盘](https://pan.baidu.com/s/18YIW6FHE4hUJTDkhQu9Y6g?pwd=9fvt) 提取码：9fvt）的win7适配文件夹中找到需要的资源，文件夹已经详细说明过程，对照机器情况按需下载。

**0. 资源文件夹展示**
![image](https://github.com/user-attachments/assets/dfc46727-6c7e-4b09-bd1d-d19a43b89823)

**1. 首先确认电脑位数**
在开始菜单找到“计算机”右键选择属性即可查看。
![image](https://github.com/user-attachments/assets/ef480476-ee52-490c-9de4-1161344c52d6)

**2. 打开程序遇到这些情况，安装python可以解决：**
![b2fc4ccce9dd7b01489d6f4914155ab](https://github.com/user-attachments/assets/67275b81-981c-456f-bbc4-76391a161c9c)

**3. 若系统自带了sp1，不会遇到错误。安装中遇到如下场景，需要下载sp1安装：**
![image](https://github.com/user-attachments/assets/766de207-8a41-4b41-b9b8-f3fe2cddaaf1)

**4. 安装python的注意事项**
![image](https://github.com/user-attachments/assets/26fadb08-4425-48d0-b126-cefb5e4268ae)
勾选了可以直接安装。
若是想修改安装路径，就选择customize installation，第二页直接next，第三页要注意
![image](https://github.com/user-attachments/assets/0fe9428b-4c4b-4b43-b60a-bbd9ad2d021a)

**5. 若安装了python仍缺少，可以找第三个文件夹的备用dll，拷贝到C:\Windows\System32里面。也可以直接用第四个工具，能够修复系统缺失的dll，以及VC++库。**
![image](https://github.com/user-attachments/assets/1dd4eb44-e000-486c-b772-1cb1eeb5c7da)

**之后就可以在win7下使用多开器啦！**
![image](https://github.com/user-attachments/assets/0ca8d92d-0b54-4d05-b3ed-1a958f342450)
![eb81cadc77ce74e6a56ff2b3ddc9db4](https://github.com/user-attachments/assets/b84f0e4f-f311-44b0-a1c4-4b9614022ebf)
（目前发现多开模式中handle模式可能运行异常，大家尽量使用全局多开或者python模式就可以啦~）