# MonorailSwift wiki

## 1. Logging network traffic

```Monorail.enableLogger()```

That is all. Log will be seen in debug terminal.

Disable it using:

```Monorail.disableLogger()```

## 2. Save log to file

```let logFileUrl = Monorail.writeLog()```

In simulator it will save log to ```~/Library/Caches/tools.monorail/Monorail.json```
In device it will be saved to user's ```Documents/tmp/Monorail.json``` or ```NSTemporaryDirectory/Monorail.json``` which will be printed out in to debug console.

## 3. Retrieve the log 

In simulator you can simply open the folder and copy the file.
In device you can use Airdrop to share it to your laptop.
Another convenience way is to call 
```Monorail.shared.writer?.saveToDocumentDirectory(fileName: "demo")```
It saves the current log file to ```Documents/Monorail``` which can be selected as mock later. 

## 4. Use saved log as mock

Copy log file to your project and get the file URL. One easy way to do this is to use codes like ```MonorailHelper``` saving log directly into Documents folder and select it from menu.

... tbc

## 5. Save/restore consumer variable

## 6. Request matching rule and customisation 

## 7. Manually manage mock file to minimise duplicates 

## 8. Use Monorail in Unit test

## 9. Use Monorail in UI test

## 10. Save/Mock Push notification 

## 11. Time travel

## 12. Binary Data





