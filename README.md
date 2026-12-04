# Türkçe yerelleştirme yamaları

T3 Code kaynak kodu için topluluk katkısı. Bu çalışma bağımsızdır. T3 Tools tarafından yayımlanan veya desteklenen resmî bir sürüm değildir.

Türkçe arayüzü web, masaüstü, Android, iOS ve tanıtım sitesinde denemek için ortamınıza uygun yamayı seçin. Bunlar Git ile uygulanan kaynak kod yamalarıdır. [Ana projedeki katkıyı inceleyin](https://github.com/pingdotgg/t3code/pull/46094).

| Hedef | Tek başına uygulanacak yama |
| --- | --- |
| Web | [turkce-web.patch](turkce-web.patch) |
| Masaüstü ve gömülü web arayüzü | [turkce-masaustu.patch](turkce-masaustu.patch) |
| Android | [turkce-android.patch](turkce-android.patch) |
| iOS | [turkce-ios.patch](turkce-ios.patch) |
| Android ve iOS birlikte | [turkce-mobil.patch](turkce-mobil.patch) |
| Tanıtım sitesi ve Türkçe indirme sayfası | [turkce-tanitim-sitesi.patch](turkce-tanitim-sitesi.patch) |
| Tüm ortamlar | [turkce-tumu.patch](turkce-tumu.patch) |

## Uygulama

1. İstediğiniz yamayı [GitHub Releases](https://github.com/tolga-guldutuna/t3code/releases/tag/turkce-yamalar-2026-12-04-r2) sayfasından indirin.
2. Uygulamanın kaynak deposunda, temiz bir çalışma dizininden başlayın. Aşağıdaki örnek web yamasını kullanır. Başka bir ortam için dosya adını değiştirin.

```bash
git fetch https://github.com/pingdotgg/t3code.git main
git switch -c turkce-web 8c51815e0dab006104014ea57cf2b1a372c06d52
git apply --check /path/to/turkce-web.patch
git apply /path/to/turkce-web.patch
```

3. Kurulum ve platforma göre derleme için [temel sürümün geliştirme belgelerini](https://github.com/pingdotgg/t3code/blob/8c51815e0dab006104014ea57cf2b1a372c06d52/docs/operations/00_development.md) izleyin. Uygulamanın dil ayarından **Türkçe** seçin. Tanıtım sitesinde `/tr` ve `/tr/download` yollarını kullanın.

Her dosya tek başına uygulanır ve ihtiyaç duyduğu ortak kaynakları içerir. Birden fazla yamayı aynı çalışma dizininde üst üste uygulamak çakışabilir. İki mobil platform için mobil yamasını, farklı uygulama yüzeylerini birlikte kullanmak için tüm ortamlar yamasını seçin. Aktif geliştirme dalından bağımsız bir dalda denemeniz, mevcut çalışmalarınızı korur.

## Doğrulama ve uyumluluk

Android yamasının ikinci yayını, dil sağlayıcısı testini doğru test ortamına alan Vite yapılandırmasını da içerir.

- Temel commit `8c51815e0dab006104014ea57cf2b1a372c06d52`, çeviri kaynağı `fc138824c63dbbc5bb712b098502c06490498312`. Yedi yama bu temel üzerinde uygulama kontrolünden geçti. Tüm ortamlar yaması, çeviri commit'inin Git ağacını birebir üretir.
- Fiziksel Android testi çeviri dalında Xiaomi 14T Pro ve Android 16 ile yapıldı. Dil seçimi, yeniden açılışta tercihin korunması ve Türkçe kamera izin ekranı doğrulandı. Bu sonuç, ayrı ayrı yamalardan üretilen paketlerin cihaz testi değildir. [Fiziksel Android testi](https://github.com/pingdotgg/t3code/pull/46094#issuecomment-7353141187)
- iOS widget kaynakları ve build phase kontrolleri otomatik testlerle doğrulandı. Fiziksel iPhone, Xcode derlemesi, VoiceOver, TalkBack sesli okuması ve Android ana ekran widget görünümü açık doğrulamalardır.
- Yamalar sabit temel commit için yayımlanır. Daha yeni `main` sürümlerinde kaynak değişiklikleri nedeniyle uyarlama gerekebilir.

### Ayrı yama denemeleri

Her ortam, yayınlanan yama dosyasından ayrı temiz kaynak ağacına kuruldu.

- **Android:** Test ortamı düzeltmesinden sonra 24 odaklı test geçti. x86_64 geliştirme APK'sı Android 16 emülatörüne kuruldu. Türkçe dil seçimi ve yeniden açılışta tercihin korunması doğrulandı. Android widget sağlayıcısının kaydı ve üretilen Türkçe kaynaklar kontrol edildi.
- **Windows:** x64 NSIS paketi üretildi. Paketteki çalıştırılabilir dosya ayrı test profiliyle açıldı. Arka uç, örnek oturum ve Türkçe dil seçimi doğrulandı. Kurucu, mevcut Windows kurulumunun üzerine çalıştırılmadı. Yerel test paketinde isteğe bağlı sunucu önbelleği hazırlığı atlandı.
- **Web:** 41 odaklı unit testi ve ayrı Chromium koşusunda 2 test geçti. Üretim derlemesi tamamlandı.
- **iOS:** 14 odaklı test ve Expo'nun Türkçe kaynak üretim denetimi geçti. Xcode derlemesi ve fiziksel iPhone testi açık.
- **Birleşik mobil:** 31 odaklı test geçti.
- **Tanıtım sitesi:** 5 test geçti. Üretim derlemesi 28 sayfa üretti. Türkçe ana sayfa ve indirme akışı Chromium'da 390 ve 1280 pikselde doğrulandı.
- **Tüm ortamlar:** 19 odaklı test ve katalog denetimi geçti.

[MIT lisansı](LICENSE) ve özgün telif bildirimi yamalarla birlikte sunulur. [Kaynak proje](https://github.com/pingdotgg/t3code) · [Marka politikası](https://github.com/pingdotgg/t3code/blob/main/TRADEMARK.md)
