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

Buat sebuah fungsi pada script confirm.sh yang memberikan konfirmasi jawaban Yes, 
No atau Continue. Jika jawaban Yes, maka beri nilai balik 0, No = 1 dan Continue =

<img width="1280" height="796" alt="image" src="https://github.com/user-attachments/assets/f3022e9c-cbe5-4f1d-85bf-d9713a62ab10" />

<img width="1280" height="796" alt="image" src="https://github.com/user-attachments/assets/98b3774c-c367-4211-9292-746a40f94f9c" />

<img width="1280" height="796" alt="image" src="https://github.com/user-attachments/assets/3d7b8846-55b3-48b9-88ff-558e9e9d1ab7" />


2. Modifikasi kerangka program berikut untuk memenuhi permintaan tersebut.  
#!/bin/sh   
# Confirm whether we really want to run this service 
confirm() { 
local YES=”Y”    
local NO=”N”    
local CONT=”C”   
while :   
do   
echo –n “(Y)es/(N)o/(C)ontinue? {Y] “   
read answer   
answer=`echo “$answer” | tr ‘[a-z]’ ‘[A-Z]’` if [ 
“$answer” = “” –0 “$answer” = $YES ]   
then   
return 0 
elif …. 
Then 
return 2 
elif 
then 
return 1 
fi 
done 
} 
Test fungsi diatas dengan program berikut : 
$nano testp.sh 
confirm.sh 
confirm   
if [ $? –eq 0 ]  
then   
echo “Jawaban YES OK” elif [ $? =eq 1 ]   
then   
echo “Jawaban NO” 
else 
echo “Jawaban CONTINUE”  
fi 
Perhatikan baris pertama, adalah loading dari fungsi confirm yang terdapat di script 
confirm.sh. Setelah eksekusi script tersebut, maka fungsi confirm dapat digunakan.  

<img width="1280" height="796" alt="image" src="https://github.com/user-attachments/assets/29f5508a-be8d-4d93-9eb6-c10a7b1b4050" />


<img width="1280" height="796" alt="image" src="https://github.com/user-attachments/assets/bde7bf80-bd37-4ae8-a86b-55aa34f8f482" />




