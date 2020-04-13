# Use Brida engine from an graphically-generated Brida plugin

Main feature of Brida 0.4 are Brida internal custom plugins. Thank to his new custom engine, it is possible to create various types of Burp Suite plugins using a graphical user interface, without the need to code anything.

This engine allows to create four types of plugin:

*	**IHttpListener**: plugin able to handle requests and responses that pass through every tool of Burp Suite, passing them (or part of them) to Frida in order to process/edit (example: HTTP request with a signature computed by the mobile application and Brida plugins that recompute the signature using the mobile application itself through Frida to regenerate the signature on every requests that exits from Burp Suite Scanner)
*	**IMessageEditorTab**: plugin able to add a custom Message Editor sub-tab to Burp Suite Request/Response tab (shown in every tool of Burp Suite), in which  a transformation of the request/response executed through Frida is displayed and, if the content of this sub-tab is modifed, another Frida function can be called to replace the content of the original request/response with a transformation of the modified content (example: body HTTP requests and responses encrypted and Brida pluins that add a sub-tab with the decrypted content; if the user changes the decrypted content the plugin encrypts the data with Frida and replace original request/response or part of it with the result)
*	**IContextMenu**: plugin able to add a custom context menu entry to Burp Suite right-click menu and, when the entry is clicked a Frida funciton is called on the request/response (or a portion or the highlighted part) and result is printed in a popup/replaced with a regex/replaced in the highlighted part (example: HTTP POST parameter encrypted and highlighted and Brida plugin that supplies the value to a Frida function that decrypted it and the output is replaced in place of the original HTTP parameter; the pentester/hacker change the value and then call another Brida ContextMnu plugin that encrypts the modified value)
*	**JButton**: plugin that adds a button to the "Hooks and Functions" tab of Brida. Two types of buttons can be added: *Click to execute* or *Click to enable/disable*. The first one execute a Frida function and prints in the result in the Brida console. The second one should be used to enable a Frida hook, that can be disabled when it is no longer needed (example: HTTP POST parameter encrypted and Brida enable/disable button plugin that enables a hook that dinamically changes the encrypption with Frida).

A pratical example on how configure each type of pluing can be found in dedicated subsections of this section.

Each plugin can be **enabled/disabled**, **edited** or **removed**. Furthermore it is possible to **open a debug window** (except for JButton plugin, that didn't make sense) to inspect the modifications made by Brida.

Finally, it is possible to **Import/Export** our custom plugins using the specific buttons on the right size.

