# Install OpenCV 2.4.13.5 version
## 의존성 패키지 설치

OpenCV 공식 문서에 나와있는대로 설치해도 되지만, 우리는 ffmpeg을 직접 설치했기 때문에 해당 부분은 제거한 뒤에 설치한다.

```
[compiler] sudo apt-get install build-essential
[required] sudo apt-get install cmake git libgtk2.0-dev pkg-config
[optional] sudo apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev
```

## OpenCV 2.4.13.5 다운로드

아래 링크를 통해서 다운로드 받는다.

https://github.com/opencv/opencv/releases/tag/2.4.13.5

## configure and install

압축을 푼 후에 build 라는 디렉토리를 만든다(사실 이름은 별 상관없다)

![](https://i.imgur.com/uWsG8ws.png)

만들어진 build 디렉토리에 들어가 다음과 같이 cmake를 실행해준다.
```
cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local ..
```

![](https://i.imgur.com/HiI4eFl.png)

아마 위와 같이 주르륵 하고 많이 출력이 될 탠데, 주의깊게 봐야할 부분은 FFmpeg 관련 부분이다.

![](https://i.imgur.com/mGc16r1.png)

혹시 위와 같이 ffmpeg 부분에 Yes 가 안되있는 경우 ffmpeg 설치부터 다시 해야한다.

위 작업이 완료가 되면 make를 실행해준다.  
make를 실행하면서 컴파일 속도가 너무 느리다면 -j4와 같은 옵션을 주어 컴파일 속도를 높혀도 된다.
![](https://i.imgur.com/D28w88O.png)

make 가 완료가 되면 아래와 같이 install 을 하면 된다.

```
sudo make install
```

![](https://i.imgur.com/7QQgcNv.png)

설치 확인은 다음과 같이 하면된다.
설치한 버전에 해당하는 숫자가 뜨면 설치가 완료된 것이다.
```
pkg-config --modversion opencv        
2.4.13.5
```

# Uninstall OpenCV

다음과 같이 uninstall 옵션으로 make를 실행해주면 된다.

```
sudo make uninstall
```