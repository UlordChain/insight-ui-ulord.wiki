# I. Explanation

Please build under Ubuntu v16.04, using root privileges.

Note: Please do not build a block browser on the server that builds the mining pool.

# II. Update-source

```
apt-get update
```

# III. Install the node environment

```
wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.33.8/install.sh | bash

#Restart Xshell and enter

nvm install v4
```

# IV. Install

## Step 1, install python  make   gcc   g++

```
apt-get install python make gcc g++
```

## Step 2, install zeroMq

```
apt-get install libzmq3-dev build-essential 
```

## Step 3, install bitcore-node-ulord

1. Create a new folder in the root directory, such as: mynode

```
mkdir mynode
```

2. Create a new bitcore-node-ulord.json file in the newly created mynode directory

```
cd mynode
touch bitcore-node-ulord.json
```

3. Open the mynode/bitcore-node-ulord.json

```
vim bitcore-node-ulord.json
```

4. Enter the following, save and exit:

&emsp;&emsp;Note: The path in "exec" must be changed to the actual storage path of your file.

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

5. Create a new data folder in the mynode directory

```
mkdir data
```

6. Create a new ulord.conf file in the data directory

```
cd data
touch ulord.conf
```

7. Enter the data directory and open ulord.conf to enter the following content, save and exit:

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

8. In the mynode directory, create a new package.json file, configure parameters, save and exit

```
cd mynode
touch package.json
vim package.json
```

&emsp;&emsp;enter the following content:

```
{
  "description": "A full Ulord node build with Ulord",
  "repository": "https://github.com/UlordChain",
  "license": "MIT",
  "readme": "README.md",
  "dependencies": {
    "bitcore-lib-ulord": "^1.0.7", //https://github.com/UlordChain/bitcore-lib-ulord
    "bitcore-node-ulord": "^0.1.4", //https://github.com/UlordChain/bitcore-node-ulord
    "insight-api-ulord": "^0.1.1", //https://github.com/UlordChain/insight-api-ulord
    "insight-ui-ulord": "^0.1.1" //https://github.com/UlordChain/insight-ui-ulord
  }
}
```

9. In the mynode directory, install the dependency library and generate the node_modules folder

```
npm install --unsafe-perm=true
```

10. Go to mynode/node_modules/bitcore-lib-ulord and update the dependent library

```
cd mynode/node_modules/bitcore-lib-ulord
npm update --unsafe-perm=true
```

11. Go to mynode/node_modules/bitcore-node-ulord , update the dependent library

```
cd mynode/node_modules/bitcore-node-ulord
npm update --unsafe-perm=true
```

12. Go to mynode/node_modules/bitcore-node-ulord/bin , and compile the daemon

&emsp;&emsp;Method 1, directly download and extract the compiled daemon script:

```
wget https://github.com/UlordChain/UlordChain/releases/download/Version-1-0-0/ulordchain_ubuntu_v_1_0_0.tar.gz
tar zxvf ulordchain_ubuntu_v_1_0_0.tar.gz
```

&emsp;&emsp;Method 2: refer to the [https://github.com/UlordChain/UlordChain](https://github.com/UlordChain/UlordChain) to manually compile daemon
&emsp;&emsp;Example:

&emsp;&emsp;Step 1, get ulord daemon source code

```
git clone https://github.com/UlordChain/UlordChain.git
```

&emsp;&emsp;Step 2, install the dependencies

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

&emsp;&emsp;Step 3, compile

```
cd UlordChain
./autogen.sh
./configure
make -j 4
```

&emsp;&emsp;Step 4, check whether the current directory has ulord-cli and ulordd executable programs. If so, it is compiled successfully

```
cd src
ls
```

&emsp;&emsp;Step 5, copy 

&emsp;&emsp;Move ulord-cli and ulordd under the UlordChain/scr directory to the mynode/node_modules/bitcore-node-ulord/bin directory 

```
cp ulord-cli ../../mynode/node_modules/bitcore-node-ulord/bin
cp ulordd ../../mynode/node_modules/bitcore-node-ulord/bin
```

13. Enter the ./ulord-cli command in the mynode/node_modules/bitcore-node-ulord/bin directory to view the information:

```
./ulord-cli
```

14. Executing ./ulord-cli getinfo generates the .ulordcore/ulord.conf file in the root directory

```
./ulord-cli getinfo
```

15. Open .ulordcore/ulord.conf in the root directory and enter the following content, save and exit:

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

16. Enter mynode/node_modules/bitcore-node-ulord/bin and enter the ./bitcore-node-ulord start command to start

```
cd mynode/node_modules/bitcore-node-ulord/bin
./bitcore-node-ulord start
```

17. It will take some time to synchronize the block data. Please wait patiently for the synchronization to complete.

&emsp;&emsp;You can enter tail-f mynode/data/debug.log in the root directory to view the synchronizing block data process.

```
cd
tail -f mynode/data/debug.log
```


18. You can enter `./ulord-cli getinfo` to view if the block data synchronization is complete.

&emsp;&emsp;Note: Make sure there are connections, and the number of blocks is the same as the block browser. In this condition, the synchronization is completed.


```
cd mynode/node_modules/bitcore-node-ulord/bin
./ulord-cli getinfo
```

19. When the synchronization is complete, you can access to http://localhost:3000.
