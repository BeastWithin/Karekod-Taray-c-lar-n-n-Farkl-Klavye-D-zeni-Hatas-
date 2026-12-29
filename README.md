# Barcode scanner types wrong characters on non-US keyboard layouts: fix

**[Türkçe açıklama aşağıda](#türkçe)**

Fix for the YHDAA **YHD-6200DW** 2D barcode scanner (USB name `LWTEK Barcode Scanner`, USB ID `0581:0115`, `VID_0581&PID_0115`) when symbols such as `/ : ; - @ ? =` come out wrong with a Turkish or other non-US keyboard layout.

You don't need to change your Windows keyboard layout or install anything. You scan one setup code.

## Is this for your scanner?

- **Confirmed on:** one YHD-6200DW, connected by USB, on Windows 10 with a Turkish keyboard layout.
- **May work on:** other scanners whose manual uses `%%SpecCode..` setup codes. Decode a setup code from your manual with a phone to check.
- **Don't use it if** your manual's codes look different. For example, the manual for the wired 6200D uses `^#SC^...` codes.

## The fix

1. Turn **Num Lock** on.
2. Scan this code once. It contains `%%SpecCode46`, the universal keyboard setting.

   ![Setup code: %%SpecCode46](images/1-setup-universal.png)

3. Open Notepad and scan this test code:

   ![Test code: symbols](images/2-test-symbols.png)

   It should type exactly:

   ```text
   Ii-/:;@[?=]_{}\|#&%+*"'<> 123 https://example.com/a?b=1&c=2
   ```

If a neighbouring code gets scanned by mistake, download and open [scanner-setup.html](scanner-setup.html), which shows one code per screen.

## Why it happens

The scanner acts as a USB keyboard. It sends key positions, not characters, and Windows interprets them using your current layout. If the scanner is set to a different layout, symbols come out wrong.

The [manufacturer's manual](https://v6-file.globalso.com/upload/p/827/file/2024-11/yhd-6800db-pro-user-manual-v3-0.pdf) (V3.0, PDF page 9) has an "Other Languages" code for this, but it appears to be a misprint: it contains `%%SpecCode44`, the same as Italian. The codes on that page run from `40` to `4D`, and only `46` is missing. Other scanners that use the same commands list `46` as the international/universal keyboard:

- [Alacrity setup tool](https://github.com/juitnow/juit-alacrity-setup)
- [Symcode configuration guide](https://manuals.plus/m/1e66d84a27559c4fdc79df4f852ae356f090b4258d178c5d7082726757d1b5f1)

| Code | Setting |
|---|---|
| `%%SpecCode40` | American English (factory default) |
| `%%SpecCode41` | German |
| `%%SpecCode42` | French |
| `%%SpecCode43` | Spanish |
| `%%SpecCode44` | Italian (also printed as "Other Languages") |
| `%%SpecCode45` | Japanese |
| **`%%SpecCode46`** | **Universal (missing from the manual)** |
| `%%SpecCode47` | Belgian (French) |
| `%%SpecCode48` | Portuguese |
| `%%SpecCode49` | British English |
| `%%SpecCode4A` | German (iOS) |
| `%%SpecCode4B` | Brazilian Portuguese |
| `%%SpecCode4C` | Russian |
| `%%SpecCode4D` | Czech |

## Limits

- **Turkish letters inside a code don't work.** `ğ ü ş ı ö ç` came out as `¨¹` in testing. The scanner seems to convert text to GBK, a Chinese encoding. English letters, numbers and symbols are fine.
- **Keep Num Lock on.** This mode appears to type characters as Alt+number codes.
- **Mac, Linux and phones are untested.**
- **"Restore Defaults" should undo the fix**, because the factory default is American English. Scan the setup code again.

## Undo

To go back to a normal layout, scan that language's code in the manufacturer's manual.

## Did it work for you?

Please open an issue with your scanner model, USB ID, operating system and keyboard layout, whether it worked or not.

This is an unofficial guide, not affiliated with the manufacturer. Use it at your own risk.

---

## Türkçe

YHDAA **YHD-6200DW** 2D barkod / karekod okuyucu (USB adı `LWTEK Barcode Scanner`, USB kimliği `0581:0115`) Türkçe klavyede `/ : ; - @ ? =` gibi karakterleri yanlış yazıyorsa çözüm burada.

Windows klavye düzenini değiştirmeniz veya program kurmanız gerekmez. Tek bir ayar kodu okutmanız yeterlidir.

### Sizin okuyucunuza uygun mu?

- **Denendi:** Bir adet YHD-6200DW, USB bağlantısı, Windows 10, Türkçe klavye düzeni.
- **Çalışabilir:** Kılavuzundaki ayar kodları `%%SpecCode..` ile başlayan diğer okuyucular. Kılavuzdaki bir kodu telefonunuzla okutarak kontrol edebilirsiniz.
- **Kullanmayın:** Kılavuzunuzdaki kodlar farklıysa. Örneğin kablolu 6200D kılavuzu `^#SC^...` kodlarını kullanır.

### Çözüm

1. **Num Lock** tuşunu açın.
2. Yukarıdaki [ayar kodunu](#the-fix) (`%%SpecCode46`) bir kez okutun.
3. Not Defteri'ni açıp yukarıdaki test kodunu okutun ve sonucu altındaki metinle karşılaştırın.

Okuyucu yanlışlıkla yandaki kodu okursa [scanner-setup.html](scanner-setup.html) dosyasını indirip açın. Her ekranda tek kod gösterir.

### Neden oluyor?

Okuyucu kendini USB klavye olarak tanıtır ve karakter yerine tuş konumu gönderir. Windows da bunları seçili klavye düzenine göre yorumlar. Kılavuzdaki "Other Languages" kodu bunu çözmek içindir, ancak görünüşe göre hatalı basılmıştır: İtalyanca ile aynı kodu (`%%SpecCode44`) içerir. Çalışan kod `%%SpecCode46`'dır.

### Sınırlamalar

- **Kodun içindeki Türkçe harfler çalışmaz.** Denemede `ğ ü ş ı ö ç` harfleri `¨¹` olarak çıktı. İngilizce harfler, rakamlar ve semboller doğru yazılır.
- **Num Lock açık kalmalıdır.**
- **Mac, Linux ve telefonlarda denenmedi.**
- **Fabrika ayarlarına dönerseniz** ayar kodunu yeniden okutun.

Resmî olmayan bir rehberdir, üreticiyle bağlantısı yoktur. Kullanım sorumluluğu size aittir.
