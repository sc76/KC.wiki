## 세계 랭킹 bot
> https://www.cs.mun.ca/~dchurchill/starcraftaicomp/2017/bots/  

## 테란 대비
> zergling 6마리 적진 앞마당 burrow
> 긴급 럴커 urgent 생산 로직 추가

## 공격시점 판단에 고급 유닛 추가

```
				// 저글링 + 히드라
				if(myCombatUnitType1List.size() >= necessaryNumberOfCombatUnitType1
					&& myCombatUnitType2List.size() >= necessaryNumberOfCombatUnitType2){
					isNecessaryNumberOfCombatUnitType = true;
				}
				// 히드라				
				else if(myCombatUnitType2List.size() >= necessaryNumberOfCombatUnitType2){
					isNecessaryNumberOfCombatUnitType = true;
				}
				// 저글링 + 럴커				
				else if(myCombatUnitType1List.size() >= necessaryNumberOfDefenceUnitType1
						&& myCombatUnitType3List.size() >= necessaryNumberOfCombatUnitType3){
					isNecessaryNumberOfCombatUnitType = true;
				}
```


## 긴급 방어 지역 체크
> 본진에 가까이 적이 체크 되면 긴급 방어 지역 설정

## 공격이 4회 이상 실패이고, 적의 거주가 따로 있으면 그쪽을 먼저 친다.

### 멀리 나간 일꾼 데리고 들어오자!

### nextTargetIndexOfBuildOrderArray 가 lock이 걸린다.
> 예를 들면, 럴커를 만들시점인데, 히드라가 하나도 없으면 lock이 걸린다.

### 초기 이니셜 빌드가 끝나기 전에 앞마당 공격 당하면 lock이 걸린다.
제일 상위의 item이 ture 값이면 해소를 해줘야 한다.

### (완료)방어시 와리가리 금지  

### 첫 확장이 파괴되었을 때 다시 지을 수 있어야 한다.  

### 저그일때, 최소 방어 숫자 조정  

### 저글링 radius tile*2로 수정  

### numberOfMyCombatUnitTrainingBuilding은 기본 3 이고, starting poing 하나씩 확장할 때마다, +2 증가한다.

### 초반 일꾼도 정찰 가자

### 6 드론, 원 서치 러쉬이면, 2:50초에 본진 도달한다. 어떻게 막을것인가?

### 테란일 경우, hatchery의 burrow 기능을 활용해 보자

### commandMyCombatUnitToEliminate 에서 오버로드 등 special unit을 움직이게 해야한다.

### 골목 choke point에서는 빠르게 move할수 있어야 한다.

### 기본 건물이 부서졌을 경우 다시 건설을 해야한다.
> 스프링 풀, 히드라 덴, 본진, 앞마당 가스 등등..(initial build에서 세웠던 건물들...)

### 해처리가 많으면 건물 때문에 막혀서 잘 못나감 (BuildingResourceDepotSpacing)

### 공격시 체력이 작게 남은 유닛을 먼저 공격 한다.


### 미네랄 일꾼의 가장 가까운 Depot을 찾을 때
> GroundDistance인지 확인해봐야 한다, 아마 AirDistance로 찾는거 같음(Basic Bot에러)


### KCSimulationManager에서 각 구역의 승패를 기록하여 Mode 변경
> 각 false 값을 누적해서 계속 false가 나오면 CombatState를 defence모드로 변경한다.
> 개별 전투에서 모두 패배를 기록하고 있다고 판단한다.

### DEFENCE_POSITION
> DEFENCE_POSITION 로직 작성해야함.
> 글로벌 판단하여, 할당해야 한다.
> 현재는 commandMyCombatUnitToDefense() 서만 갱신하고 있음

### APM 상승 버그
> 저글링 공격 시, targetPosition = closesAttackUnitOfPositionFromEnemyMainBase; 
를 활용하면 APM이 급격히 올라가는 현상이 있다.

> 일단 targetPosition = TARGET_POSITION; 으로 반영

###  테크 및 업그레이드 전략 수립
> 종족에 맞는 테크업 및 업그레이드 전략 수립

> 빠른 울트라 리스트, 드랍 운영 등등..

### 미네랄이 남고 있어도, 해당 상위 큐의 Type이 충족되지 않으면 빌드큐에 넣지 못한다.
> 울트라 갈때, 일부 수정 됨.

> Basic Bot의 버그

### 긴급 - getClosestCanAttackUnitTypeToTarget 수정해야 한다. APM 폭주
> UnitData에서 가장 가까운 히드라를 아예 미리 찾아 놓고, 계속 업데이트 하는 로직으로 변경해야 한다.

### 공격, 방어 상태 정리 예를 들면, 한참 공격 가고 있는데, 앞마당에 적군 특공대 진입
> Combat, Defence 별로 세부 Position이 필요하고,

> Combat, Defence를 서로 전환 하는 로직 보안 필요


###  사거리 정리 
> http://www.todayhumor.co.kr/board/view.php?table=humorbest&no=85755

### handleGasWorkers의 가스 보정 분기 시점
> 레어이상 넘어가면, 가스 보정을 하면 안된다, 가스가 많이 필요하다.

### 가스 채취 드론 리밸런싱이 잘 안됨

### Lair가 가끔 중복 건설된다.
> .

### (완료)isTimeToStartElimination가 true가 되지 못하는 경우가 있다.
> Elimination 시점에 대한 여러가지 check로 빨리 판단할 수 있게 해야 한다.

### 공격 가능 시점은 종족별로 따로 판단한다. 
> 예 저그는 오버로드 속도업이 된 이후 공격간다.

### 초반에 멀티에 해처리가 깨어지면 일꾼 밸랜싱이 안된다.
> 시뮬레이션이 필요

### 어설프게 멀리 있는 유닛 앞마다으로 집결(tile size 20)
> 방어 모드시에는 방어지역에 집결해 있게 해야 한다.

### 적의 메인 베이스를 못찾았을때 를 대비 해야 한다.(모든 기능이 수행 안됨)
> 정찰 가는 일꾼이나, 오버로드가 빠른 저격을 당했을 때 발생한다.
> 정찰 유닛이 파괴 되었을 때, 후속 조치가 필요하다.

### 오버로드 회피
```
for(Region region : BWTA.getRegions()) 
    for(Chokepoint Chokepoint : region.getChokepoints()) 
        List chokes.add(Chokepoint)  
```

### 본진, 앞마당 defence시에 활용
```
for(Unit enemyUnit : MyBotModule.Broodwar.enemy().getUnits()) { tempDistance = unit.getDistance(enemyUnit.getPosition());  
```
```
if (tempDistance < 6 * Config.TILE_SIZE) { nearEnemyUnitPosition = enemyUnit.getPosition(); }  
```

### (완료)정찰 일꾼 복귀 후, 다시 미네럴 일꾼으로 변하지 않는 오류 발생(basic bot 에러)
