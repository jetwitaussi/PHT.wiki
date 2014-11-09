To test your application in both modes, HT Supporter activated and deactivated:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 // It works only with the token of the app owner
 $HT->enableHTSupporter(); // now you are HT Supporter
 // and you can get supporter info:
 // result will be 0, 1, or -1
 echo 'Position change: '.$HT->getLeague()->getTeam(4)->getPositionChange().'<br/>';
 $HT->disableHTSupporter(); // now you are not HT Supporter
 // don't forget to clear PHT cache if you change supporter status during session
 $HT->clearLeague();
 // and you can't access supporter info, then you can test your app in this context:
 // result will be null
 echo 'Position change: '.$HT->getLeague()->getTeam(4)->getPositionChange().'<br/>'; 
 $HT->resetHTSupporter(); // back to your own mode
 }
}
catch(HTError $e)
{
 echo $e->getMessage();
}
```