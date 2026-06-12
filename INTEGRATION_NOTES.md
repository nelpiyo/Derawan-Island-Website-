# Derawan Island — Adventure Game Integration

## Masalah yang diselesaikan
Website utama (`derawan-island-main`) dan website game (`derawan-island-adventure-main`) sama-sama berbasis Vite + React + TypeScript, tetapi game berjalan fullscreen dengan canvas, audio, keyboard input, dan CSS global `overflow: hidden`. Karena itu, source game tidak disalin langsung ke website utama agar tidak merusak layout semi-parallax.

## Solusi yang diterapkan
Game 2D pixel diintegrasikan ke website utama melalui halaman baru:

```text
/adventure
```

Halaman tersebut menampilkan game yang sudah deploy di Vercel melalui iframe:

```text
https://derawan-island-adventure-pi.vercel.app/
```

## File yang ditambahkan/diubah

### Ditambahkan
- `src/components/AdventureGameEmbed.tsx`
- `src/pages/Adventure.tsx`
- `vercel.json`
- `.env.example`
- `INTEGRATION_NOTES.md`

### Diubah
- `src/App.tsx`
- `src/components/Navigation.tsx`
- `src/pages/Play.tsx`
- `src/i18n/dictionaries/id.ts`
- `src/i18n/dictionaries/en.ts`
- `package-lock.json` disinkronkan ulang agar `npm ci` dapat berjalan.

## Environment variable opsional
Jika URL deploy game berubah, tambahkan environment variable berikut di Vercel project website utama:

```env
VITE_ADVENTURE_GAME_URL=https://url-game-baru.vercel.app/
```

Jika tidak diisi, sistem otomatis memakai fallback:

```text
https://derawan-island-adventure-pi.vercel.app/
```

## Catatan deploy
File `.env` asli tidak disertakan dalam ZIP ini untuk keamanan. Pastikan environment variable Supabase dari project lama tetap dimasukkan ke Vercel:

```env
VITE_SUPABASE_PROJECT_ID=
VITE_SUPABASE_PUBLISHABLE_KEY=
VITE_SUPABASE_URL=
```

## Validasi build
Build sudah diuji dengan:

```bash
npm ci --ignore-scripts --no-audit --no-fund
npm run build
```

Hasil: build berhasil. Warning yang muncul hanya warning ukuran bundle dan data Browserslist, bukan error.
