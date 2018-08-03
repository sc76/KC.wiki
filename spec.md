seqBuildOrderStep = 20;  
				strBuildOrderStep = "T 20";  
				buildOrderArrayOfMyCombatUnitType = new int[]{3, 1, 3, 2, 3, 1, 2, 3, 1, 2, 3, 3}; 	// 저글링 히드라 히드라 럴커 뮤탈 뮤탈  


	public static int necessaryNumberOfCombatUnitType1AgainstTerran = 8; // 저글링  


								if(unit.getDistance(DEFENCE_POSITION) > Config.TILE_SIZE*5){
									commandUtil.move(unit, DEFENCE_POSITION);
								}else{
									commandUtil.attackMove(unit, DEFENCE_POSITION);
								}    

  