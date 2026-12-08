Bu bölümde Windows ortamında gerçekleştirilen güvenlik testleri ve Wazuh'un ürettiği alarmlar incelenecektir.
## BAŞARISIZ OTURUM AÇMA DENEMESİ
### TESTİN AMACI: 
Windows sistemlerde başarısız girişleri tespit etmek.
### UYGULAMA:
Hatalı kullanıcı bilgileri kullanılarak başarısız oturum açma denemeleri yapıldı.
### SONUÇ:
Wazuh Dashboard üzerinden Event ID 4625 ile ilgili güvenlik alarmı gözlemlendi.

## ÇOK SAYIDA BAŞARISIZ OTURUM AÇMA DENEMESİ
### TESTİN AMACI:
Aynı kaynak IP adresinden kısa bir zaman aralığında gerçekleştirilen çok sayıda başarısız oturum açma denemesinin tespit edilmesi.
### UYGULAMA:
Çok sayıda başarısız oturum açma denemesini tespit etmek amacıyla Wazuh üzerinde custom rule oluşturuldu. if_matched_sid parametresi ile Wazuh'un 60122 kuralı kullanıldı ayrıca frequency ve timeframe kullanılarak belirlenen süre içerisinde belirli sayıda başarısız giriş yapılması durumunda alarm oluşması sağlandı. 
Windows ortamında aynı kaynak IP adresinden art arda başarısız oturum açma denemeleri yapıldı ve oluşan güvenlik olayları Wazuh Agent aracılığı ile Wazuh Manager'e iletildi ve Wazuh Dashboard üzerinden incelendi.
!!! Test ortamı olduğu için alarmın daha kolay tetiklenebilmesi için frequency değeri düşük tutulmuştur.
### SONUÇ:
Test sonucunda ilk iki başarısız oturum açma denemesinde Wazuh'un 60122 numaralı kuralı tetiklendi. Üçüncü başarısız girişte ise belirlenen frequency koşuluğu sağlandığı için custom rule tetiklendi ve alarm dashboard üzerinde görüntülendi.


