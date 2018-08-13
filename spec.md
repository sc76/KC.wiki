프로토스 일때, 럴커 먼저 가고, 초기 빌드오더에서 저글링 뺀다.

```
					if (enemyUnit.getType().isFlyingBuilding()) continue;


	void excuteTemp(){
		if(DEBUG) {
			
			getLurkerDefencePosition();
			
			MyBotModule.Broodwar.drawCircleMap(lurkerDefenceBuildingPos1.toPosition(), 20, Color.Black, true);
			MyBotModule.Broodwar.drawTextMap(lurkerDefenceBuildingPos1.toPosition(), "1");
			MyBotModule.Broodwar.drawCircleMap(lurkerDefenceBuildingPos2.toPosition(), 20, Color.Black, true);
			MyBotModule.Broodwar.drawTextMap(lurkerDefenceBuildingPos2.toPosition(), "2");
			MyBotModule.Broodwar.drawCircleMap(lurkerDefenceBuildingPos3.toPosition(), 20, Color.Black, true);
			MyBotModule.Broodwar.drawTextMap(lurkerDefenceBuildingPos3.toPosition(), "3");
			MyBotModule.Broodwar.drawCircleMap(lurkerDefenceBuildingPos4.toPosition(), 20, Color.Black, true);
			MyBotModule.Broodwar.drawTextMap(lurkerDefenceBuildingPos4.toPosition(), "4");
		}
	}


	private Unit findAttackTargetForMainDefence() {
		
		Unit target = null;
//		if(enemyUnitForMainDefence == null){
		    for (Unit unit : MyBotModule.Broodwar.enemy().getUnits()) {
		    	if(unit.getDistance(myMainBaseLocation.getPoint()) <= Config.TILE_SIZE*15){
		    		if(unit.getType().canAttack() || unit.getType().isFlyer()) {
		    			target = unit;
		    			break;
		    		}
		    	}
		    }
		    return target;
//		}else{
//			return enemyUnitForMainDefence;
//		}
	}

```