# 一、说明

请在 Ubuntu v16.04 下构建，使用 root 权限。

注意：请不要在搭建矿池的服务器上搭建区块浏览器。

# 二、更新源

```
apt-get update
```

# 三、安装 node 环境

```
wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.33.8/install.sh | bash

#重启 Xshell，然后输入

nvm install v4
```

# 四、安装

## 第一步，安装 python  make   gcc   g++

```
apt-get install python make gcc g++
```

## 第二步，安装 zeroMq

```
apt-get install libzmq3-dev build-essential 
```

## 第三步，安装 bitcore-node-ulord

1. 在根目录下新建一个文件夹，如：mynode

```
mkdir mynode
```

2. 在刚刚创建好的 mynode 目录下新建 bitcore-node-ulord.json 文件

```
cd mynode
touch bitcore-node-ulord.json
```

3. 打开 mynode/bitcore-node-ulord.json 文件

```
vim bitcore-node-ulord.json
```

4. 输入以下内容，保存并退出： 

&emsp;&emsp;注意： "exec"里的路径需修改为你文件的实际存放路径。

```
{
  "network": "main",
  "port": 3000,
  "services": [
    "bitcoind",
    "insight-api-ulord",
    "insight-ui-ulord",
    "web"
  ],
  "servicesConfig": {
    "bitcoind": {
      "spawn": {
        "datadir": "./data",
        "exec": "/home/<youruser>/mynode/node_modules/bitcore-node-ulord/bin/ulordd"
      }
    },
    "insight-ui-ulord": {
      "routePrefix": "",
      "apiPrefix": "api"
    },
    "insight-api-ulord": {
      "routePrefix": "api"
    }
  }
}
```

5. 在 mynode 目录下新建 data 文件夹

```
mkdir data
```

6. 在 data 目录下新建 ulord.conf 文件

```
cd data
touch ulord.conf
```

7. 进入 data 目录，打开 ulord.conf 输入以下内容，保存并退出:

```
cd data
vim  ulord.conf
```

```
server=1
txindex=1
addressindex=1
timestampindex=1
spentindex=1
zmqpubrawtx=tcp://127.0.0.1:28332
zmqpubrawtxlock=tcp://127.0.0.1:28332
zmqpubhashblock=tcp://127.0.0.1:28332
rpcallowip=127.0.0.1
rpcuser=ulord
rpcpassword=local321
uacomment=bitcore
testnet=0
```

8. 在 mynode 目录下，新建 package.json 文件，配置参数，保存并退出

```
cd mynode
touch package.json
vim package.json
```

&emsp;&emsp;输入以下内容：

```
{
  "description": "A full Ulord node build with Ulord",
  "repository": "https://github.com/UlordChain",
  "license": "MIT",
  "readme": "README.md",
  "dependencies": {
    #https://github.com/UlordChain/bitcore-lib-ulord
    "bitcore-lib-ulord": "^1.0.7", 
    #https://github.com/UlordChain/bitcore-node-ulord
    "bitcore-node-ulord": "^0.1.4",
    #https://github.com/UlordChain/insight-api-ulord
    "insight-api-ulord": "^0.1.1", 
    #https://github.com/UlordChain/insight-ui-ulord
    "insight-ui-ulord": "^0.1.1"
  }
}
```

9. 在 mynode 目录下，安装依赖库，生成 node_modules 文件夹

```
npm install
```

10. 进入 mynode/node_modules/bitcore-lib-ulord ，更新依赖库

```
cd mynode/node_modules/bitcore-lib-ulord
npm update
```

11. 进入 mynode/node_modules/bitcore-node-ulord ，更新依赖库

```
cd mynode/node_modules/bitcore-node-ulord
npm update
```

12. 进入 mynode/node_modules/bitcore-node-ulord/bin ，编译守护进程

&emsp;&emsp;方式一、直接下载并解压已经编译好的守护进程脚本：

```
wget https://github.com/UlordChain/UlordChain/releases/download/Version-1-0-0/ulordchain_ubuntu_v_1_0_0.tar.gz
tar zxvf ulordchain_ubuntu_v_1_0_0.tar.gz
```

&emsp;&emsp;方式二：参考 https://github.com/UlordChain/UlordChain 手动编译守护进程

&emsp;&emsp;示例如下：

&emsp;&emsp;第一步，获取 ulord 守护进程源码

```
git clone https://github.com/UlordChain/UlordChain.git
```

&emsp;&emsp;第二步，安装依赖

```
sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils
sudo apt-get install libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-program-options-dev libboost-test-dev libboost-thread-dev
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:bitcoin/bitcoin
sudo apt-get update
sudo apt-get install libdb4.8-dev libdb4.8++-dev
sudo apt-get install libminiupnpc-dev
sudo apt-get install libzmq3-dev
sudo apt-get install libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler    
sudo apt-get install libqrencode-dev
```

&emsp;&emsp;第三步，编译

```
cd UlordChain
./autogen.sh
./configure
make -j 4
```

&emsp;&emsp;第四步，查看当前目录是否有 ulord-cli、ulordd 两个执行程序存在，如有，即为编译成功。

```
cd src
ls
```

&emsp;&emsp;第五步，拷贝移动

&emsp;&emsp;将 UlordChain/scr 目录下的 ulord-cli 和 ulordd 移动到 mynode/node_modules/bitcore-node-ulord/bin 目录下去

```
cp ulord-cli ../../mynode/node_modules/bitcore-node-ulord/bin
cp ulordd ../../mynode/node_modules/bitcore-node-ulord/bin
```

13. 在 mynode/node_modules/bitcore-node-ulord/bin 目录下输入 `./ulord-cli` 命令，查看信息：

```
./ulord-cli
```

14. 执行 `./ulord-cli getinfo` ，会在根目录下生成  .ulordcore/ulord.conf 文件

```
./ulord-cli getinfo
```

15. 在根目录下打开 .ulordcore/ulord.conf 输入以下内容，保存并退出:

```
vim .ulordcore/ulord.conf 
```

```
server=1
txindex=1
addressindex=1
timestampindex=1
spentindex=1
zmqpubrawtx=tcp://127.0.0.1:28332
zmqpubrawtxlock=tcp://127.0.0.1:28332
zmqpubhashblock=tcp://127.0.0.1:28332
rpcallowip=127.0.0.1
rpcuser=ulord
rpcpassword=local321
uacomment=bitcore
testnet=0
```

16. 进入 mynode/node_modules/bitcore-node-ulord/bin ，输入 `./bitcore-node-ulord start` 命令启动

```
cd mynode/node_modules/bitcore-node-ulord/bin
./bitcore-node-ulord start
```

17. 同步区块数据需要一定的时间，请耐心等待同步完成。

&emsp;&emsp;可在根目录下输入 `tail -f mynode/data/debug.log` 查看同步区块数据进程。

```
cd
tail -f mynode/data/debug.log
```


18. 可输入 `./ulord-cli getinfo` 查看是否完成区块数据同步。

&emsp;&emsp;注意：确保 connections 有连接数，且 blocks 数量与区块浏览器一致，方为同步完成。


```
cd mynode/node_modules/bitcore-node-ulord/bin
./ulord-cli getinfo
```

19. 同步完成可直接访问 http://localhost:3000 。
