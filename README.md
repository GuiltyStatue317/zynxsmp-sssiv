# SSSIVCore — RPG Uniforms & Combat Physiology System

**SSSIVCore** adalah plugin RPG *survival-combat* untuk server **PaperMC 1.21.11+** dengan dukungan penuh lintas-platform (**Java Edition & Bedrock Edition** melalui **Geyser + Floodgate**).

Plugin ini menghadirkan sistem seragam bertingkat (*SD, SMP, SMA, Sans SMP Season 4*) lengkap dengan mekanik fisiologi tempur (*Viscosity*, *Deferred Damage*, *Containment Breach*, *Bleeding*, *Laceration*, dan *Coagulation*), menu UI interaktif, custom sound effects, serta **Custom BossBar HUD** untuk Java maupun Bedrock.

---

## Fitur Utama

* **4 Jenjang Seragam + Sepatu Adaptif:**
  * **SD, SMP, SMA, & Sans SMP Season 4 (`AKADEMI`)** dengan bonus set lengkap dan statistik unik tiap item.
  * **Sepatu Hitam Sekolah (`UNIVERSAL`)** yang otomatis menyesuaikan nilai *Viscosity* berdasarkan jenjang seragam yang dipakai.
* **Sistem Fisiologi Tempur:**
  * **Viscosity:** Menahan sebagian persentase *damage* tempur menjadi *Deferred Damage* + ketahanan suhu terhadap *Powder Snow*.
  * **Deferred Damage:** *Damage* tertunda yang dicicil `1 HP/detik` (dapat dibersihkan secara instan dengan meminum *Milk Bucket*).
  * **Containment Breach:** Melepas atau mencampur seragam saat masih menyimpan *Deferred Damage* akan memicu hitung mundur kebocoran yang meledak dalam `5 detik`.
  * **Bleeding & Laceration (Tier I–III):** Serangan beruntun memicu pendarahan yang terus meningkat tingkat keparahannya jika pemain terus menerima *damage*.
  * **Coagulation:** Berdiri diam selama `3 detik` atau masuk ke dalam *Powder Snow* akan membekukan darah dan menyembuhkan pendarahan secara bertahap.
* **Sistem Progresi & Ujian Aktivasi:**
  * Syarat *playtime* dan *advancement* kumulatif untuk membuka resep serta memakai seragam.
  * **Ujian Aktivasi:** Pemain wajib menahan sejumlah *damage* tempur tanpa mati untuk mengaktifkan statistik seragam secara permanen.
* **Dukungan Lintas-Platform (Java & Bedrock):**
  * **Java Edition:** Custom Bitmap Font BossBar HUD, animasi *Death Annihilation*, dan Paper Native Dialog UI (`/sssiv rpg`).
  * **Bedrock Edition (Geyser/Floodgate):** Custom JSON UI BossBar bergaya RPG terpisah per efek, Cumulus Form UI interaktif, dan custom 3D armor attachables.

---

## Persyaratan Server

* **Server Software:** PaperMC `1.21.11` atau lebih baru (Java 21).
* **Dukungan Bedrock (Opsional):**
  * [Geyser-Spigot](https://geysermc.org) (versi terbaru untuk 1.21.11+)
  * [Floodgate](https://geysermc.org) (wajib agar UI & HUD Bedrock terdeteksi otomatis)

## Panduan Instalasi & Setup

### 1. Instalasi Plugin Utama (`SSSIVCore.jar`)
1. Unduh file **`SSSIVCore-x.x.x.jar`** dari halaman **Releases**.
2. Letakkan file tersebut ke dalam folder `plugins/` server PaperMC kamu.
3. Jalankan atau *restart* server agar folder `plugins/SSSIVCore/` dan file `config.yml` dibuat secara otomatis.
4. Buka `plugins/SSSIVCore/config.yml`, lalu pastikan `progression.testing-bypass` diatur ke **`false`** untuk mode bermain normal (atau `true` jika ingin menguji semua seragam tanpa syarat).
5. Jalankan `/sssiv reload` di console atau dalam game.

---

### 2. Setup Resource Pack — Java Edition (GitHub Direct Link)
1. Salin tautan unduhan langsung (*Direct Download URL*) file **Java Resource Pack (`.zip`)** dari halaman GitHub Releases / repositori proyek ini.
2. Pastikan kamu juga menyalin kode hash **SHA-1** yang tertera pada deskripsi rilis (atau cek manual via PowerShell: `Get-FileHash NamaFilePack.zip -Algorithm SHA1`).
3. Buka file **`server.properties`** di folder utama server, lalu isi konfigurasi berikut:
   ```properties
   resource-pack=https://github.com
   resource-pack-sha1=MASUKKAN_HASH_SHA1_DISINI
   require-resource-pack=true
   ```
   *(Catatan: Jika menggunakan tautan dari `https://githubusercontent.com`, pastikan mengarah langsung ke file `.zip` mentahnya).*
4. *Restart* server agar pemain Java otomatis mengunduh aset item, suara, dan ikon HUD.

---

### 3. Setup Resource Pack & Mapping — Bedrock Edition (Geyser)
Jika server kamu mendukung pemain Bedrock melalui Geyser:

1. **Pasang Resource Pack Bedrock:**
   * Unduh file **`SSSIV-Bedrock-Pack.mcpack`** dari halaman Releases.
   * Salin file `.mcpack` tersebut ke dalam folder:
     `plugins/Geyser-Spigot/packs/`
2. **Pasang Custom Item Mapping:**
   * Unduh file **`sssiv_geyser_mappings.json`**.
   * Salin file `.json` tersebut ke dalam folder:
     `plugins/Geyser-Spigot/custom_mappings/`
3. **Verifikasi Nomor `CustomModelData`:**
   * Pastikan nilai `bedrock.custom-model-data-offset` di `plugins/SSSIVCore/config.yml` tetap **`7419000`** (kecuali jika kamu juga mengubah ID di dalam `sssiv_geyser_mappings.json`).
4. *Restart* server (atau jalankan `/geyser reload`) agar Geyser memuat tekstur seragam, suara lokal, dan tampilan BossBar RPG kustom untuk pemain Bedrock.

---

## Daftar Perintah & Permissions

| Perintah | Deskripsi | Permission |
| :--- | :--- | :--- |
| `/sssiv rpg [effects\|uniforms\|survival]` | Membuka ensiklopedia interaktif RPG & katalog seragam | Semua Pemain |
| `/sssiv status` | Melihat statistik seragam & kondisi fisiologi tubuh saat ini | Semua Pemain |
| `/sssiv toggle` | Mengaktifkan atau menonaktifkan sistem RPG secara global | `sssiv.admin` |
| `/sssiv give <pemain> <id_seragam>` | Memberikan potongan seragam kustom ke pemain | `sssiv.admin` |
| `/sssiv activate <pemain> <SD\|SMP\|SMA\|AKADEMI\|ALL>` | Meluluskan ujian aktivasi jenjang seragam secara instan | `sssiv.admin` |
| `/sssiv deactivate <pemain> <SD\|SMP\|SMA\|AKADEMI\|ALL>` | Mencabut status kelulusan jenjang seragam pemain | `sssiv.admin` |
| `/sssiv reload` | Memuat ulang konfigurasi `config.yml` dan memperbarui lore item | `sssiv.admin` |

### Permission Tambahan
* `sssiv.admin` — Akses penuh ke seluruh perintah admin dan menu editor `config.yml` di dalam game.
* `sssiv.bypass` — Mengabaikan syarat *playtime*, *advancement*, dan *Ujian Aktivasi* khusus untuk pemain/staf tertentu.
