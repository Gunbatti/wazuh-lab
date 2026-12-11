Base64 formatında kodlanmış Powershell komutu Sysmon olmadan çalıştırılarak Wazuh üzerindeki alarm durumu kontrol edildi. Ancak bu komut ile ilgili bir alarm oluşmadı.Bunun üzerine Sysmon kuruldu ve test tekrarlandı.

## Base64 formatında kodlanmış PowerShell komutlarının çalıştırılması
### TESTİN AMACI:
Base64 formatında kodlanmış PowerShell komutlarının Sysmon ve Wazuh aracılığıyla tespit edilip edilemediğini gözlemlemek.
### UYGULANMASI:
ossec.conf dosyasına Sysmon'u izlemek için gerekli ekleme yapıldı. Bu sayede Wazuh Agent, Sysmon'un Operational kanalındaki olayları toplayarak Wazuh Manager'a iletir.
Base64 formatında kodlanmış zararsız bir PowerShell komutu çalıştırıldı.
### SONUÇ:
Test sonucunda Wazuh üzerinde 92057 numaralı kural tetiklenmiş ve 12 seviyesinde alarm üretilmiştir. Böylece Base64 formatında kodlanmış Powershell komutunun Sysmon 
aracılığı ile izlenebildiği ve Wazuh tarafından tespit edildiği görülmüştür.


<img width="1845" height="32" alt="18" src="https://github.com/user-attachments/assets/b5230cf6-f55c-4ffc-81ae-f8b389847978" />


<img width="898" height="82" alt="15" src="https://github.com/user-attachments/assets/110eb34c-066f-49d4-84eb-5bbb9af460a9" />
<img width="892" height="173" alt="16" src="https://github.com/user-attachments/assets/9ed51e7e-ef4e-4e47-bdb2-bfb31ea7fe1d" />
<img width="885" height="368" alt="17" src="https://github.com/user-attachments/assets/aca1d03e-d205-47a6-83d8-1c3954950b65" />





