Retrieve transfer history informations:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 $history = $HT->getPlayerTransfersHistory('11510518');
 echo $history->getPlayerName().'<br/>';
 for($i=1; $i<=$history->getNumberTransfers(); $i++)
 {
  $transfer = $history->getTransfer($i);
  echo $transfer->getSellerTeamName().' to '.$transfer->getBuyerTeamName().'<br/>';
  echo $transfer->getPrice().'<br/>';
 }
}
catch(HTError $e)
{
 echo $e->getMessage();
}   
```