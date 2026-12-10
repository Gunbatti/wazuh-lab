Bu bölümde Windows ortamında gerçekleştirilen güvenlik testleri ve Wazuh'un ürettiği alarmlar incelenecektir.
## BAŞARISIZ OTURUM AÇMA DENEMESİ
### TESTİN AMACI: 
Windows sistemlerde başarısız girişleri tespit etmek.
### UYGULAMA:
Hatalı kullanıcı bilgileri kullanılarak başarısız oturum açma denemeleri yapıldı.
### SONUÇ:
Wazuh Dashboard üzerinden Event ID 4625 ile ilgili güvenlik alarmı gözlemlendi.

<img width="1852" height="50" alt="01" src="https://github.com/user-attachments/assets/770eae3e-2dd2-46d6-a62f-e3530c4f4129" />

## ÇOK SAYIDA BAŞARISIZ OTURUM AÇMA DENEMESİ
### TESTİN AMACI:
Aynı kaynak IP adresinden kısa bir zaman aralığında gerçekleştirilen çok sayıda başarısız oturum açma denemesinin tespit edilmesi.
### UYGULAMA:
Çok sayıda başarısız oturum açma denemesini tespit etmek amacıyla Wazuh üzerinde custom rule oluşturuldu. if_matched_sid parametresi ile Wazuh'un 60122 kuralı kullanıldı ayrıca frequency ve timeframe kullanılarak belirlenen süre içerisinde belirli sayıda başarısız giriş yapılması durumunda alarm oluşması sağlandı. 
Windows ortamında aynı kaynak IP adresinden art arda başarısız oturum açma denemeleri yapıldı ve oluşan güvenlik olayları Wazuh Agent aracılığı ile Wazuh Manager'e iletildi ve Wazuh Dashboard üzerinden incelendi.
!!! Test ortamı olduğu için alarmın daha kolay tetiklenebilmesi için frequency değeri düşük tutulmuştur.
### SONUÇ:
Test sonucunda ilk iki başarısız oturum açma denemesinde Wazuh'un 60122 numaralı kuralı tetiklendi. Üçüncü başarısız girişte ise belirlenen frequency koşuluğu sağlandığı için custom rule tetiklendi ve alarm dashboard üzerinde görüntülendi.

<img width="957" height="226" alt="brutexml" src="https://github.com/user-attachments/assets/a7d9e380-1dfd-4e3c-87b2-636b192db9aa" />

!!! same_source_ip eklendiğinde özel kural tetiklenmemiştir. Wazuh kayıtlarında IP adresi data.win.eventdata.ipAddress ve 127.0.0.1 olarak görüldü. Bu nedenle IP kontrolü için farklı yöntem kullanılmıştır.


<img width="1845" height="165" alt="1" src="https://github.com/user-attachments/assets/a1628f59-c26b-4a99-ab58-9390ba95bc31" />
<img width="402" height="35" alt="2" src="https://github.com/user-attachments/assets/2ab274f0-14c0-4812-950f-0f8edc0fab42" />
<img width="452" height="40" alt="3" src="https://github.com/user-attachments/assets/3ab0988c-f0c6-4236-8eee-85e5f9d7ac96" />
<img width="476" height="117" alt="4" src="https://github.com/user-attachments/assets/21e34c4c-29f4-4e55-a2e1-4597d7d11715" />
<img width="800" height="225" alt="5" src="https://github.com/user-attachments/assets/1a394085-e066-49f8-aa70-3ff9d2f933bb" />

## FIM (FILE INTEGRITY MONITORING)
### TESTİN AMACI:
Bu testin amacı, Wazuh FIM(File Integrity Monitoring) özelliğinin izlenen dosyalarda meydana gelen değişiklikleri tespit etmek.
### UYGULAMA:
Wazuh Agent'in ossec.conf yapılandırma dosyasına FIM ayarı eklendi. ossec.conf dosyasına "<directories realtime="yes" report_changes="yes">C:\SOC-lab</directories>"satırı eklendi. Bu satır <syscheck> </syscheck> etiketleri arasında olmalıdır. Bu ayar sayesinde belirlenen dosya ve klasörlerin izlenmesi sağlandı. İzlenen dosya üzerinde yapılan değişikliklerin Dashboard üzerinden görüntülenmesi sağlandı. Wazuh' un 550 numaralı kuralı referans alınarak yazılan kural ve yazılmayınca oluşan sonuç karşılaştırıldı.
### SONUÇ:
if_sid etiketi eklenince ilk olarak 550 numaralı standart Wazuh kuralı referans alındı ve ardından koşulları sağlayan 100102 numaralı özel kural tetiklendi. if_sid satırı kaldırılınca yalnızca 550 numaralı kural tetiklendi, özel kural devreye girmedi. Buna rağmen FIM özelliği dosya değişikliklerini algılamaya devam etti ve standart alarm oluşturdu. Bu test sonucunda, özel kuralın belirli dosyaya yönelik alarm üretmesini sağladığı, standart FIM kuralının ise genel dosya değişikliklerini algılamaya devam ettiği görüldü.


<img width="920" height="333" alt="6" src="https://github.com/user-attachments/assets/2ea37df9-e59e-42c4-8738-4325877f9960" />
<img width="1828" height="75" alt="7" src="https://github.com/user-attachments/assets/de775869-a2cc-4c34-8285-e2e2cc38bd2d" />
<img width="727" height="736" alt="8" src="https://github.com/user-attachments/assets/45979b5a-2bd4-400c-baeb-5d2a801b3890" />
<img width="1840" height="63" alt="9" src="https://github.com/user-attachments/assets/e7b7bace-0f2f-4b5d-8d17-b650df0402ac" />


## YENİ SERVİS OLUŞTURULMASI

### TESTİN AMACI: 
Windows sisteminde yeni bir servis oluşturulduğunda Wazuh'un bu işlemi algılayıp algılamadığını kontrol etmek. 
### UYGULAMA:
Windows üzerinde SOC-Lab-Service adında test amaçlı bir servis oluşturuldu. Wazuh'un mevcut 61138 numaralı kuralı kullanıldı.  
### SONUÇ: 
Yeni bir servis oluşturulduğunda Wazuh tarafından event ID 7045 olayı algılandı ve custom rule tetiklenerek 8 seviyesinde alarm üretildi. Ayrıca olay MITRE ATT&CK T1543.003 tekniği ile eşleştirildi. (Create or Modify System Process: Windows Service) (Persistance)



<img width="1852" height="50" alt="10" src="https://github.com/user-attachments/assets/3e0dfd93-9bf1-4bf4-a9ac-6a5d58b13dd2" />
<img width="751" height="373" alt="11" src="https://github.com/user-attachments/assets/914cfca3-4f3d-435a-8a78-a5828d6934a5" />
<img width="572" height="258" alt="13" src="https://github.com/user-attachments/assets/d6954f56-d8b5-4b8a-99e8-54d6ecb04997" />





