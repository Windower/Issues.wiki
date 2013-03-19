# Crash Dumps
With us working hard on Windower v4, we're trying to get to the route of the various bugs that have been carried over from 3.4 and the new bugs created with the new systems. The hardest part of fixing these bugs is finding out why they happen, and exactly what happened. The best way to people to help us with this is through Crash Dumps.

In this we'll cover how to download and install WinDbg, how to attach it to your game, and how to create a minidump for us.

## Downloading and Installing WinDbg

WinDbg is the debugger offered by Microsoft with the Windows SDK. There are a few ways you can get this, either by downloading the complete Windows SDK from [Microsofts site](http://msdn.microsoft.com/en-us/windows/hardware/gg463009.aspx) which comes with various other things you probably will never need, or alternatively some nice individual has been taking WinDbg out of the SDK and repackaging it, which you can get from [CodeMachine](http://www.codemachine.com/resources.html). _**If you're downloading it from CodeMachine, ensure you download the 32-bit version.**_

WinDbg is Microsoft's debugger. If you have a 32bit Windows, download WinDbg from http://www.microsoft.com/whdc/devtools/debugging/installx86.mspx#ERB. If you have a 64bit Windows, download WinDbg from http://www.microsoft.com/whdc/devtools/debugging/install64bit.mspx#E4C (You will most likely want the AMD64).

After your download is complete, double-click the file to install it. Next, I Agree, Next, Complete, Install, Finish will do just fine.