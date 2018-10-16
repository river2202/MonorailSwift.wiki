# MonorailSwift wiki

1. Logging network traffic

```Monorail.enableLogger()```

That is all. Log will be seen in debug terminal.

Disable it using:

```Monorail.disableLogger()```

2. Save log to file

```let logFileUrl = Monorail.writeLog()```

In simulator it will save log to ```~/Library/Caches/tools.monorail/Monorail.json```
In device it will be saved to user's ```Documents/tmp/Monorail.json``` or ```NSTemporaryDirectory/Monorail.json``` which will be printed out in to debug console.

3. Retrieve the log 

In simulator you can simply open the folder and copy the file.
In device you can use Airdrop to share it to your laptop.
Another convenience way is to call 
```Monorail.shared.writer?.saveToDocumentDirectory(fileName: "demo")```
It saves the current log file to ```Documents/Monorail``` which can be selected as mock later. 

