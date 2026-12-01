# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Projek

Website jualan (sales page) bernama **kelaslah**.

- **Nama website:** kelaslah
- **Produk:** kelas video yang mengajar cara membuat video animasi menggunakan AI (Claude Code), dengan skill kelaslah dan ElevenLabs
- **Harga:** RM49
- **Penghantaran:** kelas video, ditonton di dalam website
- **Sasaran pembeli:** pemilik bisnes kecil di Malaysia, umur 25–45

## Gaya bahasa

- Bahasa Melayu santai tapi profesional.
- Ayat pendek.

## Peraturan kandungan (wajib)

- Jangan reka testimoni.
- Jangan reka statistik atau angka jualan.
- Tiada janji pendapatan atau hasil kewangan.

Kalau perlukan testimoni, angka atau bukti sosial, letak placeholder yang jelas (contoh: `<!-- TODO: testimoni sebenar -->`) dan minta pengguna sediakan maklumat sebenar.

## Teknikal

- Website statik: HTML, CSS dan JavaScript biasa sahaja. Tiada framework, tiada build step.
- Mesra telefon (mobile-first).
- Laju dibuka: elakkan library berat, minimumkan JS, optimumkan imej.

## Struktur fail

- `copy.md` — sumber teks salepage. Ubah teks di sini dahulu, kemudian salin ke HTML.
- `index.html` — salepage satu halaman. HTML + CSS dalam satu fail, JS kecil sebaris untuk video YouTube "lite" (imej dulu, iframe bila ditekan).
- `terima-kasih.html` — halaman selepas bayaran berjaya (`noindex`). Butang muat turun ke `dl/modul-kelaslah-e31f6ff99269db05.pdf` (nama rawak supaya sukar diteka) dan butang WhatsApp sokongan. Token warna sama seperti `index.html`.

## Nota index.html

- Warna dalam token `:root` (`--brand` dll). Warna jenama kelaslah: kuning `#ffcf3f` (`--brand`), atas tema gelap.
- Semua butang beli ada `data-cta` (hero, bukti, harga, penutup, sticky). Pautan sementara `#harga` — ganti dengan pautan checkout sebenar.
- Bar melekat (`.sticky`) hanya muncul bawah 960px.

## Preview

Buka `index.html` terus dalam browser. Tiada build step. Semak lebar 390px dahulu, kemudian desktop.
