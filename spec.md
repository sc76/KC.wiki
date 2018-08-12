```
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
```