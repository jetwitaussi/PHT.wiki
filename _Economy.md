Retrieve economy informations:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 $economy = $HT->getEconomy(HTMoney::Sverige);
 echo $economy->getCash().'<br/>';
 echo $economy->getCosts()->getTotal().'<br/>';
 echo $economy->getIncome()->getTotal().'<br/>';
 echo $economy->getWeekExpected().'<br/>';
 echo $economy->getLastWeekTotal().'<br/>';
}
catch(HTError $e)
{
 echo $e->getMessage();
}   
```