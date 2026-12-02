# manabi-data

Paket data offline untuk aplikasi Manabi (rekaman suara VOICEVOX).
Aplikasi mengunduh `pack/pack.json` lalu setiap `pack/audio-N.zip` lewat menu **Akun > Data offline**.

Dibuat dengan `python3 tool/make_pack.py audio pack/` di repo aplikasi.

Suara: VOICEVOX:冥鳴ひまり, VOICEVOX:玄野武宏, VOICEVOX:No.7, VOICEVOX:春日部つむぎ, VOICEVOX:青山龍星 (https://voicevox.hiroshiba.jp/)

## Suara online (tanpa paket)

Folder `audio/` berisi file suara satu per satu (`<kunci>.mp3`). Kalau paket belum diunduh,
aplikasi mengambil satu file saat suara itu diputar, lalu menyimpannya di HP supaya tidak
mengambil kuota lagi.
