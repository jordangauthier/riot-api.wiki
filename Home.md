`<?php
    $id = getSummonerIdByName('markkey');
    echo getAllKillByIdUnranked($id);


//retourne le id dun summoner
function getSummonerIdByName($name)
{
    $url = 'https://na.api.pvp.net/api/lol/na/v1.4/summoner/by-name/'.$name.'?api_key=a8dee79a-8f00-44a5-b5ab-ce734c69b770';

    $ch = curl_init($url);
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, 1);
    curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, false);
    curl_setopt($ch, CURLOPT_SSL_VERIFYHOST, false);
    $result = curl_exec($ch);

    $whereId = strpos($result,'id');
    $startAt = $whereId + 4;
    $endAt = strpos($result,',',$startAt);
    $endAt = $endAt - $startAt;
    $result = substr($result,$startAt,$endAt);

    return $result;
}

//retourne le nom dun summoner selon son id
function getSummonerNameById($id)
{
    $url = 'https://na.api.pvp.net/api/lol/na/v1.4/summoner/'.$id.'?api_key=a8dee79a-8f00-44a5-b5ab-ce734c69b770';

    $ch = curl_init($url);
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, 1);
    curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, false);
    curl_setopt($ch, CURLOPT_SSL_VERIFYHOST, false);
    $result = curl_exec($ch);

    $whereName = strpos($result,'name');
    $startAt = $whereName + 7;
    $endAt = strpos($result , '"' , $startAt);
    $endAt = $endAt - $startAt;
    $result = substr($result,$startAt,$endAt);

    return $result;
}

//aller chercher combien de win unranked le summoner a
function getAllKillByIdUnranked($id)
{
    $url = 'https://na.api.pvp.net/api/lol/na/v1.3/stats/by-summoner/'.$id.'/summary?season=SEASON2016&api_key=a8dee79a-8f00-44a5-b5ab-ce734c69b770';

    $ch = curl_init($url);
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, 1);
    curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, false);
    curl_setopt($ch, CURLOPT_SSL_VERIFYHOST, false);
    $result = curl_exec($ch);

    $whereKill = strpos($result,'"Unranked"');
    $startAt = $whereKill + 18;
    $endAt = strpos($result,',"',$startAt);
    $endAt = $endAt - $startAt;
    $result = substr($result,$startAt,$endAt);

    return $result;
}



`

