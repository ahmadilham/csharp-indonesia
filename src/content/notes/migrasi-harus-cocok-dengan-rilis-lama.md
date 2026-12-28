---
title: "Migrasi harus bisa hidup dengan rilis sebelumnya: RenameColumn menyelamatkan data, bukan versi yang masih berjalan"
ringkasan: "Selama deploy bergulir, kode lama dan kode baru memakai database yang sama. Migrasi yang menghapus atau mengganti nama kolom lolos semua tes, lalu merusak versi lama yang belum selesai diganti. Pecah perubahannya jadi beberapa rilis, dan biarkan tes menagih alasan untuk setiap pengecualian."
tanggal: 2026-12-28
topik: "Agentic Coding"
sumber: "https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/managing"
draft: false
---

Catatan 23. Catatan 22 soal pekerjaan yang sengaja ditunda. Catatan ini soal perubahan skema
yang separuhnya memang harus ditunda sampai rilis berikutnya.

Dari aturan review di salah satu repositori internal kami, tentang migrasi yang tidak bisa
dijalani rilis sebelumnya:

> "it drops or renames a column or table still in use, or adds a required column without a
> default"

Migrasi seperti itu tidak dilarang. Ia wajib dicatat di satu berkas, dengan alasan dan cara
membatalkannya, di pull request yang sama. Repositori itu TypeScript. Versi EF Core di bawah
saya tulis sendiri untuk catatan ini, dengan nama fiktif, dan belum saya kompilasi.

## Yang tidak terlihat oleh tes

Minta agent mengganti nama `Customer.Name` jadi `FullName`. Dokumentasi EF Core
memperingatkan bahwa scaffolding bisa menghasilkan `DropColumn` lalu `AddColumn`, dan semua
nama pelanggan hilang. Agent yang teliti menggantinya dengan ini:

```csharp
migrationBuilder.RenameColumn(
    name: "Name",
    table: "Customers",
    newName: "FullName");
```

Datanya selamat, semua tes hijau. Tapi tes hanya menjalankan **kode baru di atas skema
baru**. Saat deploy bergulir, ada beberapa menit ketika instance lama masih melayani
permintaan di atas skema baru, dan setiap query-nya masih meminta kolom `Name`. Kolom itu
sudah tidak ada.

Hal yang sama terjadi kalau rilisnya bermasalah dan Anda ingin mundur. Mengembalikan kode ke
versi lama tidak cukup, karena versi lama tidak mengenal skema yang sekarang.

## Pecah jadi beberapa rilis

Pola yang umum dipakai adalah **expand lalu contract**. Setiap langkah hanya boleh
mengandalkan apa yang sudah dilakukan rilis sebelumnya:

1. **Rilis pertama** menambah `FullName` yang nullable dan melonggarkan `Name` jadi nullable.
   Kode menulis keduanya, tetapi masih membaca `Name`. Setelah instance lama habis, data
   lama disalin.
2. **Rilis kedua** membaca `FullName`, dan masih menulis keduanya.
3. **Rilis ketiga** berhenti memakai `Name`. Kolomnya baru dihapus di rilis sesudahnya.

Di EF Core, properti yang hilang dari model langsung menghasilkan `DropColumn` di migrasi
berikutnya. Jadi properti `Name` dibiarkan di model sampai langkah terakhir.

Kalau aplikasi Anda boleh berhenti sebentar, `RenameColumn` tetap pilihan yang sah. Tuliskan
saja sebagai pengecualian.

Agent jarang mengusulkan ini sendiri. Dari dalam repo, yang terlihat hanya satu versi kode.
Fakta bahwa dua versi pernah berjalan bersamaan ada di proses deploy, bukan di kode.

## Tes yang menagih alasan

EF Core menyimpan isi migrasi sebagai objek, jadi operasinya bisa diperiksa tanpa database:

```csharp
public class MigrationCompatibilityTests
{
    [Fact]
    public void Breaking_migrations_are_listed_as_exceptions()
    {
        using var context = TestContextFactory.Create();
        var assembly = context.GetService<IMigrationsAssembly>();
        var provider = context.Database.ProviderName!;

        // Copied to the test output directory by the project file.
        var exceptions = File.ReadAllText("MIGRATION-EXCEPTIONS.md");

        var unlisted = assembly.Migrations
            .Where(m => assembly.CreateMigration(m.Value, provider)
                .UpOperations.Any(BreaksPreviousRelease))
            .Select(m => m.Key)
            .Where(id => !exceptions.Contains(id));

        Assert.Empty(unlisted);
    }

    private static bool BreaksPreviousRelease(MigrationOperation op) => op switch
    {
        DropTableOperation or DropColumnOperation => true,
        RenameTableOperation or RenameColumnOperation => true,
        AddColumnOperation
        {
            IsNullable: false, DefaultValue: null, DefaultValueSql: null
        } => true,
        _ => false,
    };
}
```

Penghapusan kolom di langkah terakhir juga tertangkap, dan itu memang tujuannya. Tes ini tidak
tahu apakah kolomnya masih dipakai. Ia hanya memaksa seseorang menuliskan kenapa aman.

Batasnya: SQL mentah lewat `migrationBuilder.Sql()` tidak terbaca, begitu juga `AlterColumn`
yang mempersempit tipe. Untuk repo yang sudah lama, catat dulu migrasi lama sebagai titik
awal, supaya tes hanya menagih yang baru.

## Cara mundur yang bukan cara mundur

Aturan yang sama menolak satu jenis jawaban: cara membatalkan yang mengandalkan backup atau
migrasi `Down`. Alasannya masuk akal di EF Core. `Down` untuk `DropColumn` membuat kolomnya
lagi, tetapi kosong. Backup mengembalikan data, tetapi membuang semua yang ditulis sesudahnya.

## Yang ditulis di CLAUDE.md

```markdown
## Migrations and the previous release
- The previous release must keep working on the new schema. Old and new
  instances share one database during a deploy.
- Never rename in place. Add, copy, switch reads, stop writes, then drop, and
  never drop a column the previous release still reads or writes.
- If a breaking migration can't be avoided, add its ID to
  `MIGRATION-EXCEPTIONS.md` with the reason and how to undo it.
  "Restore a backup" and "run Down" don't count as an undo.
```

Pertanyaan yang sekarang saya ajukan untuk setiap migrasi: kalau kode baru ini ditarik lagi
sepuluh menit setelah rilis, apakah versi kemarin masih bisa jalan di atas skema hari ini?
