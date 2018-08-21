```
	   		if(countEnemyVultureCombatUnitType >= 2
	    			&& MyBotModule.Broodwar.getFrameCount() < (24 * 60 * 8)){
	    			buildState = BuildState.fastVulture_T;
	    			
	    			
					// sc76.choi 방어 타입 갯수 늘림, 정수로 할당
		   			Config.necessaryNumberOfDefenceUnitType1AgainstProtoss = 4;

		   			Config.necessaryNumberOfDefenceUnitType2AgainstProtoss = 2;
		   			Config.necessaryNumberOfCombatUnitType2AgainstProtoss = 10;

		   			Config.necessaryNumberOfDefenceUnitType2AgainstProtoss = 3;
		   			Config.necessaryNumberOfCombatUnitType2AgainstProtoss = 24;
		   			
		   			Config.necessaryNumberOfDefenceUnitType3AgainstProtoss = 1;
		   			Config.necessaryNumberOfCombatUnitType3AgainstProtoss = 8;
		   			
		   			Config.maxNumberOfTrainUnitType1AgainstProtoss = 10;
		   			Config.maxNumberOfTrainUnitType2AgainstProtoss = 50;
		   			Config.maxNumberOfTrainUnitType3AgainstProtoss = 10;
		   			
	    	}
```

```
if(buildState == BuildState.carrier_P){
				// sc76.choi 방어 타입 갯수 늘림, 정수로 할당
	   			Config.necessaryNumberOfDefenceUnitType1AgainstProtoss = 4;
	   			
	   			Config.necessaryNumberOfDefenceUnitType2AgainstProtoss = 15;
	   			Config.necessaryNumberOfCombatUnitType2AgainstProtoss = 38;
	   			
	   			Config.maxNumberOfTrainUnitType1AgainstProtoss = 10;
	   			Config.maxNumberOfTrainUnitType2AgainstProtoss = 50;
	   			
				excuteUrgentCombatConstructionInBaseLocation(mySecondChokePoint.getCenter().toTilePosition());
			}
```

>> 방어시 히드라 숫자 많으면 리턴  
if(myCombatUnitType2List.size() >= 20) return true;  


>> 드라곤8시에 빠른 확장 가능?  

>> 질럿 5마리 보여도 그냥 드라곤8


