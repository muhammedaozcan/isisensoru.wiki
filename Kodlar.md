![kütüphaneler](https://github.com/muhammedaozcan/isisensoru/blob/main/kod%20görseli/kütüphaneler.PNG)


Gerekli kütüphaneler tanımlanmıştır.

![Değişkenler](https://github.com/muhammedaozcan/isisensoru/blob/main/kod%20görseli/değişkenler.PNG)


Kullanılacak gerekli değişkenler ve başlangıç değerleri tanımlanmıştır. agadi ve agpass değişkeni kullanılan modemin wi-fi ağı adı ve şifresidir. TS_IP değişkeni thingspeak IP adresini içeren değişkendir. Diğerler değişkenler ise sıcaklık sensörü ile ilgili değişkenlerdir.

![Bacak tanımlaması](https://github.com/muhammedaozcan/isisensoru/blob/main/kod%20görseli/bacak%20tanımlaması.PNG)


ESP ve LCD'nin bağlı olduğu pinler tanımlanmıştır.

![](https://github.com/muhammedaozcan/isisensoru/blob/main/kod%20görseli/ağ%20tanımı%20ve%20client%20modu.PNG)


Gerekli Baud rate ayarları yapılmıştır. ESP client moduna ayarlanmıştır. Ardından ESP'nin Wi-Fi'e bağlanması için gerekli ayarlar yapılmıştır. Eğer ESP aygıtında sorun varsa ESP bulunamıyor hatası verecek.



![](https://github.com/muhammedaozcan/isisensoru/blob/main/kod%20görseli/analog%20dijital%20ve%20IP.PNG)


Lm35'^den gelen analog verinin sıcaklık karşılığı için gerekli tanımlamalar yapılmıştır. Ardından Thingspeak IP ve portu ESP'ye iletilmiştir.


![](https://github.com/muhammedaozcan/isisensoru/blob/main/kod%20görseli/API%20kodu.PNG)


Thingspeak bulutuna bağlanmak ve yazım yapmak için gerekli gerekli API kodu ve iletilecek bilgi tanımlanmıştır.


![](https://github.com/muhammedaozcan/isisensoru/blob/main/kod%20görseli/son%20sayfa.PNG)


Eğer ESP bağlantısında herhangi bir sorun yoksa, Sıcaklık bilgisi gönderilecektir LCD'de sıcaklık bilgisi gösterilmesi için gerekli ayarlar yapılmıştır, seri porttan sıcaklık bilgisi ve gönderim durumunu görmek için gerekli ayarlamalar yapılmıştır.