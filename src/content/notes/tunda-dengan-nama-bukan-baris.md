---
title: "Pekerjaan yang sengaja ditunda harus menunjuk nama, bukan nomor baris, dan ditulis untuk orang yang tidak ikut sesinya"
ringkasan: "Sesi agent menghasilkan banyak keputusan 'nanti saja', dan catatannya biasanya menunjuk nomor baris serta label yang hanya dimengerti sesi itu. Di C#, simpan daftar tunda sebagai kode yang memakai nameof, supaya compiler yang menjaga rujukannya tetap hidup."
tanggal: 2026-12-21
topik: "Agentic Coding"
sumber: "https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/nameof"
draft: false
---

Catatan 22. Catatan 21 membahas pekerjaan yang tidak boleh dibagi ke beberapa agent. Catatan
ini soal pekerjaan yang sengaja tidak dikerjakan sama sekali, setidaknya belum.

Dari aturan pencatatan di salah satu repositori internal kami, tentang daftar hal yang
sengaja ditinggalkan untuk nanti. Untuk kolom lokasi:

> "Never a line number: lines move long before anyone revisits, names survive and can be searched"

Dan untuk kolom tempat masalahnya terlihat:

> "Never a label only this session knows, like "run 7"."

Aturan itu tidak terikat bahasa, dan repositorinya bukan proyek C#. Di sini saya pindahkan ke
.NET, karena C# punya alat yang membuat aturan pertama bisa diperiksa mesin. Kode di bawah
saya tulis sendiri untuk catatan ini, dengan nama fiktif, dan belum saya kompilasi.

## Kenapa catatan tunda cepat basi

Sesi agent yang panjang hampir selalu berakhir dengan beberapa kalimat seperti "batas ekspor
belum saya tangani, lihat `InvoiceExporter.cs` baris 142, muncul di run 7". Saat ditulis,
kalimat itu lengkap. Seminggu kemudian, baris 142 sudah bergeser karena commit lain, dan
"run 7" hanya berarti sesuatu bagi sesi yang sudah ditutup.

Dua kesalahan ini sama bentuknya: rujukannya menunjuk sesuatu yang tidak bertahan. Nomor
baris berubah setiap kali file disentuh. Label sesi hilang saat sesi berakhir. Yang bertahan
adalah **nama simbol**, dan di C# nama simbol bisa diperiksa compiler.

## Biarkan compiler menjaga rujukannya

Daripada `// TODO` yang tersebar, simpan daftar tunda sebagai data di proyek tes:

```csharp
public sealed record DeferredItem(string Item, string Why, string Where, string Context);

public static class DeferredWork
{
    public static readonly IReadOnlyList<DeferredItem> Items =
    [
        new(
            Item: "CSV export silently stops at the row limit",
            Why: "Needs a streaming writer; out of scope for the due-date change",
            Where: $"{nameof(InvoiceExporter)}.{nameof(InvoiceExporter.BuildExportRows)}, "
                 + $"{nameof(ExportLimits)}.{nameof(ExportLimits.MaxRows)}",
            Context: "Seen in: staging export of the invoices table on 2026-12-18; "
                   + "12,000 rows queried, 10,000 rows in the file"),
    ];
}
```

`nameof` menghasilkan string saat kompilasi, tetapi ia tetap rujukan ke simbol sungguhan. Ada
dua akibatnya. Kalau `BuildExportRows` di-rename lewat refactoring IDE, entri ini ikut
berubah. Kalau metodenya dihapus, build gagal di baris ini, dan seseorang terpaksa memutuskan
apakah item tunda itu masih berlaku atau sudah selesai. Komentar `// TODO` tidak pernah
memaksa keputusan itu.

Batasnya perlu diakui. `nameof` hanya memberi nama pendek tanpa namespace, dan hanya bisa
menunjuk simbol yang terlihat dari proyek tes, jadi tipe `internal` butuh
`InternalsVisibleTo`. Untuk hal yang bukan simbol, misalnya konfigurasi atau skrip SQL, nama
file tetap lebih baik daripada nomor baris.

## Aturan kedua, dites

Aturan soal label sesi tidak bisa diperiksa compiler, tetapi bentuk yang paling umum bisa
ditangkap tes:

```csharp
public class DeferredWorkTests
{
    public static IEnumerable<object[]> All() =>
        DeferredWork.Items.Select(item => new object[] { item });

    [Theory]
    [MemberData(nameof(All))]
    public void Item_can_be_read_without_the_session_that_wrote_it(DeferredItem item)
    {
        Assert.False(string.IsNullOrWhiteSpace(item.Why));
        Assert.DoesNotMatch(@"\.cs:\d+|\bline \d+|\bbaris \d+|\brun \d+",
            item.Where + " " + item.Context);
    }
}
```

Tes ini tidak membuktikan bahwa konteksnya bagus. Ia hanya menolak bentuk yang pasti buruk:
nomor baris dan nomor percobaan tanpa keterangan. Sisanya tetap tanggung jawab penulis,
manusia atau agent.

## Yang ditulis di CLAUDE.md

```markdown
## Deferred work
- When you leave something undone on purpose, add it to `DeferredWork.Items`
  in the test project instead of writing a `// TODO`.
- `Where` uses `nameof(...)`. Never a file path with a line number.
- `Context` must make sense to someone who was not in this session: name the
  environment, the date and the number that showed the problem. No "run 7",
  "the earlier test" or "as discussed".
```

Pertanyaan yang sekarang saya ajukan setiap kali sebuah sesi berakhir dengan "sisanya nanti":
kalau yang membuka catatan ini bukan saya dan bukan sesi ini, tiga bulan lagi, bisakah ia
menemukan kodenya dan mengerti kenapa pekerjaan itu ditunda?
