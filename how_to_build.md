编译
====

# openSUSE Leap 15.0
## 运行 `./autogen.sh`

根据提示需要安装
`sudo zypper install autoconf automake`

#### 报错 `warning: macro 'AM_GNU_GETTEXT' not found in library`
执行`sudo zypper install gettext-tools`

#### 报错  `warning: macro 'AM_OPTIONS_WXCONFIG' not found in library`
#### 报错  `warning: macro 'AM_PATH_WXCONFIG' not found in library`
执行`sudo zypper install wxWidgets-devel`

## 备注 
1. 执行 `cnf wx-config` 查看哪些包中有`wx-config`命令
2. 执行 `rpm -qf $(which wx-config)` 查看 上面的命令实际安装的包,这里是wxWidgets-3_2-devel-3.1.1.g3-lp150.2.2.x86_64


## 执行`./configure`
根据提示需要安装
```
sudo zypper install gcc-c++
sudo zypper install libcurl-devel
sudo zypper install libboost_headers1_66_0-devel
```

#### 报错 src/dialog/wxmedit_about_dialog.cpp:75:103: error: ‘wxTE_AUTO_SCROLL’ was not declared in this scope

#### 报错 src/dialog/wxmedit_options_dialog.cpp:826:77: error: cannot convert ‘const wxString’ to ‘const wxChar* {aka const wchar_t*}’ for argument ‘1’ to ‘wxString FilterChar(const wxChar*)’

#### 报错 src/wxm/utils.cpp:208:23: error: ‘wxCharStringHash’ is not a member of ‘wxStringHash’

根据[Converting everything to and from wxString](https://wiki.wxwidgets.org/Converting_everything_to_and_from_wxString)等对代码进行修改。 详见[1212b96](https://github.com/linxiaohui/wxMEdit/commit/1212b962e48ce27b1436ccd32c2712de864fc3ee)

# Linux Mint 19.1

## 运行 ./autogen.sh
#### 报错  warning: macro 'AM_OPTIONS_WXCONFIG' not found in library
#### 报错  warning: macro 'AM_PATH_WXCONFIG' not found in library
需要安装`sudo apt install libwxgtk3.0-dev`

#### 报错: 未满足依赖关系， E 无法修正错误，因为您要求某些软件包维持现状
需要首先
`sudo apt update`, 然后安装软件

## 执行`./configure`
#### 报错 No Package 'glib-2.0' found
#### 报错 No Package 'gtk+2.0' found
根据提示需要安装
```
sudo apt install libgtk2.0-dev g++ libboost1.65-dev libcurl4-openssl-dev
```
