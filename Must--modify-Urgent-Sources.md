### KCTechTreeUp.java
> && 조건으로 변경
> (myPlayer.completedUnitCount(UnitType.Zerg_Lair) == 0 || myPlayer.incompleteUnitCount(UnitType.Zerg_Lair) == 0)

### handleGasWorkers()

> 제거 : for (Unit changeMineralWorker : MyBotModule.Broodwar.self().getUnits()){

> if(selfMinerals <= 100 && selfGas > 500) 이면, 미네랄을 캘 수 있도록 상태 변경