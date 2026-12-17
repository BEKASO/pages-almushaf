<div dir="rtl">

# صفحات المصحف الشريف

صور صفحات المصحف برواية حفص عن عاصم، بأربع طبعات، كل طبعة ٦٠٤ صفحة كاملة من الفاتحة لحد الناس. الصفحة رقم N في كل طبعة هي نفس الصفحة رقم N في مصحف المدينة، فتقدر تنقل من طبعة للتانية من غير ما مكانك يتغيّر.

![الطبعات الأربع: صفحة ٣ من كل طبعة](docs/preview.jpg)

## الطبعات

| المجلد | الطبعة | مقاس الصفحة تقريبًا | الحجم |
|---|---|---|---|
| `p0` | الرسم العثماني، ولفظ الجلالة بالأحمر | 900 × 1437 | ‎98 MB |
| `p1` | مصحف التجويد الملوّن | 526 × 839 | ‎60 MB |
| `p2` | مصحف التجويد، وأسماء الأحكام في الهامش | 898 × 1435 | ‎125 MB |
| `p3` | مصحف الحفظ، والأرباع مظلّلة | 973 × 1512 | ‎136 MB |

كل الصور JPEG، واسم الملف هو رقم الصفحة من غير أصفار في الأول: `1.jpg` لحد `604.jpg`.

## الاستخدام

رابط أي صفحة:

```
https://raw.githubusercontent.com/BEKASO/pages-almushaf/main/<المجلد>/<رقم الصفحة>.jpg
```

ونفس الملف من jsDelivr، وده أسرع ومناسب كرابط احتياطي:

```
https://cdn.jsdelivr.net/gh/BEKASO/pages-almushaf@main/<المجلد>/<رقم الصفحة>.jpg
```

مثال: صفحة أول سورة البقرة في مصحف التجويد الملوّن

```
https://raw.githubusercontent.com/BEKASO/pages-almushaf/main/p1/2.jpg
```

ولو عايز المصحف كله على جهازك:

```
git clone --depth 1 https://github.com/BEKASO/pages-almushaf.git
```

## المصدر

الصور منقولة من مستودع [WesamSalahGoda/mushafi-pages](https://github.com/WesamSalahGoda/mushafi-pages) بعد ترتيبها في مجلد لكل طبعة. حقوق الطبعات لأصحابها، والمستودع ده لتسهيل الوصول للصفحات بس.

لو لقيت صفحة ناقصة أو مكرّرة أو مش في مكانها، افتح [Issue](https://github.com/BEKASO/pages-almushaf/issues) واكتب رقم الصفحة والمجلد.

</div>

---

## Mushaf pages (English)

Page images of the Quran (Hafs ʿan ʿĀṣim) in four printings, 604 pages each. Page N in every printing is the same page N of the Madinah Mushaf, so a reader can switch printings without losing their place.

| Folder | Printing | Approx. page size | Size |
|---|---|---|---|
| `p0` | Uthmani script, the Name of Allah in red | 900 × 1437 | 98 MB |
| `p1` | Colour-coded tajweed | 526 × 839 | 60 MB |
| `p2` | Tajweed, with the rule names in the margin | 898 × 1435 | 125 MB |
| `p3` | Memorisation edition, hizb quarters shaded | 973 × 1512 | 136 MB |

Files are JPEG, named by page number without leading zeros (`1.jpg` … `604.jpg`).

```
https://raw.githubusercontent.com/BEKASO/pages-almushaf/main/<folder>/<page>.jpg
https://cdn.jsdelivr.net/gh/BEKASO/pages-almushaf@main/<folder>/<page>.jpg
```

Source: [WesamSalahGoda/mushafi-pages](https://github.com/WesamSalahGoda/mushafi-pages), reorganised into one folder per printing. The printings remain the property of their publishers; this repository only makes the pages easy to reach.
