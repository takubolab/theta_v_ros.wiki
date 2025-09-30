# 初回設定

## ドライバのインストール

```
# 必要なパッケージのインストール
sudo apt install -y build-essential cmake libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev libusb-1.0 libjpeg-dev libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev v4l2loopback-dkms

# OpenCVをビルド・インストール
wget -O opencv.zip https://github.com/opencv/opencv/archive/3.4.14.zip
unzip opencv.zip
cd opencv-3.4.14
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local ..
make -j4
sudo make install

# libuvc-theta をビルド・インストール
git clone https://github.com/ricohapi/libuvc-theta
cd libuvc-theta
mkdir build
cd build
cmake ..
make
sudo make install
```
## サンプルのインストール
動作確認用のサンプルです。カメラが画像を取れているか確認してください。
```
git clone https://github.com/codetricity/libuvc-theta-sample

cd libuvc-theta-sample/gst
make
./gst_viewer
```
## ROS2で利用
画像が取れることを確認したら当レポジトリをクローンしてビルドしてください。

```
# インストールしたいワークスペースに移動
cd ~/colcon_ws/src
# 当リポジトリをクローン
git clone https://github.com/takubolab/theta_v_ros.git -b humble
# ビルド
colcon build
```

以下のコマンドで画像がパブリッシュされます。画像はrqtで確認できます。
```
ros2 launch theta_v_ros theta.launch.py
```

[参考]
https://qiita.com/onushi-k/items/8440ba1add465ba9c38b