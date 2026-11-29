# CVN-TRT Arşiv & Çocuk (Nuvio)

## Kurulum
Nuvio > Ayarlar > Eklentiler/Plugins > Depo ekle bölümüne manifest URL'sini ekleyin:

`https://raw.githubusercontent.com/KULLANICI/REPO/main/manifest.json`

Repo henüz GitHub'a yüklenmediği için yukarıdaki URL örnektir.

## Ne yapar?
- Nuvio'nun verdiği TMDB ID ile TMDB v3 metadata alır.
- Türkçe başlık, orijinal başlık ve yılı kullanarak TRT Arşiv/TRT Çocuk sayfalarında arama yapar.
- Adayları başlık ve yıl benzerliğine göre puanlar.
- Detay sayfasından doğrudan HLS (.m3u8) veya MP4 URL'lerini çıkarmayı dener.
- Sıradan YouTube watch/embed sayfalarını oynatılabilir akış gibi döndürmez.

## Önemli doğrulama notu
TRT Arşiv'in herkese açık sayfaları ve oynatıcı yapısı bu geliştirme ortamından canlı olarak doğrulanamadı. TRT Arşiv içeriklerinin bir bölümü YouTube üzerinden sunulabildiği için, her içerik doğrudan MP4/HLS akışı sağlamayabilir. Bu durumda plugin boş sonuç döndürür; sahte/çalışmayan stream üretmez. Nuvio Plugin Tester'da gerçek cihazda test edilmesi gerekir.

## Dosyalar
- `manifest.json`
- `providers/trtarsiv.js`

## Test
Nuvio Debug sürümünde Settings > Developer > Plugin Tester bölümünden provider dosyasını yükleyip TMDB ID, `movie`/`tv`, sezon ve bölüm ile deneyin.

Örnek test:
- Film: TMDB ID `550`, mediaType `movie`
- Dizi: TMDB ID `1399`, mediaType `tv`, season `1`, episode `1`

## Teknik
- Tek dosyalı provider; yerel modül importu yok.
- Promise zincirleri kullanır; `async/await` içermez.
- `getStreams(tmdbId, mediaType, season, episode)` ve `onSettings()` export eder.
- Sadece doğrudan HTTP(S) HLS/MP4 URL'leri stream olarak döndürür.
