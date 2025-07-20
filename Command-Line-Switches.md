### ExtendedSettings


Command|Switch|Default|Values|Notes
:---|:---|:---|:---|:---
RegisterFormats|-rf|
Restart|-restart|False
WaitPid|-waitpid|0
DisableAutoTuneSystem|-dats|False
DisableFoldersView|-dfv|False
QueryCacheMode|-qcm|InstantUpdate|`Disabled`, `InstantUpdate` or `DelayedUpdate`
DoNotLoadQueryCaches|-dnlqc|False
DisableBackgroundQueryCacheUpdate|-dbqcu|True
SystemToolBars|-stb|False
ForceTanColorSchema|-ftcs|False
ShowScriptConsole|-ssc|False
DisableScriptOptimization|-dso|False
ShowContextHelpKey|-schk|False
DataSource|-ds| 
DatabaseBackgroundSaving|-dbs|600
LoadDatabaseInForeground|-ldif|False
AlternateConfig|-ac| 
Language|-l| 
DatabasePath|-db| 
CachePath|-cp| 
LimitMemory|-lm| 
ConsolidateDatabase|-cdb|||Seems unused
ImportList|-il| 
InstallPlugin|-ip| 
Workspace|-ws| 
Page|-p|0
DisableHardware|-hwd| 
ForceHardware|-hwf| 
DisableMipMapping|-hwdmm| 
DisableBroadcast|-dbr| 
InternetServerPort|-isp| 
PrivateServerPort|-psp| 
OwnRemoteConnect|-orc|||Enable connecting to own remote library
AllowCopyListFolders|-aclf|False
UseLocalSettings|-local|False||Portable Mode
StartHidden|-hidden|False||Will force the splash screen & minimize to tray regardless of settings upon startup
LegacyStackSorting|-lss|False|

### TextureManagerSettings

Command|Switch|Default
:---|:---|:---
MaxTextureMemoryMB|-hwmtm|128, Max: 1024, AutotuneMax: 256
MaxTextureCount|-hwmtc|1024, Max: 1024
MaxTextureTileSizeArbitrary|-hwmttsa|16192
MaxTextureTileSizeSquare|-hwmttss|512
MinTextureTileSize|-hwmtts|16
TextureManagerOptions|-hwo|Default

### EngineConfiguration

Command|Switch|Default
:---|:---|:---
DisableNTFS|-ntfs|False