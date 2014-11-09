Get all regions of a country, a league, or all regions available in Hattrick:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 // Get all regions for a specific country
 $w = $HT->getWorldDetailsByCountryId(5, true);
 for($i=1; $i<=$w->getLeague(1)->getRegionsNumber(); $i++)
 {
  echo $w->getLeague(1)->getRegion($i)->getName() . '<br/>';
 }
 // To get all regions for all countries, use getWorldDetails() function
 // You can all get regions by league id with getWorldDetailsByLeagueId() function
}
catch(HTError $e)
{
 echo $e->getMessage();
}
```