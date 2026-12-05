# Patch lokal di atas Elaina Baileys 1.4.12

- `src/Socket/messages-send.js` → `getMediaType` sekarang mengenali `ptvMessage`
  (return `'video'`). Tanpa ini PTV ke channel/newsletter jatuh ke type `text`.
  Kalau di channel tidak tampil bulat, ganti `'video'` jadi `'ptv'`.
