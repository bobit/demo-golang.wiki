Welcome to the demo-golang wiki!

## 环境配置

## 环境变量配置
```
GOROOT=D:\Go #设置为go安装的路径
GOPATH=F:\Projects\demo-golang #默认安装包的路径
GOBIN=F:\Projects\demo-golang\bin
编辑环境变量Path，在变量值中加入
%GOPATH%\bin
%GOROOT%\bin
%GOBIN%
```

## 运行
在src目录下，新建文件hello.go，编写代码。 
控制台执行go install，会在bin生成exe文件。

## 项目目录

- src存放源代码
- pkg编译后生成的文件
- bin编译后生成的可执行文件

## 备注
go build hello.go 生成的hello.exe并没有在bin生成，而是在与源码hello.go同级目录src下生成。
