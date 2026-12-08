---
title: "Pesan validasi bawaan memantulkan input pengguna: aturan soal isi pesan error perlu tes, bukan niat baik"
ringkasan: "Aturan \"jangan taruh nilai kiriman pengguna di pesan error\" bisa dilanggar tanpa Anda menulis satu baris pun, karena pesan bawaan model binding ASP.NET Core mengutip nilai yang dikirim. Ganti pesannya di satu tempat, lalu pasang tes yang mengirim nilai penanda dan gagal bila nilai itu muncul di respons."
tanggal: 2026-12-07
topik: "Agentic Coding"
sumber: "https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.mvc.modelbinding.metadata.defaultmodelbindingmessageprovider"
draft: false
---

Catatan 20. Catatan 19 membahas filter yang ternyata default, bukan batas. Catatan ini soal
aturan yang kelihatannya sudah Anda patuhi, padahal framework melanggarnya atas nama Anda.

Aturannya, dari sebuah berkas aturan di salah satu repositori internal kami, tentang isi
pesan error:

> "Reference only structural metadata — line number, column name, row index, field name.
> Never the value itself."

Alasannya sederhana. Nilai yang dikirim pengguna bisa berisi data pribadi, dan pesan error
tidak berhenti di layar: ia masuk log, kadang tersimpan di database, dan dikirim balik
lewat API.

Repositori itu TypeScript, dan di sana aturan ini menyasar pustaka validasi yang berbeda.
Seluruh kode C# di bawah saya tulis sendiri untuk catatan ini, belum pernah saya kompilasi,
dengan nama tipe fiktif. Saya tidak mengklaim versi .NET-nya pernah dipakai di sana.

## Pelanggaran yang tidak Anda tulis

```csharp
public enum OrderStatus { Pending, Paid, Shipped }

[ApiController]
[Route("orders")]
public class OrdersController : ControllerBase
{
    [HttpGet]
    public IActionResult List([FromQuery] OrderStatus status) => Ok();
}
```

Kirim `GET /orders?status=budi@example.com`. Karena `[ApiController]`, respons 400 dibuat
otomatis dari `ModelState`, dan pesannya memuat alamat email itu apa adanya.

Tidak ada baris di proyek Anda yang menulis pesan tersebut. Ia datang dari teks bawaan
**model binding**: `The value '{0}' is not valid.` untuk parameter, dan
`The value '{0}' is not valid for {1}.` untuk properti. `{0}` adalah nilai mentah yang
dikirim.

Di sinilah agent tergelincir. Diberi aturan "jangan masukkan nilai pengguna ke pesan
error", agent memeriksa kode yang ia tulis: tidak ada interpolasi string, tidak ada
`ex.Message` yang diteruskan ke respons. Ia melapor patuh, dan ia benar soal kodenya. Yang
melanggar adalah default yang tidak pernah ia baca.

## Ganti pesannya di satu tempat

```csharp
builder.Services.AddControllers(options =>
{
    var messages = options.ModelBindingMessageProvider;

    // Keep the field name, drop the submitted value.
    messages.SetAttemptedValueIsInvalidAccessor(
        (_, field) => $"The value supplied for {field} is not valid.");
    messages.SetNonPropertyAttemptedValueIsInvalidAccessor(
        _ => "The supplied value is not valid.");
});
```

Nama field tetap ada karena itu **metadata struktural**. Nilainya tidak.

Tapi ini baru satu pintu. Body JSON ditolak lewat jalur lain, validator pihak ketiga punya
templat pesannya sendiri, dan penangan exception punya kebiasaannya sendiri. Anda tidak
akan hafal semua pintunya, dan agent juga tidak.

## Tes penjaga: kirim penanda, cari pantulannya

```csharp
public class ValidationReflectionGuardTests(WebApplicationFactory<Program> factory)
    : IClassFixture<WebApplicationFactory<Program>>
{
    private const string Canary = "zz-canary-7f3a";

    [Theory]
    [InlineData("/orders?status=")]
    [InlineData("/invoices?currency=")]
    public async Task Rejected_request_does_not_echo_the_submitted_value(string route)
    {
        var response = await factory.CreateClient().GetAsync(route + Canary);
        var body = await response.Content.ReadAsStringAsync();

        Assert.Equal(HttpStatusCode.BadRequest, response.StatusCode);
        Assert.DoesNotContain(Canary, body);
    }
}
```

Tes ini tidak peduli pintu mana yang bocor. Pertanyaannya cuma satu: apakah yang saya kirim
dikembalikan kepada saya?

Pemeriksaan status 400 bukan hiasan. Tanpa itu, rute yang salah ketik mengembalikan 404,
penandanya tentu tidak ada di sana, dan tes lolos tanpa memeriksa apa pun. Itu bentuk
"hijau yang tidak menguji apa-apa" yang sama dengan catatan 16 dan 17.

## Yang ditulis di CLAUDE.md

Tiga kalimat, masing-masing dengan alasannya:

- Pesan error hanya boleh menyebut metadata struktural (nama field, indeks baris, kode
  error), karena nilai kiriman pengguna bisa berisi data pribadi.
- Default framework ikut dihitung. Pesan model binding sudah diganti di `Program.cs`;
  jangan dikembalikan ke bawaan.
- Rute baru yang menerima enum atau angka dari query wajib masuk ke
  `ValidationReflectionGuardTests`.

Kalimat kedua yang paling sering hilang. Tanpa itu, agent yang merapikan `Program.cs` akan
melihat dua baris yang "hanya mengganti teks" dan menghapusnya dengan niat baik.

Pertanyaan yang sekarang saya pakai untuk aturan semacam ini: siapa lagi yang bisa
melanggarnya selain kode yang saya tulis? Kalau jawabannya framework, aturan itu butuh tes
di batas terluar, bukan review atas diff.
