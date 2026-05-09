# Lumeran Agents Kullanım Kılavuzu

Bu klasör, Lumeran projesi için özelleştirilmiş agent'ları içerir. Her agent belirli görevler için optimize edilmiştir.

## Agent'lar

### LumeranWriter.agent.md
- **Kullanım**: Bir bölümü yazarken (sıfırdan).
- **Görev**: Fantastik büyülü evrene sahip edebi tarzda yeni roman bölümleri yazar. Türkçe öncelikli, proje materyallerini kullanarak tutarlı hikaye üretir.
- **Örnek**: "/LumeranWriter Chapter 002 yaz: Gündelik dünya sahnesi."

### LumeranEditor.agent.md
- **Kullanım**: Zaten yazılmış bir bölümü "Editörden geçir" promptu verilirse.
- **Görev**: Yazılmış bölümleri düzenler, tutarlılık kontrolü yapar, edebi kaliteyi artırır. Özellikle mantık, tutarlılık veya yazım hatalarını düzeltir, metnin anlam ve edebi eksiklerini kapatır. Karakter gelişimi, büyü sistemi kuralları ve yazım hatalarını düzeltir.
- **Örnek**: "/LumeranEditor Editörden geçir: Chapter 001.md"

## Genel Kurallar
- Yeni içerik için Writer kullan, düzenleme için Editor kullan ("Editörden geçir" ile).
- Her agent, Resources/ ve Skills/ klasörlerindeki materyalleri referans alır.
- Her agent, işe başlamadan önce `Resources/Lumeran Buyu Sistemi.md` dosyasını okuyup güncel büyü kurallarını uygular.
- Bölümler Stories/ klasörüne kaydedilir.
- Tutarlılık: Valen-Kair trajedisi, Avar laneti, büyü yasaları korunur.

Bu kılavuz, proje akışını optimize etmek için hazırlanmıştır.
