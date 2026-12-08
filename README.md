[README (1).md](https://github.com/user-attachments/files/36042596/README.1.md)
# Pomodoro · Odak Zamanlayıcı

Çalışacağınız görevi seçin, zamanlayıcıyı başlatın ve tamamladığınız seansı o görevin üzerinde görün. Pomodoro, görev listesiyle odak ve mola sürelerini aynı ekranda birleştiren Türkçe bir web uygulamasıdır.

**[Canlı demoyu aç](https://umutkee.github.io/Pomodoro/)**

## Bir dakikada deneyin

1. Sağ üstteki dişli simgesinden **Ayarlar**’ı açın. **Pomodoro** süresini **1 dakika** yapıp **Kaydet**’e basın.
2. **Görevler** alanına “Yarınki çekim listesini hazırla” yazıp **Enter**’a basın.
3. Görev kartındaki **Odaklan** düğmesine tıklayın. Sayaç başlar. Kalan süreyi tarayıcı sekmesinin başlığından da izleyebilirsiniz.
4. Süre dolduğunda görevdeki ilerleme **0/1’den 1/1’e** çıkar, görev tamamlanır ve sayaç kısa molaya geçer. Normal çalışma düzenine dönmek için odak süresini ayarlardan **25 dakikaya** alabilirsiniz.

## Çalışma düzeni

| Mod | Varsayılan süre | Ne zaman kullanılır? |
| --- | ---: | --- |
| Pomodoro | 25 dakika | Seçilen görev üzerinde çalışırken |
| Kısa Mola | 5 dakika | Odak seansları arasında |
| Uzun Mola | 15 dakika | Her dört odak seansından sonra |

Süreleri ve uzun mola aralığını ayarlardan değiştirebilirsiniz. **Otomatik başlat** açıkken bir mod bittiğinde sonraki modun sayacı kendiliğinden başlar. Görevleri sürükleyerek sıralayabilir, toplam odak dakikasını ve tamamlanan seans sayısını istatistik ekranından takip edebilirsiniz.

## Teknik ayrıntılar

- **Seans ve görev takibi:** JavaScript’teki `completeSession()` işlevi, odak seansı bittiğinde istatistikleri ve seçili görevin ilerlemesini günceller. Ardından tamamlanan seans sayısına göre kısa veya uzun molayı seçer.
- **Tarayıcıda saklama:** Görevler, süre tercihleri ve istatistikler `localStorage` içinde tutulur. Aynı tarayıcıda sayfayı yeniden açtığınızda bu kayıtlar yüklenir. Çalışan sayaç ise yeni bir odak seansının başlangıç süresine döner.
- **Arayüz:** HTML, JavaScript ve Tailwind CSS tek dosyada bir araya gelir. Kalan süre hem sekme başlığında hem SVG ilerleme halkasında gösterilir. Seans sonu uyarı sesi Web Audio API ile üretilir.

## Yerelde çalıştırma

Depoyu indirin, ardından [index.html](index.html) dosyasını tarayıcınızda açın. Derleme adımı yoktur. Tailwind CSS, simgeler ve yazı tipleri internet üzerinden yüklenir.
