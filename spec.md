```
}if(buildState == BuildState.carrier_P){
					buildOrderArrayOfMyCombatUnitType = new int[]{1, 2, 2, 2, 2, 1, 2, 2, 2, 2, 2, 2}; 	// 저글링 히드라 히드라 럴커 뮤탈 뮤탈
				}
```
  
  
```

		if(buildState == BuildState.blockDefence2Dragon8_P){
			
			if(myPlayer.completedUnitCount(UnitType.Zerg_Hydralisk) >= 8){
	   			// sc76.choi 방어 타입 갯수 늘림, 정수로 할당
				// 저글링
	   			Config.necessaryNumberOfDefenceUnitType1AgainstProtoss = 8;
	   			Config.necessaryNumberOfCombatUnitType1AgainstProtoss = 14;
	   			
	   			// 히드라
	   			Config.necessaryNumberOfDefenceUnitType2AgainstProtoss = 10;
	   			Config.necessaryNumberOfCombatUnitType2AgainstProtoss = 20;
	   			
	   			// 럴커
	   			Config.necessaryNumberOfDefenceUnitType3AgainstProtoss = 2;
	   			Config.necessaryNumberOfCombatUnitType3AgainstProtoss = 5;
	   			
	   			// 저글링, 히드라 생산제한
	   			Config.maxNumberOfTrainUnitType1AgainstProtoss = 20;
	   			Config.maxNumberOfTrainUnitType2AgainstProtoss = 50;
	   			
	   			if(myKilledCombatUnitCount2 >= 30){
	   				Config.BuildingDefenseTowerSpacing = 1;
	   				Config.necessaryNumberOfDefenseBuilding1AgainstProtoss = 6;
		   			Config.necessaryNumberOfDefenseBuilding2AgainstProtoss = 6;
	   			}else{
	   				Config.BuildingDefenseTowerSpacing = 2;
		   			Config.necessaryNumberOfDefenseBuilding1AgainstProtoss = 4;
		   			Config.necessaryNumberOfDefenseBuilding2AgainstProtoss = 4;
	   			}
	   			
	   			// 즉각 해처리 증설
	   			excuteUrgentCombatConstructionInBaseLocation(mySecondChokePoint.getCenter().toTilePosition());
			}

```