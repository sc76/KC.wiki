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