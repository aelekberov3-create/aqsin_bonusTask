# Tələbə Siyahısı İdxalçısı

**Tələbə** — Efşan Sətiyev

Proqram `students.json` faylından tələbələri oxuyur. Yaşı 16–60 aralığında olan, e-poçtu boş olmayan və təkrarlanmayan tələbələri cədvəldə göstərir. Səhv olan hər elementin nömrəsi və səbəbi aşağıdakı siyahıda görünür.

## Texnologiyalar

C# 7.3, Windows Forms (.NET Framework 4.8), System.IO və Newtonsoft.Json (NuGet).

## İşə salınması

1. Visual Studio-da **.NET desktop development** komponentinin və .NET Framework 4.8 Developer Pack-in quraşdırıldığını yoxlayın.
2. `Setiyev_Efsan_Bonus_Hefte12.sln` faylını açın. NuGet paketinin bərpası üçün lazım gəlsə, Solution üzərində sağ klikləyib **Restore NuGet Packages** seçin.
3. **Start** (F5) düyməsini basın. Build zamanı `students.json` avtomatik olaraq proqramın qovluğuna köçürülür.
4. **Faylı yüklə** düyməsini basın.

## Ekran görüntüləri

Nümunə fayldakı 7 tələbədən 3-ü cədvəldə görünür. Digər 4 elementin xətaları aşağıda göstərilir.

![Üç düzgün tələbə və dörd xəta](screenshots/success.png)

Proqramın işlədiyi qovluqda `students.json` olmadıqda bu mesaj görünür.

![Fayl tapılmadıqda xəta mesajı](screenshots/file-not-found (2).png)

