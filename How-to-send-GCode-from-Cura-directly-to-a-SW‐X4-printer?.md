## How to send GCode from Cura directly to a SW-X4 printer?

Once you have sliced ​​your project in Cura, you can send the GCode directly to the printer and start printing. To make this possible, you need to install in Cura a plug-in called [Moonraker Connection](https://marketplace.ultimaker.com/app/cura/plugins/emtrax/MoonrakerConnection).

After installing the plugin, select the "Preferences" drop-down menu, then "Configure Cura…" and "Printers".
<img width="920" height="707" alt="Cura-Printers" src="https://github.com/user-attachments/assets/bae3ffef-4f8f-45e5-98d5-027a47580b79" />

You will have an additional [Connect Moonraker] button. Click it.

_A window like this will appear:_<br>
<img width="920" height="707" alt="Cura-Connect_Moonraker" src="https://github.com/user-attachments/assets/f22aad1c-ab6b-45b6-9494-ce9898db8073" />

Now you need to enter the URL address of your Artillery Sidewinder X4 series printer in the "Address (URL)" field and press the [Save] button.

From now, when you sliced a model, you'll have the option to [Send to Artillery Sidewinder X4]. After selecting and confirming this option, a new "Send to Moonraker" window will open. Here you can change the name of the file being sent to the printer and specify whether the printer should begin printing immediately after receive it. When everything is ready, just confirm with the [Upload] button.

> [!Important]
> If you have not checked the "Start print job" option, then the printer will send the file to the printer, but you will have to start it yourself from the printer menu or fluidd panel.