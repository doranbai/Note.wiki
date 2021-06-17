在控制面板 程序和功能 – 启用或关闭Windows功能 – 勾选适用于Linux的Windows子系统，然后点击确定等待Windows自动安装。
打开Windows应用商店，搜Ubuntu，然后进行安装。android11需要18LTS版本，根据测试环境要求安装

XTS配置要点
1.ADB 工具 (Windows版与Linux版均需要,且版本号必须相同)
2.Ubuntu里需要安装JDK和aapt
sudo apte-get update
sudo apt install openjdk-11-jre-headless
sudo apt install aapt

多java版本

sudo update-alternatives --config java