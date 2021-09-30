Date: 9/30/2021

### Script: test_process.py

Syslog generated:

RP/0/RP0/CPU0:Sep 30 17:42:02.328 UTC: scripting_python3[68954]: %OS-SCRIPT_MGMT-3-ERROR : Script-Sample: CPU utilization is 2, threshold value is 1 
RP/0/RP0/CPU0:Sep 30 17:42:32.768 UTC: scripting_python3[68954]: %OS-SCRIPT_MGMT-3-ERROR : Script-Sample: CPU utilization is 2, threshold value is 1 

### Script: test_cli_config.py

Thu Sep 30 18:07:06.892 UTC
RP/0/RP0/CPU0:ios(config)#aaa authorization exec default group tacacs+ local
RP/0/RP0/CPU0:ios(config)#aaa authorization eventmanager default local
RP/0/RP0/CPU0:ios(config)#aaa authentication login default group tacacs+ local
RP/0/RP0/CPU0:ios(config)#commit
Thu Sep 30 18:07:10.577 UTC
RP/0/RP0/CPU0:ios(config)#end
RP/0/RP0/CPU0:ios#script run test_cli_config.py arguments 'hostname test'
Thu Sep 30 18:07:20.907 UTC
Script run scheduled: test_cli_config.py. Request ID: 1633023726
Script test_cli_config.py (exec) Execution complete: (Req. ID 1633023726) : Return Value: 0 (Executed)
RP/0/RP0/CPU0:test#


