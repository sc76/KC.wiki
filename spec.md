BWTA.getRegion(나의 셔틀.getTilePosition()).getPolygon().isInside(타겟유닛.getPosition()) == true 인 경우에 드랍

```
	// 유닛의 위치에서 가까운 DEFENCE_POSITION을 찾는다.
	public Position getTargetPositionForDefence(Unit unit){
		
		Position defencePositionToUnit = null;
		
		if(bestMultiLocation == null
			&& bestMultiLocation != myMainBaseLocation
			&& bestMultiLocation != myFirstExpansionLocation){
			defencePositionToUnit = DEFENCE_POSITION;
		}else{
			double d1 = BWTA.getGroundDistance(unit.getTilePosition(), DEFENCE_POSITION.toTilePosition());
			double d2 = BWTA.getGroundDistance(unit.getTilePosition(), bestMultiLocation.getTilePosition());
			
			if(d1 > d2){
				defencePositionToUnit = BWTA.getRegion(bestMultiLocation.getPosition()).getCenter();
			}else{
				defencePositionToUnit = DEFENCE_POSITION;
			}
		}
		
		return defencePositionToUnit;
	}
```