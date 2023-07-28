# Requirements

1.	[Burp Suite](https://portswigger.net/burp), any version, professional and community. Burp Suite 2.X works only from version v2020.2.1 due to a bug in a shared library between Burp Suite and Brida
2.	Python, version 2.7 or version 3.X, with pip (virtual environments are supported)
3.	[Frida](https://frida.re/docs/installation/) - pip install frida-tools
4.	[Pyro4](https://pypi.org/project/Pyro4/) - pip install Pyro4
5.	[frida-compile](https://github.com/frida/frida-compile) and consequenly Node.js and npm - npm install frida-compile (**!!! use version 10.2.5, last version of frida-compile do not work at the moment, debug in progress... !!!**)

# Installation from Burp Suite BApp Store

1.	Open Burp Suite
2.	Go to Extender tab
3.	Open BApp Store subtab
4.	Select "Brida, Burp to Frida bridge"
5. 	Click "Install"

# Installation from GitHub

1.	Download the last release of Brida: https://github.com/federicodotta/Brida/releases
2.	Open Burp Suite
3.	Go to Extender tab
4.	Open Extensions subtab
5.	Click "Add"
6. 	Click "Select file" in the "Extension Details" section, select Brida release jar and install the plugin

