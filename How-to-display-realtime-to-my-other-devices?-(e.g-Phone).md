OsuDataDistributeRestful is provide a lot of [RESTFUL style API](https://github.com/OsuSync/OsuDataDistributeRestful#api) for using.You can get data anywhere through http request.So, how to do display these info on my devices? 😄 

**Simple on phone in LAN**

***If your rtpp.html/rtbpm.html/... does not display text when playing, please check that the port 10800, 10801 is already open in the firewall.([How to open firewall ports?](https://github.com/OsuSync/OsuDataDistributeRestful/wiki/How-to-open-firewall-ports%3F))***
1. Download [Sync](https://github.com/OsuSync/Sync/releases) and extract it to folder you like (**Check your zip file if is locked**).
2. Download [RealTimePPDisplayer(v1.3.3 latest)](https://github.com/OsuSync/RealTimePPDisplayer/releases) and [OsuDataDistributeRestful](https://github.com/OsuSync/OsuDataDistributeRestful/releases) and extract it to Sync root folder,then open Sync.exe, program will be automatic to download&install other plugins which this plugin requires.
![](https://puu.sh/AlPlc/99140f6b07.png)
When all are done.You will see this normally:
![](https://puu.sh/AlPq6/13568669e4.png)
3. Now open Sync.exe and input `http://localhost:10800/api` in your browser
![](https://puu.sh/AlPK5/3874f0b517.png)
OsuDataDistributeRestful is work!
4. Close Sync.exe and open config.ini in Sync folder.<br>
append/(modify as) `restful` to `OutputMethods` in `[RealTimePPDisplayer.SettingIni]` section.Like this:
```
[RealTimePPDisplayer.SettingIni]
OutputMethods=wpf,restful     #PP information will output to OsuDataDistributeRestful and WPF window at same time.
```
modify `True` to `AllowLAN` in `[OsuDataDistributeRestful.SettingIni]` section.Like this:
```
[OsuDataDistributeRestful.SettingIni]
AllowLAN=True
```
Ok, save.

5. run Sync.exe ** as Admin**
![](https://puu.sh/AlQ0U/c40ba7f0aa.png)
Or you will get a exception.
![](https://puu.sh/AlQ2T/52574e8588.png)

6. Let your phone connect your LAN,open start phone browser in input: 
`http://oddr.kedamaovo.moe/rtpp.html?host=(YourPCLocalIP)`
<br/>
for example : 
`http://oddr.kedamaovo.moe/rtpp.html?host=127.0.0.1`

<br/> 
if you dont know what's your pc local ip.You can google or try these address:

![](https://puu.sh/AlQir/abf5ef2ffc.png)
if you input and show successfully. Enjoy!

![](https://puu.sh/AA6DY/bf88cad3f6.png)

<br/>
If you have any problem , You can take a issue or email me for help.