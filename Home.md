Welcome to the NaniteConstructionSystem wiki!

# Configuration

Your configuration file is called Config.xml. Edit this while the server is offline. In the future, commands will be added so hosts and admins can edit these values in-game with **/nanite config [_setting_] [_value_]**

***
**ConstructionEnabled** `Type: bool | Default: true`
* Determines whether construction/repair nanites will be functional at all on the server.
***
**ConstructionMaxStreams** `Type: int | Default: 15`
* Determines a hard cap of blocks repaired/built simultaneously.
***
**ConstructionEfficiency** `Type: float | Default: 0.5`
* Multiplier for how fast nanites build/repair all blocks.
***
**ConstructionPowerPerStream** `Type: int | Default: 26`
* Megawatts of power required per active construction nanite stream.
***
**ConstructionMinTravelTime** `Type: int | Default: 16`
* Minimum time, in seconds, for a construction job to complete. Reduced by speed upgrades.
***
**ConstructionDistanceDivisor** `Type: int | Default: 5`
* Base travel speed of construction nanites. Increased by speed upgrades.
***
**ConstructionNanitesPerUpgrade** `Type: int | Default: 3`
* Amount of simultaneous streams added per construction upgrade installed.
***
**ConstructionNanitesNoUpgrade** `Type: int | Default: 3`
* Amount of simultaneous streams when no upgrades have been installed yet.
***
**item** `Type: int | Default: 26`
* Description
***

  <ConstructionMaxBeaconDistance>300</ConstructionMaxBeaconDistance>
  <ProjectionEnabled>true</ProjectionEnabled>
  <ProjectionMaxStreams>15</ProjectionMaxStreams>
  <ProjectionPowerPerStream>26</ProjectionPowerPerStream>
  <ProjectionMinTravelTime>16</ProjectionMinTravelTime>
  <ProjectionDistanceDivisor>5</ProjectionDistanceDivisor>
  <ProjectionNanitesPerUpgrade>3</ProjectionNanitesPerUpgrade>
  <ProjectionNanitesNoUpgrade>1</ProjectionNanitesNoUpgrade>
  <ProjectionMaxBeaconDistance>300</ProjectionMaxBeaconDistance>
  <CleanupEnabled>true</CleanupEnabled>
  <CleanupMaxStreams>15</CleanupMaxStreams>
  <CleanupCarryVolume>2.5</CleanupCarryVolume>
  <CleanupMaxDistance>500</CleanupMaxDistance>
  <CleanupPowerPerStream>26</CleanupPowerPerStream>
  <CleanupMinTravelTime>14</CleanupMinTravelTime>
  <CleanupDistanceDivisor>15</CleanupDistanceDivisor>
  <CleanupNanitesPerUpgrade>3</CleanupNanitesPerUpgrade>
  <CleanupNanitesNoUpgrade>1</CleanupNanitesNoUpgrade>
  <DeconstructionEnabled>true</DeconstructionEnabled>
  <DeconstructionMaxStreams>15</DeconstructionMaxStreams>
  <DeconstructionMaxDistance>300</DeconstructionMaxDistance>
  <DeconstructionEfficiency>0.5</DeconstructionEfficiency>
  <DeconstructionPowerPerStream>26</DeconstructionPowerPerStream>
  <DeconstructionMinTravelTime>16</DeconstructionMinTravelTime>
  <DeconstructionDistanceDivisor>5</DeconstructionDistanceDivisor>
  <DeconstructionPerformanceFriendly>true</DeconstructionPerformanceFriendly>
  <DeconstructionNanitesPerUpgrade>3</DeconstructionNanitesPerUpgrade>
  <DeconstructionNanitesNoUpgrade>1</DeconstructionNanitesNoUpgrade>
  <MiningEnabled>true</MiningEnabled>
  <MiningMaxStreams>15</MiningMaxStreams>
  <MiningMaxDistance>500</MiningMaxDistance>
  <MiningPowerPerStream>26</MiningPowerPerStream>
  <MiningMinTravelTime>25</MiningMinTravelTime>
  <MiningDistanceDivisor>15</MiningDistanceDivisor>
  <MiningNanitesPerUpgrade>3</MiningNanitesPerUpgrade>
  <MiningNanitesNoUpgrade>1</MiningNanitesNoUpgrade>
  <MiningRadius>0</MiningRadius>
  <MiningDepth>0</MiningDepth>
  <MedicalEnabled>true</MedicalEnabled>
  <MedicalMaxStreams>15</MedicalMaxStreams>
  <MedicalMaxDistance>300</MedicalMaxDistance>
  <MedicalPowerPerStream>26</MedicalPowerPerStream>
  <MedicalMinTravelTime>16</MedicalMinTravelTime>
  <MedicalDistanceDivisor>5</MedicalDistanceDivisor>
  <MedicalNanitesPerUpgrade>3</MedicalNanitesPerUpgrade>
  <MedicalNanitesNoUpgrade>1</MedicalNanitesNoUpgrade>
  <MedicalSecondsPerHealTick>4</MedicalSecondsPerHealTick>
  <MedicalHealthPerHealTick>5</MedicalHealthPerHealTick>
  <AreaBeaconMaxSize>200</AreaBeaconMaxSize>
  <AreaBeaconMinSize>10</AreaBeaconMinSize>
  <SpeedIncreasePerUpgrade>5</SpeedIncreasePerUpgrade>
  <MinTravelTimeReductionPerUpgrade>1</MinTravelTimeReductionPerUpgrade>
  <PowerDecreasePerUpgrade>2</PowerDecreasePerUpgrade>
  <FactoryComponentMultiplier>2</FactoryComponentMultiplier>
  <UpgradeComponentMultiplier>1</UpgradeComponentMultiplier>
  <OreDetectorPowerMultiplicator>1</OreDetectorPowerMultiplicator>
  <DebugLogging>0</DebugLogging>
  <MasterSlaveDistance>300</MasterSlaveDistance>
  <OreDetectorToNaniteFactoryCommunicationDistance>300</OreDetectorToNaniteFactoryCommunicationDistance>
  <OreDetectorRangePerUpgrade>50</OreDetectorRangePerUpgrade>
  <OreDetectorPowerIncreasePerRangeUpgrade>0.125</OreDetectorPowerIncreasePerRangeUpgrade>
  <OreDetectorPowerIncreasePerFilterUpgrade>0.1</OreDetectorPowerIncreasePerFilterUpgrade>
  <OreDetectorPowerPercentIncreasedPerScanningUpgrade>1</OreDetectorPowerPercentIncreasedPerScanningUpgrade>
  <OreDetectorPowerPercentReducedPerEfficiencyUpgrade>0.1</OreDetectorPowerPercentReducedPerEfficiencyUpgrade>
  <AreaBeaconMaxDistanceFromNaniteFacility>300</AreaBeaconMaxDistanceFromNaniteFacility>
  <BlocksScannedPerSecond>100</BlocksScannedPerSecond>
  <MiningTargetsScannedPerSecond>500</MiningTargetsScannedPerSecond>
  <OreDetectorScanningSpeed>10</OreDetectorScanningSpeed>
  <Version>2.0</Version>
