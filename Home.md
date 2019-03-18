安装 ipos 第一阶段 主网

# 1.安装go语言开发环境

https://dl.google.com/go/go1.12.linux-amd64.tar.gz

sudo tar -zxvf ~/go1.12.linux-amd64.tar.gz -C /usr/local/

vim /etc/profile

export GOROOT=/usr/local/go

export PATH=$PATH:$GOROOT/bin

export GOPATH=$HOME/gopath

source /etc/profile

go version

# 2.下载 代码。

git clone https://github.com/IPOSIO/main-net.git 


# 3.编译

进入到代码目录。cd main-net/

make all

# 4.准备运行

## 4.1新建工作目录，

如 ~/ipos-net

进入目录 

## 4.2 生成节点key

/root/main-net/build/bin/bootnode --genkey=boot.key

## 4.3 启动

/root/main-net/build/bin/geth --rpc --rpccorsdomain "*" --rpcaddr 127.0.0.1    --rpcapi "db,eth,net,personal,web3" --datadir node0 --port 30303  --nodekey=boot.key   console


# 5. 挖矿

设置挖矿账号

miner.setEtherbase("0x123456793663953103cf70235fe37b9893a4db6f")

开启一个线程挖矿

miner.start(1)


查看余额

web3.fromWei(web3.eth.getBalance("0x123456793663953103cf70235fe37b9893a4db6f"),"ether")

停止挖矿

miner.stop()

## 5.1 直接启用挖矿

```
/root/main-net/build/bin/geth --rpc --rpccorsdomain "*" --rpcaddr 127.0.0.1    --rpcapi "db,eth,net,personal,web3" --datadir node0 --port 30303  --nodekey=boot.key  --etherbase 0x123456793663953103cf70235fe37b9893a4db6f --mine --minerthreads 4
```


0x123456793663953103cf70235fe37b9893a4db6f 一定要换成自己的地址。


### 其他常用命令 
管理
查看节点信息

admin.nodeInfo.enode

添加节点



admin.addPeer("enode://2c80d09b7cdbfc961448117d374b0c2a3848c06e9acd5e486b9bc2e95cc3e5772d2433bb015a4eb42f047e7f852c159921fbed53a98a86695ddd5537ea555fe1@47.91.236.121:30303")
	admin.addPeer("enode://c24a2fbce6fbe036cf050b2f04e8ada6214c9e2776a225a79d3c9bcd7ae8b4d3e0baba9ca77e05b19bc6f7c5659483a56d2c7438c974a577925caf54564d2d15@47.244.185.21:30303")


admin.nodeInfo

创建地址

personal.newAccount()


查看块高

eth.blockNumber


查看挖矿收益地址

eth.coinbase


查看交易池子
txpool.content

查看本节点信息
admin.peers

查看节点连接数
net.peerCount