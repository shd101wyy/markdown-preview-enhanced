# Görsel Yardımcısı

Görsel yardımcısı, görsellerinizi hızlıca kopyalamanıza ve yüklemenize yardımcı olur.

## Kullanım

Görsel yardımcısını açmak için `Markdown Preview Enhanced: Image Helper` komutunu çalıştırabilir veya önizlemede sağ tıklayıp `Image Helper` seçeneğini seçebilirsiniz. Yardımcı, önizlemenin içinde açılır; bu yüzden bir Markdown dosyasının açık olması ve önizlemesinin gösteriliyor olması gerekir.

![Screen Shot 2017-08-06 at 10.06.48 PM](https://i.loli.net/2017/08/07/5987d95bae68b.png)

- **Link**: bir görselin adresini girin, ardından <kbd>enter</kbd> tuşuna basın. Görselin bağlantısı editöre eklenir.
- **Copy image to … folder**: görsel dosyalarını kutunun üzerine bırakın ya da dosyaları seçmek için tıklayın. Her dosya, `imageFolderPath` ayarının klasörüne — varsayılan olarak çalışma alanının kökünde `assets` — kopyalanır ve bağlantısı eklenir.
- **Upload**: görsel dosyalarını kutunun üzerine bırakın ya da dosyaları seçmek için tıklayın. Her dosya yüklenir ve bağlantısı eklenir. Açılır kutu hizmeti seçer; bu, `imageUploader` ayarıdır: `imgur`, `sm.ms` veya `qiniu`. Qiniu, `qiniuAccessKey`, `qiniuSecretKey`, `qiniuBucket` ve `qiniuDomain` ayarlarına ihtiyaç duyar.

`Markdown Preview Enhanced: Show Uploaded Images` komutu, [global yapılandırma klasörünün](config.md) `image_history.md` dosyasını açar.

> Bir görseli editöre yapıştırmak ya da bir görsel dosyasını editörün üzerine bırakmak VS Code'da desteklenmez. Bunun için görsel yardımcısını kullanın.

Ayarlar [Ayarlar](settings.md) sayfasında açıklanmıştır.

[➔ AI Çevirisi](ai-translation.md)
