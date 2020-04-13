# A practical example of IContextMenu Brida plugin

For this example, we will use the same functions used in the IMessageEditorTab example. To resume, we have some encrypted data in requests and responses and we found in the binary the functions that do the encryption/decryption. We want to add to Brida two context menu options that encrypt/decrypt the portion of the request/response highlighted by the user substituting the value with the encrypted/decrypted one, as follow:

1.	*Decrypt*: the user highlight the encrypted portion of the request/response, click with the right-button of the mouse, select *Decrypt* and the selected encrypted value is replaced with the decrypted one obtained executing on the data the chosen Frida exported function (if the request/response tab is non-editable a pop-up shows up)
2.	*Encrypt*: the user highlight a portion of the request/response, click with the right-button of the mouse, select *Encrypt* and the selected value is replaced with the encrypted version obtained executing on the data the chosen Frida exported function (if the request/response tab is non-editable a pop-up shows up)

As for the IMessageEditorTab example, we write two simple Frida exported functions that will execute encryption/decryption for us. *encryptrequest* and *decryptresponse* (this function are named this way because they call two iOS function using Frida name respectively *+ encryptRequest:* and *+ decryptResponse:* but can be used to encrypt/decrypt arbitrary content):

![icontextmenu-plugin-1](https://github.com/federicodotta/Brida/blob/master/images/IContextMenu_Plugin_1.PNG)

Let's start with the *Decrypt* plugin:

![icontextmenu-plugin-2](https://github.com/federicodotta/Brida/blob/master/images/IContextMenu_Plugin_2.PNG)

*	Plugin name: DecryptContextMenu
*	Plugin type: IContextMenu
*	Name of the Frida exported function: **decryptresponse** (the name of the JS function we defined in the previous steps. **DO NOT USE UPPERCASE CHARACTERS IN THE EXPORTED FUNCTION NAMES**)
*	Execute on: **Context menu options named** - **Decrypt** (the name that will appear in the right-button context menu of Burp Suite)
*	Parameters: **highlighted value in request/response** (the portion of the request/response highlighted by clicking and dragging with the left-button of the mouse will be supplied as parameter to the Frida exported function. Brida offers many other different options to pass argument like full request/response, regex with groups, body, headers, dynamic feed with popup, ...)
*	Encode function parameters: **none** (we can encode parameters before sending them to the mobile application but in this situation it is not necessary. This is very important with binary input: in these situations it is better to encode parameters with ASCII-HEX or Base64 and decoding them in the Frida exported functions. All the encode/decode options of the Custom Plugins when clicked open a popup in which it is possible to choose one or more encoding/compression algorithm, like Base64, ASCII-HEX, URL, GZIP, ...)
*	Decode function output: **none** (we can decode output returned by Frida. As for the parameters, if the output is in binary form it is better to encode it in the Frida exported function and decode it in the plugin using this option. In our plugin, the iOS function we are using for our plugin, *+ decryptResponse:*, return the result of our search operation in clear text and consequently we don't need to decode it. In situations in which the decrypted value can contain binary data it is better to encode it someway in our Frida exported function and decode it in our plugin using this drop-down menu)
*	Plugin output: **Replace highlighted value in request/response** (the output of the Frida function will take the place of the highlighted value supplied as parameter to the Frida exported function)
*	Plugin output encoding: **none** (this menu allow us to encode Frida output before inserting it in the chosen place. This can be usefull for example if Frida output is in binary form: in this situation we can choose for example *Base64* encoding that can be comfortably decoded using Burp Suite shortcuts. However, in our current plugin this is not necessary and we set *none*)

Now we can click on "Add plugin" to add our plugin and then to "ENABLE" to enable it:

![icontextmenu-plugin-3](https://github.com/federicodotta/Brida/blob/master/images/IContextMenu_Plugin_3.PNG)

To try our new plugin we can simply send one encrypted request to the Repeater, highlight the encrypted portion, click with the right-button on the mouse and select *Decrypt*:

![icontextmenu-plugin-4](https://github.com/federicodotta/Brida/blob/master/images/IContextMenu_Plugin_4.PNG)

Here the result:

![icontextmenu-plugin-5](https://github.com/federicodotta/Brida/blob/master/images/IContextMenu_Plugin_5.PNG)

We can use the same plugin also to decrypt the response also if it is a non-editable tab; the plugin will show a popup if it can not replace the highlighted data:

![icontextmenu-plugin-6](https://github.com/federicodotta/Brida/blob/master/images/IContextMenu_Plugin_6.PNG)

![icontextmenu-plugin-7](https://github.com/federicodotta/Brida/blob/master/images/IContextMenu_Plugin_7.PNG)

We can then create a similar plugin to handle the encryption (we can add URL encoding to Frida Base64 output in order to be able to send directly our modified request without having to manually do a URL encode step):

![icontextmenu-plugin-8](https://github.com/federicodotta/Brida/blob/master/images/IContextMenu_Plugin_8.PNG)

With our new plugin we can encrypt back our weaponized input and send it to the backend:

![icontextmenu-plugin-8](https://github.com/federicodotta/Brida/blob/master/images/IContextMenu_Plugin_9.PNG)

![icontextmenu-plugin-8](https://github.com/federicodotta/Brida/blob/master/images/IContextMenu_Plugin_10.PNG)

