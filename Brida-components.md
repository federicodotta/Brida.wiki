# Main elements

Brida GUI is made up of three main elements:

![brida-components-1](https://github.com/federicodotta/Brida/blob/master/images/Components1.PNG)

1.	Tabbed main panel, that contains all Brida tools and configurations
2.	Brida button panel, always visible, with a set of buttons fixed for all the tabs of the main panel (above the two yellow lines) and a set of buttons that depends on the particular tab (below the two yellow lines)
3.	Brida console, always visible, in which Frida and Brida scripts and exceptions are printed

In the tabbed main panel there are the following tabs, described in the following sections:

1.	Configurations
2.	JS Editor
3.	Hooks and functions
4.	Graphical analysis
5.	Graphical hooks
6.	Custom plugins
7.	Generate stubs
8.	Debug export

# Tabben main panel

## Configurations

![brida-components-2](https://github.com/federicodotta/Brida/blob/master/images/Components2.PNG)

Configuration tab include all the settings necessary to Brida to work properly:

*	Full path of python binary
*	Host and port in which Pyro4 server will listen
*	Full path of frida-compile binary
*	Folder that contains all the Brida JS file
*	Application ID of the app to inspect
*	Type of connection (local for local processes, USB for processes executed on an USB-connected device, Remote for processes executed on an remote device through a port redirection)

## JS Editor

![brida-components-3](https://github.com/federicodotta/Brida/blob/master/images/Components3.PNG)

A JS editor integrated into Burp Suite, in order to be able to edit Brida JS files and add custom hooks and exported functions. The editor has JS syntax highlighting.

## Hooks and functions

![brida-components-4](https://github.com/federicodotta/Brida/blob/master/images/Components4.PNG)

This tab includes many default hooks/functions that can be enabled/executed pushing a button. These Frida scripts include the most recent hooks for Android and iOS platforms to bypass and inspect security features. Button in this pane can be also added from the "Custom plugins" section.

## Graphical analysis

![brida-components-5](https://github.com/federicodotta/Brida/blob/master/images/Components5.PNG)

In this tab it is possible to enumerate, inspect and manipulate Java/ObjC (iOS) classes/methods and exports of arbitrary platforms. The tool allow to trace methods/exports with or without backtrace and to change the return value (only with predefined return type).

## Graphical hooks

![brida-components-6](https://github.com/federicodotta/Brida/blob/master/images/Components6.PNG)

In this tab it is possible to enable/disable/remove hooks added in the "Graphical analysis" tab. Hooks added in the "Graphical analysis" now are executed also if the application is killed and restarted, if not disabled or removed.

## Custom plugins

![brida-components-7](https://github.com/federicodotta/Brida/blob/master/images/Components7.PNG)

This tab allows to add Brida custom plugin without the need of coding external plugins that use Brida for the communications with the inspected app. The engine is highly customizable and should minimize the situations in which an external plugin is necessary. Custom plugin can be of the following different types:

* Process requests/responses that pass through every Burp Suite tool, in order to be able to encrypt/decrypt/resign elements of requests and responses using Frida exported functions
* Add custom tab to Burp Suite request/response pane, in order to be able to decrypt/decode/process requests/responses (or portion of them) using Frida exported functions (and then encrypt/encode/process modifications and replacing in original request/response, if any)
* Add custom context menu options to invoke Frida exported functions on requests and responses
* Add buttons that invoke/enable Frida exported functions

## Generate stubs

![brida-components-8](https://github.com/federicodotta/Brida/blob/master/images/Components8.PNG)

If the complex situation could not be solved with the custom plugins engine, this tab generates Java and Python stubs that can be copied and pasted in external plugin, in order to allow the communication between Burp Suite and Frida using Brida.

## Debug exports

![brida-components-9](https://github.com/federicodotta/Brida/blob/master/images/Components9.PNG)

This tab has been added to allow to debug Frida exported functions. In order to use Brida custom plugins (or external plugins that use Brida) it is necessary to put Frida code inside exported functions, called by the plugins. In this tab it is possible to call directly Frida exports, in order to allow an easy debug.

# Brida button panel

Brida button panel is made up of three different sections:

*	On the top there are the status of Pyro4 server and the status (started/stopped) of the application (hooked/not hooked)
*	In the center there is a set of buttons fixed for all the tabs of the main panel (above the two yellow lines). Buttons here are used to start/stop Pyro4 server, spawn/attach/kill/detach an application (with frida-compile compiling) and to reload JS file
*	On the bottom there is a set of buttons that depends on the particular tab (below the two yellow lines)

![brida-components-10](https://github.com/federicodotta/Brida/blob/master/images/Components10.PNG)

# Brida console

![brida-components-11](https://github.com/federicodotta/Brida/blob/master/images/Components11.PNG)

Brida console is the unified destination for output coming from Frida scripts, Brida core, Brida tools and exceptions. All the output of Frida console.log are printed in this console.