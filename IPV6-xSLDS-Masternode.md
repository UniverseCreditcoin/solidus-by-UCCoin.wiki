

                            HOW TO RUN A xSolidus MASTERNODE ON A VPS WITH IPV6
                            
 **  xSolidus HAVE FULL SUPPORT FOR MULTIMASTERNODE MODE ON IPV6 NETWORK (or mixed mode). DUE THE FACT THAT THIS CONFIGURATION REQUARE A HIGH LEVEL KNOLEDGE ABOUT IPV6 NETWORK, WE NOT PROVIDE SUPPORT FOR MULTIMASTERNODE MODE. ASK YOUR SISTEM ADMINISTRATOR TO ASSIST YOU  **                     

                Controller wallet installation and configurations. Ubuntu 18.04 (recomanded) - Ubuntu 20.04 

 Create a Masternode on Controller wallet. (The Controller wallet reside ONLY on your personal PC or Laptop. It is started
by running xsolidus-qt file. Make a backup of wallet.dat, masternode.conf and xsolidus.conf for each masternode, after masternode has been launched.) We RECCOMAND ONLY this configurations as follow.

Controller wallet = wallet installed on personal main PC or Laptop.
VPS wallet = remote wallet installed on VPS.

Step 1: In the Controller wallet, enter the console SETTINGS > DEBUG > CONSOLE and type the following command:
createmasternodekey     --(This will be the masternode’s privkey variable. Keep safe and secret)
ex:  4rrJ31JtCNd8DgaZ7ULzatcQigwyY9X2hdgmmSN9epZ9aQMqiA5

Step 2: In the Controller wallet, enter the following command:
getaccountaddress masternodename   --(This will generate the masternode address. At this addres will be sent coins for collateral amount. masternodename it is your masternode name: mn01; john01; etc as you chose it)
ex:  DDwB82jgepy7pzb13jy7h9iReUWRAw8CGd

Step 3:  In the Controller wallet, send/receive EXACTLY COLLATERAL AMOUNT, NO LESS NO MORE, to the masternode wallet address you generated in Step 2. Allow at least 7 blocks confirmation to complete before moving on.
Verify with command:
getbalance masternodename

Step 4: In the Controller wallet, enter the command into the console:
getmasternodeoutputs    ---works only are sent to MN address EXACTLY COLLATERAL AMOUNT OF COINS.
ex:
"txhash": "9ba28f9a5680a361eac9a457653b7d322a5ad395c65b1939d015c49aa4f1031e",
    "outputidx": 0

Step 5: In the main computer, go into the xSolidus data directory:

Windows	%Appdata%/Roaming/xSolidus/
macOS	~/Library/Application\ Support/xSolidus/
Linux	~/.xSolidus

Open and edit masternode.conf file in text editor and add the following line to it (YOU HAVE TO REPLACE WITH YOUR PERSONAL VALUE):
ex:
mn01 [2a02:3266:4:8:3:2ab1:4793:61ba]:18200 4rrJ31JtCNd8DgaZ7ULzatcQigwyY9X2hdgmmSN9epZ9aQMqiA5 9ba28f9a5680a361eac9a457653b7d322a5ad395c65b1939d015c49aa4f1031e 0

where:
mn01 = the name of your masternode. The same as masternodename from Step 2.
[2a02:3266:4:8:3:2ab1:4793:61ba] = your Unique VPS Public IPv6 address. Should be always added in this format.
18200 = port
4rrJ31JtCNd8DgaZ7ULzatcQigwyY9X2hdgmmSN9epZ9aQMqiA5 = the masternode’s privkey variable, from Steep 1
9ba28f9a5680a361eac9a457653b7d322a5ad395c65b1939d015c49aa4f1031e = the Transaction ID from Step 4
0 = the Transaction Index from step 4

Close the Controller wallet and open it again to load the new configuration file.(restart wallet)

Step 6: In the main computer, open and edit the xsolidus.conf file. Add this recomanded configurations:

rpcuser=username
rpcpassword=userpassword 
logtimestamps=1
daemon=1
server=1
listen=1
rpcallowip=127.0.0.1
port=18200
rpcport=18300
maxconnections=64
masternode=1
masternodeprivkey=the masternode’s privkey variable
externalip=vps address
masternodeaddr=vpsipv6address:18200
addnode=vpsipv6address

The rpc username and userpassword have to be the same on both Controller wallet and VPS wallet.

Close the Controller wallet and open it again to load the new configuration file.(restart wallet)


                   VPS Remote wallet installation and configurations. Ubuntu 18.04 - Ubuntu 20.04 VPS


Step 1: Log in to your VPS via SSH from main computer: (If your Main computer have not install by default ssh, then run command as root:
apt-get install ssh openssh-server

ssh username@serveraddress
enter your VPS password

A clean server install will need some software updates. Enter the following command which will bring the system up to date, if it is absolutely necessary. Requires sudo:
sudo apt-get update && sudo apt-get -y upgrade && sudo apt-get autoremove && sudo apt-get autoclean

The xsolidus binares are built with static libraries, so it is not necessary to instal dependencess. But from some unespected reasons the sistem will ask you for some libraries (if you have a minimal instalation OS), install this ones:

sudo apt-get install build-essential libtool bsdmainutils autotools-dev pkg-config python3 libssl-dev libgmp-dev libevent-dev libboost-all-dev software-properties-common

sudo add-apt-repository ppa:bitcoin/bitcoin
sudo apt-get update

sudo apt-get install libdb4.8-dev libdb4.8++-dev libzmq3-dev

* for Ubuntu 20.04 are not provided libdb4.8-dev libdb4.8++-dev. Instead will be installed libdb5.3++ libdb5.3++-dev libdb++-dev libdb5.3-dev libdb-dev
sudo apt-get install libdb5.3++ libdb5.3++-dev libdb++-dev libdb5.3-dev libdb-dev

------

To check if your port is open, the easiest is to telnet and if you receive any answer (some cryptic answer), then it means your port is open. If port it is not open, then you have to configure iptables/ufw. If you do not know how, ask your system administrator:

start xsolidusd as daemon (xsolidusd -daemon)

telnet 2a02:3266:4:8:3:2ab1:4793:61ba 11333

Trying 2a02:3266:4:8:3:2ab1:4793:61ba...
Connected to 2a02:3266:4:8:3:2ab1:4793:61ba.
Escape character is '^]'.
,�:{getsporks]���
^[
Connection closed by foreign host.

------

or run:

lsof -i -P -n | grep LISTEN | grep 11333
xsolidusd     1141            root   12u  IPv6 104254011      0t0  TCP *:18200 (LISTEN)
xsolidusd     1141            root   13u  IPv4 104254012      0t0  TCP *:18200 (LISTEN)

stop xsolidusd (xsolidus-cli stop)

ping6 2a02:3266:4:8:3:2ab1:4793:61ba

------

Step 2: From the main computer send to VPS the xsolidusd and xsolidus-cli files, using scp command:
From folder where are ONLY xsolidusd and xsolidus-cli, run:
scp * username@serveraddress:/usr/local/bin
or one by one:
scp xsolidusd username@serveraddress:/usr/local/bin
scp xsolidus-cli username@serveraddress:/usr/local/bin
or
scp xsolidusd xsolidus-cli username@serveraddress:/usr/local/bin

Step 3: In the VPS start the wallet:
xsolidusd -daemon

Step 4: Stop the daemon after the blockchain it is downloaded and synced:
You can verify if you have the entire blockchain by comparing the results of commands with:
xsolidus Block Explorer
xsolidus-cli getblockcount
xsolidus-cli getinfo
xsolidus-cli mnsync status

xsolidus-cli stop

Step 5: Edit the configuration file by typing:
nano .xSolidus/xsolidus.conf
add and save this recommanded configurations:

rpcuser=username
rpcpassword=userpassword
logtimestamps=1
daemon=1
server=1
listen=1
rpcallowip=::1
port=18200
rpcport=18300
maxconnections=64
bind=vpsipv6 address
masternode=1
masternodeprivkey=the masternode’s privkey variable,
externalip=vps address
masternodeaddr=vpsipv6address:18200
addnode=45.9.191.168
addnode=5.181.217.6
addnode=[2a02:4780:3:3:7f65:ed38:d471:3522]
addnode=[2a02:4780:8:6:2:8b95:70da:ee6d]

modify properly all datas with your rpcuser, rpcpassword, privkey and ip address.


Start the daemon:
xsolidusd -daemon


                  Start the Masternode

Step 1:
In the Controller wallet, start masternode in console (it is better):
startmasternode alias false masternodename

Step 2:
In VPS wallet start masternode:
xsolidus-cli startmasternode local false

If the result will be:
Not capable masternode: Hot node, waiting for remote activation.
Then you have to wait more time (usual more then 1 hour), and run command again

Run on both Controller wallet and VPS wallet:
masternodedebug
The result will be:
Masternode successfully started

All is done and you will receive the masternode rewards periodicaly in Controller wallet, on main PC. You can close Controller wallet and can be keept closed how long you wish. On start, after full syncred, you will have all rewards in wallet.

We reccomand to verify periodicaly the state of your masternode/s.

In controller wallet, run:
gui: listmastenodeconf
cli: xsolidus-cli listmasternodeconf

{
    "alias": "mn224",
    "address": "IPV6_MN_address:18200",
    "privateKey": "4rhzBEqXpkcPncEHgjXcWknopRbF5LMaqUXGW4xm9j1MBrHQKxK",
    "txHash": "a0925b3d5f03b507127d5159dbeb5a30331391660a76c30ba82be0a3e082aeb5",
    "outputIndex": "1",
    "status": "ACTIVE" 
  }

for an active MN, status should be: "ENABLED" 

Keep open controller wallet till status become  "ENABLED" . Then controller wallet could be closed.


                        Aditional informations:

to monitor your VPS running processes install htop:
sudo apt-get install htop

to check if port it is open:
lsof -i -P -n | grep LISTEN | grep 18200

what is my IP adresses:
ip a
                   
                   
                   
                   
