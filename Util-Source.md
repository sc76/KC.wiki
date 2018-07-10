```
MyBotModule.Broodwar.self().getUnits() //보이는 모든 아군유닛가져오기
MyBotModule.Broodwar.enemy().getUnits() //보이는 모든 적군유닛가져오기
MyBotModule.Broodwar.getUnitsInRadius(position,radius) //position 주위 반경 radius 안에있는 모든적,아군,중립유닛가져오기
```

```
MyBotModule.Broodwar.drawLineMap(unit.getPosition(), targetUnit.getTargetPosition(), Color.Red);  
```


```
for(Region region : BWTA.getRegions())
{
	// C++ : for (std.set<BWTA.Chokepoint*>.const_iterator c = (*r).getChokepoints().begin(); c != (*r).getChokepoints().end(); c++)
	for(Chokepoint Chokepoint : region.getChokepoints())
	{
		red1.add(Chokepoint.getSides().first);
		red2.add(Chokepoint.getSides().second);
	}
}
```
<pre>
unit.load(Unit arg0);
unit.unload(Unit arg0);
unit.unloadAll();
unit.unloadAll(Boolean arg0);
unit.unloadAll(Position arg0);
unit.unloadAll(Position arg0, Boolean arg0);
</pre>
----
 
<pre>
unit.getUnitsInWeaponRange(arg0)
</pre>
----
<pre>
for(Map.Entry<Integer,UnitInfo> unitInfoEntry : InformationManager.Instance().getUnitAndUnitInfoMap(enemyPlayer).entrySet()) {
	UnitInfo enemyUnitInfo = unitInfoEntry.getValue(); 
	if (enemyUnitInfo.getType().isWorker() == false && enemyUnitInfo.getType().canAttack() && enemyUnitInfo.getLastHealth() > 0) {
		numberOfCompletedEnemyCombatUnit ++; 
	}
	if (enemyUnitInfo.getType().isWorker() == true ) {
		numberOfCompletedEnemyWorkerUnit ++; 
	}
}
</pre>