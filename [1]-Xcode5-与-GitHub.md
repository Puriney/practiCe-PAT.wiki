本篇在于指导如何快速搭建在Mac下比较友好的开发环境。使用Xcode辅佐以SublimeText进行编写代码，使用GitHub作为代码托管。

## Xcode 搭建工作平台

`Create a new Xcode project` 在你乐意选用的文件夹下建立工作项目。打开Xcode之后新建C文件或者添加已有文件到该项目皆可。

## 配置GitHub

- 进入Xcode建立的`.xcodeproj`文件夹下，这里是`practiCe-PAT.xcodeproj`
- 配置[gitignore](http://www.gitignore.io/)。再把`practiCe-PAT.xcodeproj`写进`.gitignore`文件中去
- git init
- git remote add origin <地址>

Xcode有“commit+push”组拳一套，更加方便。

Xcode的项目在文件夹安排方面我暂时有点儿不理解，会重复项目名字而多一层文件夹，如图：
![](http://imglf2.ph.126.net/Mdxk6uYeCoWtdTIKbcusFg==/6619092984560462300.png)

虽然可以通过GUI来配置Git，但是我尝试多次后难以理解具体怎么操作的，所以还是手工比较清晰。