# Lumeran Proje Bağlamı

Bu dosya, proje taramasından öğrenilen mevcut durumu CodexAgents altında saklar. Başka klasörlerde değişiklik yapılmamıştır.

## Klasörler

- `Skills/`: Her promptta okunması gereken yazım iş akışı ve üslup kuralları.
- `Resources/`: Roman hakkında bilinmesi gereken kaynaklar. Şu an `README.md` ve `lumeran_roman_sablonu_guncel_v3.pdf` mevcut; README, `characters.md`, `items.md`, `index.md` dosyalarının kaynak olarak beklenebileceğini söylüyor ancak bu dosyalar mevcut taramada bulunmadı.
- `Stories/`: Mevcut hikaye/bölüm dosyaları. `Chapter 001.md` ve `Chapter 001 - Edited.md` aynı açılış metnini içeriyor.
- `UserApprovedStories/`: Kullanıcı onaylı dosyalar için ayrılmış salt okunur klasör.
- `CodexStories/` ve `Extras/`: Taramada dosya içermiyor.
- `agents/`: Mevcut LumeranWriter ve LumeranEditor ajanlarının kaynak tanımları.

## Mevcut Ajanlar

- `agents/LumeranWriter.agent.md`: Yeni Lumeran bölümü veya sahnesi yazmak için.
- `agents/LumeranEditor.agent.md`: Yazılmış metni editörden geçirmek, mantık/tutarlılık/dil hatalarını düzeltmek için.

## Aktif Yazım Üslubu

- Doğal Türkçe ritim.
- Yakın üçüncü tekil anlatım, çoğunlukla Kair'e yakın.
- Duyguları doğrudan söylemek yerine fiziksel davranışla göstermek.
- Kısa, karaktere özgü, ima taşıyan diyalog.
- Büyüyü fiziksel, sınırlı, taktiksel ve tehlikeli yazmak.
- Valen'i kontrollü, zeki, gururlu, genç ve sıcaklığı sınırlı ama gerçek biri olarak korumak.
- Kair'i sıcak, fiziksel olarak yetenekli, hırslı, duygusal olarak açık ve Valen'in gölgesinde kırılgan biri olarak korumak.

## Mevcut Hikaye Durumu

- Açılış sahnesi antrenman alanında geçiyor.
- Kair fiziksel çevikliği ve gücüyle öne çıkıyor; izleyiciler onu dikkatle takip ediyor.
- Valen bir çubuk ve çok sınırlı/taktiksel büyü kullanarak Kair'in dengesini bozuyor.
- Sahne, güç ve zeka arasındaki gerilimi kuruyor.
- Temel soru: Kair fiziksel gücünü nasıl koruyacak, Valen zekasını nasıl kendi hatası olmaktan kurtaracak?

## Kaynak Sınırlaması

PDF dosyası mevcut ancak bu ortamda metni çıkarılamadı. Ajanlar, PDF okunabilir hale geldiğinde onu ana şablon kaynağı olarak kullanmalı; aksi halde `Skills/` ve mevcut `Stories/` dosyalarına dayanmalıdır.
