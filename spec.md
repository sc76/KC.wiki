
```
					if(ui.getType() == UnitType.Protoss_Fleet_Beacon || ui.getType() == UnitType.Protoss_Carrier || ui.getType() == UnitType.Protoss_Interceptor){
						buildState = BuildState.carrier_P;
					}

    		if(countEnemyAdvancedDefenceBuilding  >= 4 
    				|| enemyPlayer.allUnitCount(UnitType.Protoss_Photon_Cannon) >= 4){
    			buildState = BuildState.carrier_P;
    		}

		if(buildState == BuildState.carrier_P){
   			// sc76.choi 방어 타입 갯수 늘림, 정수로 할당
   			Config.necessaryNumberOfDefenceUnitType1AgainstProtoss = 4;
   			
   			Config.necessaryNumberOfDefenceUnitType2AgainstProtoss = 15;
   			Config.necessaryNumberOfCombatUnitType2AgainstProtoss = 35;
   			
   			Config.maxNumberOfTrainUnitType2AgainstProtoss = 40;
   			
			excuteUrgentCombatConstructionInBaseLocation(mySecondChokePoint.getCenter().toTilePosition());
		}
```




> BWTA.getRegion(나의 셔틀.getTilePosition()).getPolygon().isInside(타겟유닛.getPosition()) == true 인 경우에 드랍

	