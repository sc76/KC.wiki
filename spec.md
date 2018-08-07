> excuteUrgentCombatConstructionInBaseLocation(TilePosition tp){  

> BWTA.getRegion(나의 셔틀.getTilePosition()).getPolygon().isInside(타겟유닛.getPosition()) == true 인 경우에 드랍

```
	
	// 유닛의 위치에서 가까운 DEFENCE_POSITION을 찾는다.
	public Position getTargetPositionForDefence(Unit unit){
		
		Position defencePositionToUnit = null;
		BaseLocation cloestBase = getCloestOccupiedBaseLocation(unit.getPosition(), false);
		
		if(cloestBase == null){
			defencePositionToUnit = DEFENCE_POSITION;
		}else{
			double d1 = unit.getDistance(DEFENCE_POSITION);
			double d2 = unit.getDistance(cloestBase);
			
			if(d1 > d2){
				defencePositionToUnit = BWTA.getRegion(cloestBase.getPosition()).getCenter();
			}else{
				defencePositionToUnit = DEFENCE_POSITION;
			}
		}
		
		return defencePositionToUnit;
	}
	
	public BaseLocation getCloestOccupiedBaseLocation(Position pos, boolean include){
		BaseLocation cloestBaseLocation = null;
		double closestDist = 1000000000;
		
		List<BaseLocation> selfBaseLocations = InformationManager.Instance().getOccupiedBaseLocations(myPlayer);
		Iterator<BaseLocation> it = selfBaseLocations.iterator();
		
		while (it.hasNext()) {
			BaseLocation selfBaseLocation = it.next();
			
			if(include == false){
				if(selfBaseLocation == myMainBaseLocation
					|| selfBaseLocation == myFirstExpansionLocation){
					continue;
				}
				
				if(selfBaseLocation.equals(myMainBaseLocation)
					|| (selfBaseLocation.getX() == myMainBaseLocation.getX() && selfBaseLocation.getY() == myMainBaseLocation.getY())
				    || selfBaseLocation.equals(myFirstExpansionLocation)
					|| (selfBaseLocation.getX() == myFirstExpansionLocation.getX() && selfBaseLocation.getY() == myFirstExpansionLocation.getY())) {
						continue;
					}
			}
			
			double dist = pos.getDistance(selfBaseLocation.getX(), selfBaseLocation.getY());
			if(closestDist > dist){
				cloestBaseLocation = selfBaseLocation;
				closestDist = dist;
			}
			
		}
		
		return cloestBaseLocation;
	}
	
```