# Sürüm Notları

## 0.8.20 (31 Aralık 2026)

**Yeni: Simya sekmesi (oto + basma)**

- Çantadan eşyayı ve hedef +'yı seç. Elixir'i, eşyanın derecesindeki Lucky Powder'ı ve taşları bot kendisi bulup koyar.
- +5'ten sonra Immortal, Astral ve Steady basılır. Her biri 6'ya kadar doldurulur, bitince yeniden tamamlanır. Taş ya da powder kalmazsa korumasız basmaz, durur.
- İstersen STR, INT, HP, MP, dayanıklılık gibi mavi özellikleri de en yüksek değere kadar basar.
- Malzeme bitince, depocunun yanındaysan depodan alır.
- Elixir sınırı ve "+ düşerse dur" seçenekleri var. Nadir eşyada başlamadan sorar, takılı eşyaya dokunmaz.
- Karakter şehirde ve bot durmuş olmalı. Elle bastıkların da Seyir'e yazılır.

**Eşya listesi**

- 3.000 sınırı kalktı: bütün eşyalar listelenir, Ctrl+A hepsini seçer, verilen harf hepsine yazılır.
- Sütun başlığına tıklayınca sıralanır (level, derece, tür...), ikinci tıkta ters sıralanır.
- Harfe göre süzme: depoya gidenler, satılanlar, hem C hem D olanlar, harfsizler.
- İsimle arama artık seçili filtrelerin içinde çalışır.

**Bildirim geçmişi**

- Bildirimler sekmesinde son 7 günün bildirimleri listelenir: ölüm, unique, özel mesaj, nadir eşya, çanta, şehir özeti, bağlantı kopması. Windows bildirimi kapalı olanlar da yazılır.

**Şehir ve çanta**

- Çantada 3 boş yer kalınca döner (sayı Koruma sekmesinden değişir). Sunucu üst üste "çanta dolu" derse de döner.
- Tanınmayan bir çanta işlemi görünce artık bütün satışı iptal etmez, yalnızca emin olmadığı eşyaya dokunmaz.
- Depo dolunca haber verir, yer açılana kadar aynı sebeple gidip gelmez.
- Şehirde yürürken Dönüş Buffları basılır ("Şehrin içinde de bas" işaretliyse) ve hız ilacı içilir. Yeni kutu: "Kasarken de hız ilacını açık tut".
- Şehirde takılıp çıkamazsa, reverse kullanan karakter return atmaz, doğrudan kasma yerine döner.

## 0.8.19 (30 Aralık 2026)

- Buffer modu: saldırı listesinde skill olsa da bütün bufflar basılır, saldırı yapılmaz.
- Şehirde yalnızca kayıtta gerçekten yürünmüş yollar kullanılır, engele saplanma düzeltildi (Donwhang).
- Takılırsa geri çıkıp yola devam eder, çıkamazsa bir kez return scroll kullanır.
- Şehirde yürürken ışınlanırsa yolu yeniden kurar, uzaktaki NPC ile boşuna konuşmaz.
- Alışveriş sırasında botu durdurunca artık 'NPC'de bağlantı koptu' deyip şehir işlerini atlamaz.

## 0.8.18 (30 Aralık 2026)

**Düzelenler**

- Menzil dışına kaçan canavar artık kovalanmaz, karakter merkeze döner. Uzaktaki eşyanın peşinden de gidilmez.
- Arada engel olan, ulaşılamayan canavar birkaç saniyede bırakılır.
- Depo her şehre gelişte yeniden açılır. Önceden yalnızca ilk seferde depoluyordu.

**Koruma**

- Universal Pill ve Purification Pill
- Can azalınca seçtiğin skill
- Kurda ve ata HP iksiri, HGP, pete anormal durum iksiri, ölen peti diriltme

**Saldırı**

- **Otomatik Doldur:** skillerini saldırı, kendine buff ve parti buffu olarak kendisi dağıtır
- Canavar önceliği ve saldırılmayacak canavarlar (Extra sekmesi)
- KS yapma, parti üyesine vurana saldırma
- Oto lure (Bölge sekmesi)

**Diğer**

- GM görününce dur, katil olunca oyundan çık (Extra sekmesi)
- Oyunun PT menüsüne ilan açma ve başvuranı alma (Parti sekmesi)
- Yolda buff ve hız ilacı (Döngü sekmesi)
- Unique çıkınca ve özel mesaj gelince bildirim

**Güncelledikten sonra bak**

- MBot'tan ayar aktardıysan canavar önceliği, parti koruma, yolda buff ve hız ilacı kutuları işaretli gelmiş olabilir. İstemediğini kapat.
- GM isminden tanınır. Adı [GM] ile başlamayanları Extra sekmesindeki listeye yaz.
- Pet diriltme ve katil olunca çıkma oyunda henüz denenmedi. Çalışmazsa logu gönder.
