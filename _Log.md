PHT can log useful informations during your development:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 // start logging, by default a file called "PHT.log" is created in PHT directory
 $HT->startLog();
 // you can stop logging:
 $HT->stopLog();
 // you can log your own text:
 $HT->log("my custom text log");
 // you can define log file path:
 $HT->startLog('/path/to/my/file.log');
}
catch(HTError $e)
{
 echo $e->getMessage();
}
```