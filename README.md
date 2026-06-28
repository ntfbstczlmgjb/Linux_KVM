# 手順１【KVMインストール】
> ### カーネル
> ```
> $ uname -r
> 2.6.20
> ```
> CentOS 5.11 Final [2.6.18]
> CentOS 6.10 Final [2.6.32]
> つまりCentOS6以降が必要
> 
> 
## 手順１－２
> ### KVMインストール
> $ sudo yum install -y 
> 
> グループ１
> qemu-kvm
> libvirt
> virt-install
> libvirt-python
> libvirt-client

> グループ２
> libguestfs
> libvirt
> libvirt-client
> python-virtinst
> qemu-kvm
> virt-manager
> virt-top
> virt-viewer
> virt-who
> virt-install
> bridge-utils
> 
> と色々入れるものがある（ってか人によって異なる）関係する全てになるとどのくらいあるの？

> GUIツールでパスワードを聞かれるなら
「libvirt」グループに追加する
imgの管理がおそらく「qemu」グループなのでそちらにも追加する？
```
$ gpasswd -a kvmm libvirt
$ gpasswd -a kvmm qemu
```

## 手順１－３
> ### サービス起動と有効化
> ```
> $ systemctl start libvirtd
> $ systemctl enable libvirtd
> $ systemctl status libvirtd
> ```
> GUIで「virt-manager」を使うならグループ「kvm？」に追加する

## 手順１－４
> 再起動
> しないとインストールでエラーになる

# 手順２【VNCインストール】
ってかリモート接続の設定？？？

[xrdp](:/85939b9a67f54f9d9324ced716cfc6c5)

結局手順は？
```
$ yum install tigervnc-server
$ yum install xrdp
```

firewall-cmdの場合ポート番号かサービスで通信を制御できるの？
sshは初めから設定されている

[firewall-cmd](:/4e1c847fbf104a38b724cdd5ca2285a3)


## 手順２－１ 設定
```
/usr/lib/systemd/system/vncserver@.service
```


```
ポート開放
firewall-cmd --permanent --zone=public --add-port=3389/tcp
再起動
firewall-cmd --reload
確認
firewall-cmd --list-all
```


# 【ブリッジ設定】手順３

nmcli【NetworkManagerCommandLineInput】を使った手順
nmcliはGNOME Porjectの一員らしい

## 手順３－１
ブリッジインターフェイスの作成
```
$ nmcli connection add type bridge con-name bridge0 ifname bridge0
```
con-nameとifnameを同じにすると簡単だが動作が分かり難くなる

## 手順３－２
nicデバイス名の確認
```
$ nmcli con show
$ nmcli dev state
```

## 手順３－３
インターフェイスをブリッジに割り当てる（この言葉が分かり難い）
```
$ nmcli connection add type ethernet slave-type bridge con-name bridge0-port1 ifname enp7s0 master bridge0
```

## 手順３－４
```
$ nmcli connection modify bridge0 ipv4.addresses '192.0.2.1/24'
$ nmcli connection modify bridge0 ipv4.gateway '192.0.2.254'
$ nmcli connection modify bridge0 ipv4.dns '192.0.2.253'
$ nmcli connection modify bridge0 ipv4.dns-search 'example.com'
$ nmcli connection modify bridge0 ipv4.method manual
```

## 手順３－５
STP (Spanning Tree Protocol) の無効化
どんな効果が？
```
# nmcli connection modify bridge0 bridge.stp no
```

## 手順３－６
ブリッジ接続の「connection.autoconnect-slaves」を有効にする
```
$ nmcli connection modify bridge0 connection.autoconnect-slaves 1
```

## 手順３－７
ブリッジの起動
```
$ nmcli connection up bridge0
```

## 手順３－８
検証
```
$ ip link show master bridge0
$ bridge link show
$ brctl show
```

NAT（virtbr0）は無効化・削除しなくていいの？

# 手順４【xrdpインストール】
## 【CentOS7】
インストール
```
$ yum install tigervnc-server
$ yum install epel-release【Extraパッケージ群】
$ yum install xrdp
```

## VNC設定（ポート：５９０ｘ）
### 設定ファイルのコピー
```
$ cp /usr/lib/systemd/system/vncserver@.service
     /etc/systemd/system/vncserver@:2.service
```
### 設定ファイルの編集
```
$ nano /etc/systemd/system/vncserver@:2.service
<user>を任意のログインユーザ名に変更
```

### ログインユーザのPW
```
# su -l ログインユーザ
# vncpasswd
```

### サービスの起動と登録
```
# systemctl daemon-reload
# systemctl enable vncserver@:2
# systemctl restart vncserver@:2
```


### ファイヤーウォールの設定
```
ポート開放
firewall-cmd --permanent --zone=public --add-port=5902/tcp
再起動
firewall-cmd --reload
確認
firewall-cmd --list-all
```


## xrdp設定（ポート：３３８９）
### 設定
日本語キーボード対応


### サービスの起動と登録
```
$ systemctl start xrdp.service
$ systemctl enable xrdp.service
```
### ファイヤーウォールの設定
```
ポート開放
firewall-cmd --permanent --zone=public --add-port=3389/tcp
再起動
firewall-cmd --reload
確認
firewall-cmd --list-all
```
