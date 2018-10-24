■共有

docker run -v [ホストディレクトリの絶対パス]:[コンテナの絶対パス]

●Docker toolbox</br>
Data Volumeと共有フォルダ機能を組み合わせてデータを保存する方法がある。

【基本形】C:\Users 配下をData Volumeにする場合</br>
docker-machine (旧 boot2docker)は Windows環境であれば、</br>
C:\Users をVirtualBox共有フォルダとしてdockerホストの /c/Users に自動マウントされる。

そのため、docker-machineホスト(VMを実行しているホスト)のパスと、
dockerホストのパスとの差異をほとんど気にせずData Volumeにすることができる。

例： hoge ユーザーのユーザーディレクトリをData Volumeにする</br>
docker run -v /c/Users/hoge:/hoge busybox ls -la /hoge

【応用形】C:\Users 配下以外をData Volumeにする場合

1．Virtualbox shared folder 設定</br>
docker-machine ssh default 'sudo mkdir -p /e'
docker-machine ssh default 'sudo mount -t vboxsf -o uid=0,gid=0 E_DRIVE /e'

2．dockerホストにマウントした共有フォルダをData Volumeとして利用する</br>
docker run -v /e:/e busybox ls -la /e