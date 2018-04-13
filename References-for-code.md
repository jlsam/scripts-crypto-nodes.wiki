### [Bash colors](https://github.com/jlsam/scripts-crypto-nodes/blob/c4bab3df647de71cbd7e199e578bb4bece874adf/Setup-Polis-VPS.sh#L56)
https://misc.flogisoft.com/bash/tip_colors_and_formatting
### [cd to directory before `git clone` as another user](https://github.com/jlsam/scripts-crypto-nodes/blob/c4bab3df647de71cbd7e199e578bb4bece874adf/Setup-Polis-VPS.sh#L178)
https://github.com/gitlabhq/gitlabhq/issues/2264<br>
Without explicitly changing directory beforehand, git clone will try to do something in the original user environment, ending prematurely with a permission denied error.
### [copying files through ssh - scp](https://unix.stackexchange.com/questions/106480/how-to-copy-files-from-one-machine-to-another-using-ssh)
In case you have a script in your local machine and want to quickly send it to a server.
### [here-doc examples](https://github.com/jlsam/scripts-crypto-nodes/blob/c4bab3df647de71cbd7e199e578bb4bece874adf/Setup-Polis-VPS.sh#L177-L186)
https://zaiste.net/posts/a_few_ways_to_execute_commands_remotely_using_ssh/
https://stackoverflow.com/questions/37586811/pass-commands-as-input-to-another-command-su-ssh-sh-etc/37586820#37586820
https://unix.stackexchange.com/questions/220593/multiple-here-documents-in-a-bash-script-to-drop-in-and-out-of-sudo-is-causing-e
https://stackoverflow.com/questions/37586811/pass-commands-as-input-to-another-command-su-ssh-sh-etc/37586820#37586820
### [need for shell command after `sudo -H` in a here-doc to update environment variables](https://github.com/jlsam/scripts-crypto-nodes/blob/c4bab3df647de71cbd7e199e578bb4bece874adf/Setup-Polis-VPS.sh#L177)
https://stackoverflow.com/questions/49733138/why-sudo-h-needs-an-extra-command
### [ping to check if IP address is valid](https://github.com/jlsam/scripts-crypto-nodes/blob/dccd9a7568d14876461f73eb7253f283c38a1c23/SSH-key-setup.sh#L17-L18)
https://stackoverflow.com/questions/6118948/bash-loop-ping-successful
https://github.com/phatblinkie/mn_installer/blob/becceae702b345e025911ade7589de38860f827a/mn_installer.sh#L99-L101
### [send a block of text to a file using `| tee`](https://github.com/jlsam/scripts-crypto-nodes/blob/c4bab3df647de71cbd7e199e578bb4bece874adf/Setup-Polis-VPS.sh#L120-L142)
https://stackoverflow.com/questions/418896/how-to-redirect-output-to-a-file-and-stdout
### [sshd_config edits will change server fingerprint](https://github.com/jlsam/scripts-crypto-nodes/edit/master/README.md#L6-L9) / [also here](https://github.com/jlsam/scripts-crypto-nodes/blob/c4bab3df647de71cbd7e199e578bb4bece874adf/Setup-Polis-VPS.sh#L76-L77)
https://askubuntu.com/questions/76337/where-is-the-ssh-server-fingerprint-generated-stored<br>
Some HostKey /path/to/host/key settings are commented out in /etc/ssh/sshd_config, and those were being used before to generate the fingerprint.
