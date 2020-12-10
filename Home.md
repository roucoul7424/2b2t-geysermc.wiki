# 2b2t-geysermc
<img src="https://1.bp.blogspot.com/-a5R7P_h1ivs/X8_EMFyoH4I/AAAAAAAAAlg/yqiLYQLcZCcfFKgaWU934hbLtrqGw-xqwCLcBGAsYHQ/w945-h600-p-k-no-nu/untitled.png"/>


# command:
<img src="https://cdn-images-1.medium.com/max/947/1*IdpTMzcLP9HrI7GVYKfLgA.png" alt="HACKING ANDROID WITH TERMUX | LaptrinhX"/>

open termux and type down the following commands :
-

`curl https://gist.githubusercontent.com/rtm516/e3e07d6595ee41e05a38b03c0f4d7a80/raw/install.sh | bash`

`cd ~/ubuntu_directory/start-ubuntu.sh`

`mkdir bungee`

`cd bungee`

`apt install wget`

`wget https://ci.md-5.net/job/BungeeCord/lastSuccessfulBuild/artifact/bootstrap/target/BungeeCord.jar
java -jar BungeeCord.jar`

`end`

`cd plugins`

`wget https://ci.viaversion.com/job/ViaVersion/lastSuccessfulBuild/artifact/jar/target/ViaVersion-3.2.1-SNAPSHOT.jar`

`cd ..`

`java -jar BungeeCord.jar`

`end`

`sed -i 's/default: 47/default: 340/g' plugins/ViaVersion/config.yml`

`apt install screen`

`cd ~`

`mkdir proxy`

`screen -S proxy bash`

`cd proxy`

`curl -sL https://deb.nodesource.com/setup_15.x | bash -`

`apt-get install -y nodejs`

`git clone https://github.com/PrismarineJS/node-minecraft-protocol`

`cd node-minecraft-protocol`

`cd examples/proxy`

`apt install nano`

`nano proxy.js`

Go to where it says:

  `const targetClient = mc.createClient({`

    host: host,

    port: port,

    username: client.username,

    keepAlive: false,

    version: version

  `})`


(on line 94)

Change it to:

  `const targetClient = mc.createClient({`

    host: host,

    port: port,

    username: 'your.java.edition.login@email.com',

    password: 'your_minecraft_password'

    keepAlive: false,

    version: version

` })`
  
Ctrl + O, enter, Ctrl + X

`nano proxy.js`

go to line 74

and cherche for the port (in my case its 25566):

`const srv = mc.createServer({`

  'online-mode': false,

  port: 25566,

  keepAlive: false,

  version: version

`})`

`screen -S proxy bash`

`cd ~/proxy/node-minecraft-protocol/examples/proxy`

`npm install minecraft-protocol`

`node proxy.js 2b2t.org 1.12.2`

`cd ~/bungee`

`java -jar BungeeCord.jar`



go on geyser app
-----------------------------

then click on java server

for the server adress type

`localhost`

for the port 

`the port that you had to remember (in our case 25566)`



go to mcpe
-----------------------------

add a server:

server ip: `localhost`

server port: `19132`



or

 

just go in friends and you should have an entry whit name : geysermc