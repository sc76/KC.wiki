## <i class="icon-file"></i> StrategyManager.java 

##### `if(closesAttackUnitFromEnemyMainBase != null && unit.getDistance(enemyMainBaseLocation.getPoint()) > 1300){`

##### controlCombatUnitType1
`
			if(combatState == CombatState.attackStarted){
				// sc76.choi 가장 가까운 공격 유닛(히드라)의 위치를 찾아 오버로드가 따라가게 한다.	
				if(closesAttackUnitFromEnemyMainBase != null 
						&& unit.getDistance(new Position(2000, 2000)) > 900){
					targetPosition = enemyMainBaseLocation.getPosition();
				}else{
					targetPosition = closesAttackUnitFromEnemyMainBase.getPosition();
				}
`

##### `				// sc76.choi 방어 모드시에 만약 성큰이 지어졌다면 그쪽으로 이동한다. 방어에 약간의 우세한 전략 
				// sc76.choi 앞마당으로 부터 가장 가까운 성큰이기 때문에 좀더 미세한 판단이 필요하다.
				Unit myDefenseBuildingUnit = commandUtil.GetClosestSelfUnitTypeToTarget(UnitType.Zerg_Sunken_Colony, mySecondChokePoint.getCenter());
				if(myDefenseBuildingUnit != null){
					double d1 = myFirstExpansionLocation.getDistance(mySecondChokePoint.getCenter()); // 확장과 center와의 거리
					double d2 = myDefenseBuildingUnit.getDistance(mySecondChokePoint.getCenter()); // 방어 타워와 center화의 거리`
----

## <i class="icon-file"></i> Config.java 

##### `public static int BuildingDefenseTowerSpacing = 0; // sc76.choi 0 -> 3 조정`



--------

### Definition Lists

**Markdown Extra** has a special syntax for definition lists too:

Term 1
Term 2
:   Definition A
:   Definition B

Term 3

:   Definition C

:   Definition D

	> part of definition D