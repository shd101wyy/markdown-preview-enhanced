# AI Çevirisi

Markdown Preview Enhanced, bir notun önizlemesini, seçtiğiniz bir yapay zekâ (AI) sağlayıcısıyla Çince'ye çevrilmiş olarak gösterebilir. Çeviri, önizlemede özgün metnin yerini alır; dosyanın kendisi değişmez.

## Kurulum

1. `aiTranslationProvider` ve `aiTranslationModel` ayarlarını belirleyin, örneğin `openai` ve `gpt-4o-mini`. Sağlayıcı, [`@earendil-works/pi-ai`](https://www.npmjs.com/package/@earendil-works/pi-ai) paketinin sağlayıcı listesindeki bir kimliktir: örneğin `openai`, `anthropic`, `deepseek`, `minimax-cn`, `google`, `groq`, `mistral`, `openrouter`, `xai` veya `zai`.
2. `Markdown Preview Enhanced: Set AI Translation API Key` komutunu çalıştırın ve o sağlayıcının anahtarını girin. Anahtar bir dosyada değil, VS Code'un gizli anahtar deposunda (secret storage) tutulur.

Bir notu çevirene kadar sağlayıcıya hiçbir şey gönderilmez.

## Bir notu çevirme

Bir notun önizlemesini açın, ardından `Markdown Preview Enhanced: Translate Current Preview` komutunu çalıştırın ya da önizlemeye sağ tıklayıp `Translate` seçin.

- Bir notun ilk çevirisi, tüm belgeyi tek bir istekte gönderir. Önizleme, çeviri gelirken onu gösterir.
- Sonraki bir çeviri yalnızca son çeviriden sonra değişen blokları gönderir. Çevrilmiş bloklar, onları çeviren sağlayıcı ve model için [global yapılandırma klasörünün](config.md) `ai-translation-cache/blocks` klasöründe önbelleğe alınır.
- Önizlemenin içindekiler tablosu, çevrilmiş belgeninkidir. [Dışa aktarmalar](html.md) dosyayı diskteki hâliyle yazar; çeviri dışa aktarılmaz.
- İstekler `MPE AI Translation` çıkış kanalına (output channel) yazılır.

`aiTranslationAutoUpdate` ayarı açıkken, önizleme bir çeviri gösterirken değişen bloklar, yazmayı bıraktıktan 3 saniye sonra yeniden çevrilir. Varsayılan olarak kapalıdır, böylece siz bir şey yapmadan hiçbir istek gönderilmez.

## Orijinali gösterme

`Markdown Preview Enhanced: Show Original Translation` komutunu çalıştırın ya da önizlemeye sağ tıklayıp `Show Original` seçin. Önizlemeyi yenileyen düğme de bir çeviriyi sonlandırır.

> Çevirinin dili Çince'dir. Değiştirilemez.
>
> Menünün `Translate` öğesi, VS Code for the Web'de gösterilmez.

[➔ Ayarlar](settings.md)
