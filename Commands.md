## `AndroidDebugBridge.Initialize(string directory);`
* Returns: **String** (ResponseOK) or (ResponseERR)
* Checks if directory specified contains all required assets, and uses said directory for command executions.
* _Example: AndroidDebugBridge.Initialize(@"C:\adb\"); -> `OK`_

## `AndroidDebugBridge.Adb(string command);`
* Returns: **String** (ResponseCUS) or (ResponseERR)
* Executes `adb.exe` commands.
* _Example: AndroidDebugBridge.Adb("devices"); -> `PL2GXXXXXXXXXXXX             device`_

## `AndroidDebugBridge.Fastboot(string command);`
* Returns: **String** (ResponseCUS) or (ResponseERR)
* Executes `fastboot.exe` commands.
* _Example: AndroidDebugBridge.Fastboot("devices"); -> `PL2GXXXXXXXXXXXX	 fastboot`_

