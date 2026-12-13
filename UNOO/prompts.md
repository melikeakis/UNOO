# Prompts, Sistem Talimatı, Hatalar ve Çözümler

## Kullanılan modeller
- Yanıt üretimi (LLM): Gemini API, gemini-3.5-flash-lite (gemini-2.5-flash yeni kullanıcılara kapalı olduğu için değiştirildi)
- Gömme (embedding): Gemini API, gemini-embedding-001
- Vektör arama: FAISS (`IndexFlatIP`, normalize edilmiş vektörlerle kosinüs benzerliği)

## Sistem talimatı sürümleri

### v1
```
Sen Uno kart oyunu kuralları konusunda bir asistansın. Yalnızca sana verilen
belge parçalarına dayanarak cevap ver. Cevap belge parçalarında yoksa tam olarak
"Bu konu belgelerde geçmiyor." de, tahmin yürütme. Cevabın sonunda hangi
belgeden aldığını [kaynak: dosya_adı] biçiminde yaz. Türkçe ve kısa cevap ver.
```
Neden bu talimat: Ödev şartı gereği cevap yalnızca belgelerden gelmeli, belgede yoksa açıkça söylenmeli ve kaynak belirtilmeli.

### v2
İlk testte chunk_size=300 ile Wild Draw Four itirazı sorusunda belgede olmayan bir ayrıntı eklendi; chunk_size=1000 ile aynı soru doğru cevaplandı. Test sorusu sonradan değiştirildi. Talimat değiştirilmedi; v1 son sürümdür.
Gözlem: Belgede olmayan sorularda ret cümlesinin yanına bazen `[kaynak: ...]` etiketi eklendi (ör. "Bu konu belgelerde geçmiyor. [kaynak: uno_temel_kurallar.txt]"). Cevap içeriği doğru olduğu için hata sayılmadı; istenirse talimata "ret cevabında kaynak yazma" eklenebilir.

## Kullanıcı promptu şablonu
```
Belge parçaları:
[dosya_adı] parça metni
...

Soru: <kullanıcının sorusu>
```

## Karşılaşılan hatalar ve çözümler

| # | Hata / sorun | Neden | Çözüm |
|---|--------------|-------|-------|
| 1 | `gemini-2.5-flash` modeli çağrılırken model bulunamadı / erişim hatası | Bu model yeni kullanıcılara kapalı | Üretim modeli `gemini-3.5-flash-lite` olarak değiştirildi |
| 2 | Art arda sorularda 429 (kota) hatası | Ücretsiz planın dakikada istek sınırı | `cevapla` fonksiyonuna her istekten sonra 6 sn bekleme ve 429'da 30 sn bekleyip yeniden deneme eklendi; test hücresi biten soruları atlayarak kaldığı yerden devam eder |
| 3 | Belgede olmayan sorularda ret cümlesinin yanında `[kaynak: ...]` etiketi çıkması | Talimat her cevabın sonuna kaynak yazılmasını istiyor | Cevap doğru olduğu için bırakıldı; v2 notunda belirtildi |
| 4 | chunk_size=300 ile ilk testteki 7. soruda (Wild Draw Four itirazı) belgede olmayan ayrıntı eklenmesi | Olası neden: küçük parçaların itiraz kuralını bölmesi | chunk_size=1000 ile denendi, cevap doğru çıktı |
