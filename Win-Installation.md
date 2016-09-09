iOS的测试只能在Mac上，Windows上的用户请自觉前往苹果官网购买

## OpenCV
windows推荐直接通过pip安装,

```
# For Win32
pip install http://o8oookdsx.qnssl.com/opencv_python-2.4.12-cp27-none-win32.whl
# For AMD64
pip install http://o8oookdsx.qnssl.com/opencv_python-2.4.12-cp27-none-win_amd64.whl
```

如果pip安装遇到问题，也可以把相应的numpy和opencv下载下来。然后在本地安装 [备用下载地址](https://github.com/NetEase/aircv/releases)，安装方法很简单，例如 `pip install opencv??.whl`, pip最好版本高一点(>=8.1.0)，避免出错。

## AutomatorX
```sh
pip install --upgrade --pre atx
```

## FAQ
1. Windows user may found install pyyaml failed.
    
    Just download the pyyaml wheel file and install with pip. <http://www.lfd.uci.edu/~gohlke/pythonlibs/#pyyaml>