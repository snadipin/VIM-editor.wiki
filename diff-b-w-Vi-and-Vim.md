vi: unix/linux/aix

vim : windows/omega/all flavours of unix

location :

[root@shilpakavirayani3 ~]# which vi
/bin/vi
[root@shilpakavirayani3 ~]# which vim
/bin/vim
[root@shilpakavirayani3 ~]# ls -lrt /bin/vi*
-rwxr-xr-x. 1 root root     211 Sep 23  2016 /bin/virtualenv
-rwxr-xr-x. 1 root root    2084 Aug  2  2017 /bin/vimtutor
-rwxr-xr-x. 1 root root 2289640 Aug  2  2017 /bin/vim
-rwxr-xr-x. 1 root root  910136 Aug  2  2017 /bin/vi
lrwxrwxrwx. 1 root root       2 Sep 16 21:39 /bin/view -> vi
lrwxrwxrwx. 1 root root       3 Sep 16 21:43 /bin/vimdiff -> vim
[root@shilpakavirayani3 ~]# 


vim is a super set of vi

vim has mutlilevel undo and redo , ie ; we can undo last four actions in command mode but in vi only one last action.

vim has bluit in vimdiff


***********best site ************ (all plugins for download) https://vimawesome.com/ 

we can edit files remotely using ssh with vim rather than editing with terminal




