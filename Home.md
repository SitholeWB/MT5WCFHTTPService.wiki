_This documentation was taken from http://mtapi4.net/how-to-use/_

# MtApi for .NET
MetaTrader API for using with .NET framework

# How to use

## There are steps to setup MtApi5
_Download executable files from release page_ https://github.com/vdemydiuk/mtapi/releases
1. Install MtApi to program’s folder ( by default “C:\Program Files” ). 
2. Install MtApi expert into the terminal: 
> * **Metatrader 5** \
Click on MtApi5.ex5 from “Start -> MtApi5 -> Expert”. Expert will be added to the terminal automatically.
3. Setup expert’s options:
> *  **Metatrader 5** \
Tools -> Options -> Expert Advisors:\
![](https://raw.githubusercontent.com/SitholeWB/MT4WCFHTTPService/master/lib/images/ExpertAdvisorsOptions_mt5.jpg)
4. Attach MtApi Expert Advisor to Chart.
> *  **Metatrader 5** \
![](https://raw.githubusercontent.com/SitholeWB/MT4WCFHTTPService/master/lib/images/EANavigator_mt5.jpg)

5. Set parameters of MtApi Expert: \
![](https://raw.githubusercontent.com/SitholeWB/MT4WCFHTTPService/master/lib/images/MtApiEAParameters.jpg)
\
Port defines a port of connection.\
It has default values: 8228 (MT5).

6. Add References to MtApi.dll and Newtonsoft.Json.dll into your project in Visual Studio from installed MtApi folder
![](https://raw.githubusercontent.com/SitholeWB/MT4WCFHTTPService/master/lib/images/VsAddRef.png)
7. Enjoy! (see examples for using MtApi [MtApi5TestClient.zip](https://github.com/vdemydiuk/mtapi/releases/download/MT5-v1.0.20/MtApi5TestClient.zip)).
