# Linux Cron Job Persistence Monitoring Report

## 1. Overview

**Project:** Enterprise SOC & SIEM Monitoring Lab  
**SIEM Platform:** Wazuh 4.14.11  
**Endpoint:** Ubuntu Linux VM  
**Detection Category:** Persistence Monitoring  
**Technique:** Cron Job Persistence  
**Test File:** `/etc/cron.d/soc_persistence_test`  
**Status:** Cron execution confirmed; dedicated Wazuh alert not verified.

## 2. Objective

The objective was to simulate a Linux persistence technique by creating a scheduled cron job and monitoring changes to the cron configuration directory.

Cron jobs allow commands to execute automatically at scheduled intervals. Attackers may abuse them to maintain persistence on compromised systems.

## 3. Lab Environment

| Component | Details |
|---|---|
| Wazuh Manager | 192.168.56.1 |
| Ubuntu Agent | 192.168.56.11 |
| Operating System | Ubuntu Linux |
| Cron Configuration | /etc/cron.d/ |
| Test File | soc_persistence_test |
| Output File | /tmp/soc_cron_test.log |
| Monitoring Component | Wazuh Syscheck |

## 4. Persistence Simulation

A test cron configuration file was created:

    /etc/cron.d/soc_persistence_test

The scheduled task was:

    * * * * * root /usr/bin/date >> /tmp/soc_cron_test.log 2>&1

This configuration instructed the system to execute the date command every minute and append its output to a temporary log file.

## 5. Verification

The cron job executed successfully.

Its output was verified using:

    cat /tmp/soc_cron_test.log

The presence of timestamp entries confirmed that the scheduled task was running.

The cron configuration directory was also included in the Wazuh Syscheck monitoring configuration.

## 6. Detection Status

The lab demonstrated:

- Creation of a cron configuration file.
- Execution of a scheduled task.
- Successful writing of timestamp output.
- Configuration of Wazuh monitoring for `/etc/cron.d/`.

A dedicated Wazuh alert specifically identifying the creation of `soc_persistence_test` was not independently confirmed.

## 7. Security Significance

Unauthorized cron jobs may allow attackers to:

- Execute malicious commands repeatedly.
- Maintain access after reboot.
- Run scripts at scheduled intervals.
- Automate unauthorized system activities.

## 8. MITRE ATT&CK Mapping

**T1053.003 – Scheduled Task/Job: Cron**

This technique describes abuse of cron jobs for scheduled execution and persistence on Linux systems.

The test simulated the technique in a controlled environment.

## 9. Evidence

Suggested screenshot location:

    screenshots/Cron Job Persistence/

Recommended screenshots:

1. Cron configuration file.
2. Cron job contents.
3. Output showing successful scheduled execution.
4. Wazuh alert, if subsequently confirmed.

## 10. Conclusion

The lab successfully simulated Linux cron-based scheduled execution.

The scheduled task ran and generated timestamp output. Wazuh monitoring was configured for the cron directory, but a dedicated persistence detection alert remains unverified.

**Result:** Cron-based persistence simulation successfully demonstrated; dedicated Wazuh alert validation pending.
