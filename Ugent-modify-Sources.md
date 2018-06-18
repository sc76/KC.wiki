> WorkerManager.java


.				// 미네랄*3이 가스보다 많고 현재 미네랄이 200 이상이 있으면 가스를 계속 캔다.
				if(selfMinerals*3 >= selfGas || selfMinerals >= 200){
					// get the number of workers currently assigned to it
					int numAssigned = workerData.getNumAssignedWorkers(unit);
	
					// if it's less than we want it to be, fill 'er up
					// 단점 : 미네랄 일꾼은 적은데 가스 일꾼은 무조건 3~4명인 경우 발생.
					for (int i = 0; i<(Config.WorkersPerRefinery - numAssigned); ++i){
						Unit gasWorker = chooseGasWorkerFromMineralWorkers(unit);
						if (gasWorker != null){
							workerData.setWorkerJob(gasWorker, WorkerData.WorkerJob.Gas, unit);
						}
					}
				}
				// sc76.choi 가스 일꾼을 Idle 상태로 만들어 준다., 단 가스가 400 이하이면 가스를 계속 캔다.
				// sc76.choi 하지만, Lair 이후 테크이면, 가스가 많이 필요하다
				else{
					if(selfGas <= 400) return;
					
					for (Unit changeMineralWorker : MyBotModule.Broodwar.self().getUnits()){
						if(workerData.getWorkerJob(changeMineralWorker) == WorkerData.WorkerJob.Gas){
							setIdleWorker(changeMineralWorker);
						}
					}
				}