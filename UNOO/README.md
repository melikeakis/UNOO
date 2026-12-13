# Uno Kural Asistanı: Belge Tabanlı Soru-Cevap (RAG)

Kapadokya Üniversitesi, Mikroyeterlilik, MYE104 Yapay Zekâ Destekli Modern Yazılım Geliştirme, Ödev 3.

Uno kart oyununun kurallarını anlatan belgelerden cevap veren bir RAG (Retrieval-Augmented Generation) asistanıdır. Asistan yalnızca belgelere dayanarak cevap verir; belgede olmayan sorulara "Bu konu belgelerde geçmiyor." der.

## Nasıl çalışır?
1. `belgeler/` içindeki metinler `chunk_size` uzunluğunda parçalara bölünür.
2. Her parça Gemini embedding modeliyle vektöre çevrilir ve FAISS indeksine eklenir.
3. Kullanıcının sorusuna en yakın parçalar bulunur.
4. Bu parçalar sistem talimatıyla birlikte Gemini modeline verilir ve kaynak belirtilerek cevap üretilir.
5. Gradio arayüzü soru-cevap için kullanılır.

## Kullanılan araçlar
Google Colab, Gemini API, FAISS, Gradio.

## Klasör yapısı
```
asistan.ipynb      Çalıştırılmış defter
belgeler/          Kullanılan belgeler
test_sorulari.md   10 test sorusu ve chunk_size karşılaştırması
prompts.md         Sistem talimatı, promptlar, hatalar ve çözümleri
screenshots/       Arayüz, belgede olan ve olmayan soru görüntüleri
README.md          Bu dosya
```

## Çalıştırma
1. `asistan.ipynb` dosyasını Google Colab'da açın.
2. [aistudio.google.com](https://aistudio.google.com) adresinden Gemini API anahtarı alın.
3. Çalışma zamanı → Tümünü çalıştır deyin. Anahtar istendiğinde yalnızca getpass kutusuna yapıştırın.
4. İstendiğinde `belgeler/` içindeki iki `.txt` dosyasını yükleyin.

API anahtarı deftere, bu repoya veya ekran görüntülerine yazılmamıştır.

## Belge kaynakları ve lisans
- `belgeler/uno_temel_kurallar.txt` ve `belgeler/uno_puanlama_ve_varyantlar.txt`: Uno oyununun herkese açık kurallarından yola çıkılarak **yapay zekâ desteğiyle hazırlayıp gözden geçirdiğim özetlerdir**. Resmî kural kitapçığından birebir alıntı yoktur. Kural kaynağı: Uno'nun resmî kural kitapçığı (Mattel). Uno, Mattel'in ticari markasıdır; bu proje ticari amaç taşımaz, yalnızca ödev amaçlıdır.
- Özet belgeler bu depo kapsamında ödev amaçlı paylaşılmıştır; ayrı bir açık lisans uygulanmamıştır.
- Belgelerde kişisel veri bulunmaz (KVKK).

## Yapay zekâ kullanım beyanı
- Proje fikri, konu seçimi ve teslim sorumluluğu bana aittir.
- Belge taslakları, test soruları, defter iskeleti ve README taslağı Claude (Anthropic) yapay zekâ asistanıyla birlikte hazırlanmış; ben gözden geçirip düzenledim. Ben belgeleri okuyup düzelttim, soruları ve beklenen cevapları kontrol ettim, defteri Colab'da kendi API anahtarımla çalıştırdım, modeli ve hata çözümlerini (model değişikliği, kota beklemesi) kendim uyguladım ve sonuçları tabloya işledim.
- Asistanın cevapları Gemini API ile üretilir.
- Testler defterde çalıştırılmış ve sonuçları `test_sorulari.md` dosyasına işlenmiştir.

## Test sonuçları özeti
| chunk_size | Doğru cevap | Belgede olmayan soruların reddi |
|------------|-------------|--------------------------------|
| 300 | 10 / 10 | 3 / 3 |
| 1000 | 10 / 10 | 3 / 3 |

Güncel soru setinde chunk_size=300 ve 1000 ile 10 sorunun 10'u doğru cevaplandı; belgede olmayan 3 soru reddedildi. İlk testlerde kullanılan Wild Draw Four itirazı sorusunda ise 300 değeri belgede olmayan bir ayrıntı ("haksız oyuncu sırasını kaybeder") eklemiş, 1000 değeri doğru cevaplamıştı. Bu soru sonradan değiştirildiği için güncel tablo bu farkı göstermez; uzun kurallarda 1000 değeri daha güvenilir görünmektedir. Ayrıntılı tablo ve yorum için `test_sorulari.md` dosyasına bakın.

## Teslim bağlantıları
- GitHub: (repo linki)
- Colab (Görüntüleyici): (Colab paylaşım linki)
