### General guides
https://blockoperations.com/build-zencash-secure-node-part-1-prepare-vps/
### /etc/ssh/sshd_config edits
https://www.cyberciti.biz/tips/linux-unix-bsd-openssh-server-best-practices.html
### [sshd_config edits will change server fingerprint](https://github.com/jlsam/scripts-crypto-nodes/edit/master/README.md#L6-L9) / [also here](https://github.com/jlsam/scripts-crypto-nodes/blob/c4bab3df647de71cbd7e199e578bb4bece874adf/Setup-Polis-VPS.sh#L76-L77)
https://askubuntu.com/questions/76337/where-is-the-ssh-server-fingerprint-generated-stored<br>
Some HostKey /path/to/host/key settings are commented out in /etc/ssh/sshd_config, and those were being used before to generate the fingerprint.