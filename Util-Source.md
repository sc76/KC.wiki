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
public void printUintData(){
		
		int UnitAndUnitInfoMapSize = InformationManager.Instance().getUnitData(myPlayer).getUnitAndUnitInfoMap().size();
		Iterator<Integer> it = InformationManager.Instance().getUnitData(myPlayer).getUnitAndUnitInfoMap().keySet().iterator();
		while (it.hasNext()) {
			UnitInfo ui = InformationManager.Instance().getUnitData(myPlayer).getUnitAndUnitInfoMap().get(it.next());
			
			if(ui.getType() != UnitType.Zerg_Zergling) continue;
			
			if (ui.getType().canAttack()){
				if(ui.getType().isWorker()) continue;
				System.out.println("["+ UnitAndUnitInfoMapSize + "]" + ui.getLastPosition() + ui.getUnitID() + " " + ui.getType() + " " + ui.getDistanceFromSelfMainBase() + " " + ui.getDistanceFromEnemyMainBase());
			}
		}
		System.out.println();
	}
</pre>