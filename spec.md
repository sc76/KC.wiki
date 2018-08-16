    		if (myKilledCombatUnitCount1 >= 1
       			 && enemyPlayer.allUnitCount(UnitType.Protoss_Cybernetics_Core) > 0
    				&& MyBotModule.Broodwar.getFrameCount() > (24 * 60 * 7)){
    			buildState = BuildState.blockDefence2Dragon8_P;
    		}