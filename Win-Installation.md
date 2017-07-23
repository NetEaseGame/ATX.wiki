## OpenCV
如果需要SIFT功能，需要改用python2，并修改opencv的安装方法修改为。
```
# For Win 32位
pip install http://o8oookdsx.qnssl.com/opencv_python-2.4.12-cp27-none-win32.whl
# For Win 64位
pip install http://o8oookdsx.qnssl.com/opencv_python-2.4.12-cp27-none-win_amd64.whl
```

如果pip安装遇到问题，也可以把相应的numpy和opencv下载下来。然后在本地安装 [备用下载地址](https://github.com/NetEase/aircv/releases)，安装方法很简单，例如 `pip install opencv??.whl`, pip最好版本高一点(>=8.1.0)，避免出错。

## Android ADB
- Install `ADB` (Android Debug Bridge)

If already installed, just skip the part. recommend version `1.0.36`

* Download address 1: <https://dl.google.com/android/repository/platform-tools-latest-windows.zip>
* Download address 2: <<https://github.com/NetEaseGame/AutomatorX/releases/download/1.0.12/adb-win-1.0.36.zip>
* Download address 3: <http://adbshell.com> (this site update is very slow)

After download, add `adb.exe` to PATH

## FAQ
1. Windows user may found install pyyaml failed.
    
    Just download the pyyaml wheel file and install with pip. <http://www.lfd.uci.edu/~gohlke/pythonlibs/#pyyaml>

## Other
- iOS tools on windows [iMobileDevice](http://quamotion.mobi/iMobileDevice/Download)