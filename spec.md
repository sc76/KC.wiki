				if(commandUtil.IsValidEnemyGroundAttackUnit(unit)){
					
					if(unit.getType().canAttack() == false) continue; // 공격력이 없으면, 메딕.. 
					
					Unit enemyUnit = unit;
					existEnemyAroundWorker = true; // 적군 카운트 증
					
					if(enemyUnit.getType().isWorker()){
						countWorkersToCanAttak = 1;
					}