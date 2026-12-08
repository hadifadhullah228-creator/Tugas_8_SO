# Tugas_8_SO

1. Buatlah program myprog.sh yang memproses parameter $1, nilai parameter harus 
berupa string : 
start  
stop   
status   
restart  
reload   
Bila buka dari string tersebut, maka berikan pesan eror.  Sempurnakan program di 
bawah ini untuk keperluan tersebut   
#!/bin/sh   
# See how we were called   
case “$1” in   
start)   
echo “Ini adalah start”   
;;   
stop)   
echo “Ini adalah stop”   
;;   
*)   
echo $”Usage:$0 {start|stop|restart|reload|status}” 
;; 
esac 
return
