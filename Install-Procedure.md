# Core Install Actions 
## These are run on _all_ installs
1. clock : remove fake clock
2. clock : set the timezone
3. clock : install ntp
4. clock : Ensure NTP is running and enabled
5. packages : install package python3-*
6. packages : install package ftp
7. packages : install pip package pyephem
8. weewx : add weewx user
9. weewx : download weewx binary
10. weewx : expand archive 
11. weewx : build
12.  weewx : install
13. weewx : create/overwrite config file from template
14. weewx : ensure there is an extensions directory in the weewx home
15. weewx : set owner on weewx home directory
16. weewx : create init.d startup script
17. weewx : set permissions on init.d startup script
18. weewx : configure init.d startup script
19. weewx : modify sudoers file to allow weewx to stop/start service