# Crash Dumps
With us working hard on Windower v4, we're trying to get to the route of the various bugs that have been carried over from 3.4 and the new bugs created with the new systems. The hardest part of fixing these bugs is finding out why they happen, and exactly what happened. The best way to people to help us with this is through Crash Dumps.

In this we'll cover how to download and install WinDbg, how to attach it to your game, and how to create a minidump for us.

## Downloading and Installing WinDbg

WinDbg is the debugger offered by Microsoft with the Windows SDK. There are a few ways you can get this, either by downloading the complete Windows SDK from [Microsofts site](http://msdn.microsoft.com/en-us/windows/hardware/gg463009.aspx) which comes with various other things you probably will never need, or alternatively some nice individual has been taking WinDbg out of the SDK and repackaging it, which you can get from [CodeMachine](http://www.codemachine.com/resources.html). _**If you're downloading it from CodeMachine, ensure you download the 32-bit version.**_

After downloading it, follow the simple installation instruction given with it, install it to the default place and so on.

## Running WinDbg

### On Windows XP, Vista and 7
You will find WinDbg (X86) on your start-menu under All Programs >> Debugging Tools for Windows. If you are on Vista or 7 you will then need to run this as an Administrator, to do this right click the shortcut, go to properties, click Open File Location. Then right click windbg.exe (the .exe may be hidden, if so it'll just say windbg) and go to properties. Click the compatibility tab and put a checkbox on "Run as Administrator". Now double click windbg or open it from your start menu again, and it'll prompt UAC if its enabled to run as administrator, click yes and it will open.

### On Windows 8
You will find it on your start-screen labeled as WinDbg (X86), when you have found it, right click it, and click the "Run as Administrator" option. You may receive a UAC prompt if its enabled to run as administrator, click yes and it will open.

_**If WinDbg is not running as Administrator, you will get an error when trying to attach to PlayOnline, so it is vital you do it.**_

