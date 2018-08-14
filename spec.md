```

		System.out.println("getCountUnitTypeInPosition : " + getCountUnitTypeInPosition(myPlayer, UnitType.Zerg_Sunken_Colony, DEFENCE_POSITION, Config.TILE_SIZE*7, false, false));
		System.out.println();


	
	public int getCountUnitTypeInPosition(Player player, UnitType type, Position pos, int radius, boolean includeWorker, boolean includeFlyer){

		if (pos == null || pos == null) {
			return 0;
		}
		
		int existTypeCount = 0;
		
		for(Unit unit : MyBotModule.Broodwar.getUnitsInRadius(pos, radius)) {

			if (unit.getType() == type) {
				if (BWTA.getRegion(unit.getPosition()) == null) continue;
				existTypeCount++;
			}
		}
		
		return existTypeCount;
	}

```
```
	BaseLocation bestMultiLocation = null;
	BaseLocation bestMultiLocation1 = null;
	public BaseLocation getBestMultiLocation(){
		
		if(isInitialBuildOrderFinished == false) return null;
		if(enemyMainBaseLocation == null) return null;

//럴커 방어시 unburrow 누락
}else{
					unit.unburrow();
				}
```