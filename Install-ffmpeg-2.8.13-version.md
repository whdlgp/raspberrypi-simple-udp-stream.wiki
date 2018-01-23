# Install ffmpeg 2.8.13 version

## Download ffmpeg 2.8.13

download 2.8.13 version of ffmpeg

https://www.ffmpeg.org/download.html

## Configure ffmpeg

* 다운로드 받은 ffmpeg 2.8.13 버전을 적당한 위치에 압축을 푼다.
* 압축 푼 위치에서 configure 파일이 있는지 확인하고, 다음과 같이 실행한다.
```
./configure --enable-avresample --disable-yasm --enable-shared --enable-gpl --enable-protocol=rtp
```
![](https://i.imgur.com/cNcsqeG.png)

## Make and install ffmpeg

make 명령어를 원하는 옵션과 함께 친다.
```
make -j4
```
-j4와 같은 옵션을 주면 멀티쓰레드로 컴파일을 한다. 그냥 컴파일해도 되는대 아마 무지 느릴것이다.
![](https://i.imgur.com/jVM5c5D.png)

컴파일이 완료 되면, make install 명령어로 설치한다.
```
sudo make install
```
설치할떄 sudo를 사용하는데, 권한이 필요하기 때문에 사용한다.

![](https://i.imgur.com/GGoWwGp.png)

설치후 간단하게 설치가 되었음을 확인하려면 console 에서 ffmpeg 을 쳐보면 된다.
```
ffmpeg

ffmpeg version 2.8.13 Copyright (c) 2000-2017 the FFmpeg developers
  built with gcc 5.4.0 (Ubuntu 5.4.0-6ubuntu1~16.04.5) 20160609
  configuration: --enable-avresample --disable-yasm --enable-shared --enable-gpl --enable-protocol=rtp
  libavutil      54. 31.100 / 54. 31.100
  libavcodec     56. 60.100 / 56. 60.100
  libavformat    56. 40.101 / 56. 40.101
  libavdevice    56.  4.100 / 56.  4.100
  libavfilter     5. 40.101 /  5. 40.101
  libavresample   2.  1.  0 /  2.  1.  0
  libswscale      3.  1.101 /  3.  1.101
  libswresample   1.  2.101 /  1.  2.101
  libpostproc    53.  3.100 / 53.  3.100
Hyper fast Audio and Video encoder
usage: ffmpeg [options] [[infile options] -i infile]... {[outfile options] outfile}...

```

# Uninstall ffmpeg
참고로 다운로드 받은 ffmpeg 파일은 uninstall 전까지는 남겨두는것이 좋다.
나중에 이 파일에 포함된 Makefile을 이용해 삭제도 진행하기 때문이다.

```
sudo make uninstall
```
