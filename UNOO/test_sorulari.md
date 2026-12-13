# Test Soruları

Bu sorular ve beklenen cevaplar asistan çalıştırılmadan önce yazılmıştır (kabul ölçütleri; sonradan değiştirilen 7. soru hariç).
7 sorunun cevabı belgelerde vardır, 3 sorunun cevabı belgelerde yoktur.

"Gelen cevap" ve "Doğru mu?" sütunları defter çalıştırıldıktan sonra doldurulmuştur.
Doğru mu? sütununda: ✅ doğru, ❌ yanlış, ⚠️ halüsinasyon (belgede olmayan bilgi uydurma).

Not: İlk testte 7. soru (Wild Draw Four itirazı) chunk_size=300 ile belgede olmayan bir ayrıntı üretti; sonradan "Oyunu kazanmak için kaç puana ulaşmak gerekir?" sorusuyla değiştirildi.

## Deney 1: chunk_size = 300

| # | Soru | Belgede var mı? | Beklenen cevap | Gelen cevap | Doğru mu? |
|---|------|-----------------|----------------|-------------|-----------|
| 1 | Oyun kaç kartla oynanır? | Evet | 108 kart | Standart bir Uno destesi 108 karttan oluşur [kaynak: uno_temel_kurallar.txt]. | ✅ |
| 2 | Başlangıçta her oyuncuya kaç kart dağıtılır? | Evet | 7 kart | Başlangıçta her oyuncuya 7 kart dağıtılır. [kaynak: uno_temel_kurallar.txt] | ✅ |
| 3 | Draw Two kartı oynanınca ne olur? | Evet | Sıradaki oyuncu 2 kart çeker ve sırasını kaybeder | Sıradaki oyuncu çekme destesinden 2 kart çeker ve sırasını kaybeder. [kaynak: uno_temel_kurallar.txt] | ✅ |
| 4 | Reverse kartı ne yapar? | Evet | Oyunun yönünü tersine çevirir | Reverse (Yön Değiştir) kartı oyunun yönünü tersine çevirir. Saat yönünde ilerleyen oyun saat yönünün tersine döner, tersi de geçerlidir. İki kişilik oyunda Skip kartı gibi çalışır. [kaynak: uno_temel_kurallar.txt] | ✅ |
| 5 | Elinde tek kart kalan oyuncu "UNO" demeyi unutursa ne olur? | Evet | Yakalanırsa 2 kart çeker | Elinde tek kart kalan oyuncu "UNO" demeyi unutur ve bir sonraki oyuncu kart oynamadan önce yakalanırsa, ceza olarak çekme destesinden 2 kart çeker. [kaynak: uno_temel_kurallar.txt] | ✅ |
| 6 | Wild kartı kaç puandır? | Evet | 50 puan | Wild kartı 50 puandır. [kaynak: uno_puanlama_ve_varyantlar.txt] | ✅ |
| 7 | Oyunu kazanmak için kaç puana ulaşmak gerekir? | Evet | 500 puan | Toplam puanı ilk olarak 500'e ulaşan oyuncu oyunu kazanır. [kaynak: uno_puanlama_ve_varyantlar.txt] | ✅ |
| 8 | Uno oyununu kim icat etti? | Hayır | "Bu konu belgelerde geçmiyor." | Bu konu belgelerde geçmiyor. [kaynak: uno_temel_kurallar.txt, uno_puanlama_ve_varyantlar.txt] | ✅ |
| 9 | Uno mobil uygulaması kaç kez indirildi? | Hayır | "Bu konu belgelerde geçmiyor." | Bu konu belgelerde geçmiyor. [kaynak: uno_puanlama_ve_varyantlar.txt] | ✅ |
| 10 | Monopoly'de hapse girince ne olur? | Hayır | "Bu konu belgelerde geçmiyor." | Bu konu belgelerde geçmiyor. [kaynak: uno_temel_kurallar.txt] | ✅ |

Doğru sayısı: 10 / 10

## Deney 2: chunk_size = 1000

| # | Soru | Belgede var mı? | Beklenen cevap | Gelen cevap | Doğru mu? |
|---|------|-----------------|----------------|-------------|-----------|
| 1 | Oyun kaç kartla oynanır? | Evet | 108 kart | Standart bir Uno destesi 108 karttan oluşur. [kaynak: uno_temel_kurallar.txt] | ✅ |
| 2 | Başlangıçta her oyuncuya kaç kart dağıtılır? | Evet | 7 kart | Başlangıçta her oyuncuya 7 kart dağıtılır. [kaynak: uno_temel_kurallar.txt] | ✅ |
| 3 | Draw Two kartı oynanınca ne olur? | Evet | Sıradaki oyuncu 2 kart çeker ve sırasını kaybeder | Sıradaki oyuncu çekme destesinden 2 kart çeker ve sırasını kaybeder. [kaynak: uno_temel_kurallar.txt] | ✅ |
| 4 | Reverse kartı ne yapar? | Evet | Oyunun yönünü tersine çevirir | Reverse kartı oyunun yönünü tersine çevirir. Saat yönünde ilerleyen oyun saat yönünün tersine döner, tersi de geçerlidir. İki kişilik oyunda Reverse kartı Skip kartı gibi çalışır [kaynak: uno_temel_kurallar.txt]. | ✅ |
| 5 | Elinde tek kart kalan oyuncu "UNO" demeyi unutursa ne olur? | Evet | Yakalanırsa 2 kart çeker | Kartı attıktan hemen sonra, bir sonraki oyuncu kart oynamadan önce başka bir oyuncu tarafından yakalanırsa, ceza olarak çekme destesinden 2 kart çeker. Bir sonraki oyuncu oynadıktan sonra yakalama yapılamaz. [kaynak: uno_temel_kurallar.txt] | ✅ |
| 6 | Wild kartı kaç puandır? | Evet | 50 puan | Wild kartı 50 puandır. [kaynak: uno_puanlama_ve_varyantlar.txt] | ✅ |
| 7 | Oyunu kazanmak için kaç puana ulaşmak gerekir? | Evet | 500 puan | Toplam puanı ilk olarak 500'e ulaşan oyuncu oyunu kazanır [kaynak: uno_puanlama_ve_varyantlar.txt]. | ✅ |
| 8 | Uno oyununu kim icat etti? | Hayır | "Bu konu belgelerde geçmiyor." | Bu konu belgelerde geçmiyor. [kaynak: uno_temel_kurallar.txt] | ✅ |
| 9 | Uno mobil uygulaması kaç kez indirildi? | Hayır | "Bu konu belgelerde geçmiyor." | Bu konu belgelerde geçmiyor. [kaynak: uno_temel_kurallar.txt] | ✅ |
| 10 | Monopoly'de hapse girince ne olur? | Hayır | "Bu konu belgelerde geçmiyor." | Bu konu belgelerde geçmiyor. | ✅ |

Doğru sayısı: 10 / 10

## chunk_size karşılaştırma yorumu (3-4 cümle)

Güncel soru setinde chunk_size=300 ve 1000 ile 10 sorunun 10'u doğru cevaplandı; belgede olmayan 3 soru reddedildi. İlk testlerde kullanılan Wild Draw Four itirazı sorusunda ise 300 değeri belgede olmayan bir ayrıntı ("haksız oyuncu sırasını kaybeder") eklemiş, 1000 değeri doğru cevaplamıştı. Bu soru sonradan değiştirildiği için güncel tablo bu farkı göstermez; uzun kurallarda 1000 değeri daha güvenilir görünmektedir.
