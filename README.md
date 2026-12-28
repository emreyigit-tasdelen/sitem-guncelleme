# Sitem

**Bunu babama yaptım.** 🏠

Babam site yöneticisi. 110 dairenin aidatını Excel'de elle takip ediyordu: bankadan dökümü indir, satır satır oku, "bu parayı kim yatırmış, hangi daire, aidat mı çatı parası mı" diye bul, tabloya yaz. Her ay baştan.

Ben de "bunu bilgisayar yapsın" dedim. Sitem böyle çıktı.

<p align="center">
  <a href="tanitim/sitem-brosur.pdf"><img src="tanitim/brosur-kapak.png" width="420" alt="Sitem broşürünün kapağı: Kim ödedi, kim borçlu?"></a>
</p>

<p align="center"><a href="tanitim/sitem-brosur.pdf"><b>Broşüre bak (PDF, 4 sayfa)</b></a></p>

## Ne yapıyor?

Bankadan indirdiğin Excel dökümünü pencereye bırakıyorsun. Sitem kimin hangi daire için ne ödediğini buluyor, borçları kendisi hesaplıyor. Emin olduklarını tek düğmeyle onaylıyorsun, emin olmadığını kafasına göre yazmıyor, sana soruyor.

![Ana sayfa: borçlar, kasa, banka ve onay bekleyen ödemeler](tanitim/ana-sayfa.png)

### "Benim borcum ne kadar?"

Dairenin üstüne tıklıyorsun, ay ay dökümü geliyor. Altında da borçluya gönderilecek mesaj hazır. WhatsApp düğmesi mesajı yazılmış olarak açıyor, sen okuyup gönderiyorsun.

![Daire ekranı: borcun dökümü ve hazır hatırlatma metni](tanitim/daire.png)

### "Ben ödedim, makbuzum nerede?"

Ödemenin yanındaki düğmeye basıyorsun, numaralı makbuz çıkıyor. Ödemeyene de ihtar yazısı ve borç dökümü hazırlıyor. Yazdır ya da PDF yap.

![Tahsilat makbuzu](tanitim/makbuz.png)

### "Bu ay para nereye gitti?"

Solda gelenler, sağda gidenler, üstte devreden para. Babamın Excel'de elle hazırladığı aylık tablo artık kendiliğinden çıkıyor. İstersen yine Excel ya da PDF olarak alıyorsun.

![Aylık durum: gelirler, giderler ve devreden para](tanitim/aylik-durum.png)

### "Toplantı geliyor, evraklar nerede?"

Bütçe, işletme projesi, yıllık hesap, toplantı çağrısı, hazirun listesi, tutanak, karar defteri. Rakamlar kayıtlardan geliyor, sen kontrol edip çıktısını alıyorsun.

![Genel kurul ekranı: yıllık bütçe ve gerçekleşen tutarlar](tanitim/genel-kurul.png)

### 0.5.0 ile başka neler geldi?

- **Sayaç, arsa payı, m²:** Gideri herkese eşit bölmek zorunda değilsin.
- **Bina işleri:** Asansör bakımı, sigorta, yangın tüpü. Günü yaklaşınca ana sayfada hatırlatıyor. Arıza defteri, demirbaş, personel izni ve puantaj da var.
- **Açılış şifresi ve denetçi:** Denetçi her şeye bakıyor, hiçbir şeyi değiştiremiyor.
- **Birden çok site:** Başka siteyi de aynı programdan açabiliyorsun.

<sub>Ekranlardaki site, isimler, telefonlar ve tutarlar uydurma. Kimsenin borcunu internete koymadık. 🙂</sub>

## Yaparken neler öğrendik?

- **İnsanlar açıklamaya her şeyi yazıyor.** "Aydat" yazan da var. Sitem onu da aidat sayıyor.
- **Bir havaleyle iki iş görülüyor.** Aidatla çatı parası tek seferde gelince ödemeyi ikiye bölüyor.
- **Aynı döküm iki kez yüklenebiliyor.** Aynı hareket ikinci kez yazılmıyor.
- **Her masraf aidat değil.** Çatı, boya, asansör için ayrı toplama açılıyor, aidata karışmıyor.
- **Para her zaman bankadan geçmiyor.** Elden alınanı, ödenmemiş faturayı da elle yazabiliyorsun.
- **Her sitenin kuralı başka.** Gecikme cezasını, muaf daireleri, gelir gider başlıklarını kendin belirliyorsun.

## Bilgiler kimde?

Sende. Kayıtlar kendi bilgisayarında, programın yanındaki klasörde duruyor. Üyelik yok, kurulum yok. Çalışmak için internet de istemiyor, yalnız yeni sürüme bakarken ve WhatsApp düğmesine bastığında kullanıyor.

## Denemek istersen

Sen de site yöneticisiysen ya da baban, annen, komşun bu işle uğraşıyorsa haber ver, 30 günlük ücretsiz deneme lisansı hazırlayayım. İletişim bilgim [broşürde](tanitim/sitem-brosur.pdf). Süre bitince kayıtların silinmiyor, görmeye ve çıktı almaya devam ediyorsun.

Windows'ta çalışıyor. Şimdiye kadar Ziraat Bankası dökümleriyle denedik. Tanımadığı bir döküm gelirse sütunları bir kez sana soruyor.

## Bu depoda ne var?

Yalnız imzalı güncelleme paketleri ve bu tanıtım. Kaynak kod burada değil.

Sitem'i zaten kullanıyorsan program yeni sürümü kendisi görür. İnterneti olmayan bilgisayarda:

1. [Son sürümden](https://github.com/emreyigit-tasdelen/sitem-guncelleme/releases/latest) `Sitem.guncelleme` dosyasını indir.
2. Programda **Ayarlar > Dosyadan güncelle** ile kur.

---

Babam için başladı, belki senin siten için de işe yarar.

**Emre Yiğit Taşdelen**
