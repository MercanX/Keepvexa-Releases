# İndirme ve kurulum

[Ürün sayfası](../README.md)

Henüz kurulum dosyası yayımlanmadı. Minimum Windows sürümü ve sistem gereksinimleri ilk uygulama sürümüyle birlikte açıklanacaktır.

## Sürümler hazır olduğunda

1. [Resmî Releases sayfasından](https://github.com/MercanX/Keepvexa-Releases/releases) sürümü ve Windows paketini seçin.
2. Release notlarındaki sistem gereksinimlerini ve yükseltme açıklamalarını okuyun.
3. İndirilen dosyanın SHA-256 değerini aynı sürümde yayımlanan `SHA256SUMS.txt` ile karşılaştırın. PowerShell örneği: `Get-FileHash -Algorithm SHA256 -LiteralPath .\Keepvexa-Setup-x64.exe`.
4. Windows dosya özelliklerindeki dijital imzayı ve sürüm notlarında belirtilen yayıncıyı kontrol edin. Hash kontrolü tek başına yayıncı kimliğini doğrulamaz.
5. Kurulum veya yükseltme adımlarını ilgili sürümün talimatlarıyla tamamlayın.

Dosya adı örnektir; gerçek paket adı Release içinde belirtilecektir. Kurulum dosyaları Git deposuna eklenmek yerine Release eki olarak dağıtılacaktır.
