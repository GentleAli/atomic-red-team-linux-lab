Atomic Red Team: Linux Adversary Emulation Lab

Adversary emulation and detection validation lab using atomic-operator on Linux Mint to test SIEM detection rules against MITRE ATT&CK techniques.

Executed Techniques

• T1087.001 (Account Discovery: Local Account): Enumerates local user accounts from /etc/passwd and removes temporary output files during cleanup.

• T1110.001 (Brute Force: Password Guessing): Simulates automated failed SSH login attempts against localhost to verify log ingestion and firewall blocking on SENTINEL-X Mini-SIEM.

Execution Proof

• atomic-red-team-linux-lab/execution.png

Usage


atomic-operator run --techniques T1087.001 --atomics-path ./atomics

atomic-operator run --techniques T1110.001 --atomics-path ./atomics

atomic-operator run --techniques T1087.001 T1110.001 --atomics-path ./atomics --cleanup
