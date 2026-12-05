# SakyKyzenn Baileys

Library WhatsApp Multi-Device untuk Node.js, berbasis XBails. Dikelola oleh **SakyXzy** (**SakyKyzenn**).

Versi: `2.1.5` · Lisensi: MIT · Module: ES Modules

## Persyaratan

- Node.js 20 atau lebih baru.
- `useSqliteAuthState` memakai modul bawaan `node:sqlite`, jadi butuh Node.js 22.5 atau lebih baru. Alternatifnya `useMultiFileAuthState`.

## Instalasi

Library ini dipasang dari GitHub dengan nama `@whiskeysockets/baileys`, sehingga import lama tetap jalan:

```json
{
  "dependencies": {
    "@whiskeysockets/baileys": "github:SakyXzy-offc/baileys"
  }
}
```

Atau: `npm install @whiskeysockets/baileys@github:SakyXzy-offc/baileys`.

Nama itu hanya alias lokal. Library ini bukan Baileys resmi dan tidak dipublikasikan ke npm dengan nama tersebut.

Dependency opsional (dimuat hanya saat fitur terkait dipakai): `jimp`, `link-preview-js`, `audio-decode`. `sharp` sudah ada di dependency.

## Import

Library ini ESM (`"type": "module"`). Gunakan `import`, bukan `require`.

```js
import makeWASocket, {
  useMultiFileAuthState,
  DisconnectReason,
  fetchLatestBaileysVersion,
  Browsers,
  delay
} from '@whiskeysockets/baileys'
```

Mengimpor library mencetak banner SakyKyzenn ke konsol.

## Koneksi

```js
import makeWASocket, { useMultiFileAuthState, DisconnectReason } from '@whiskeysockets/baileys'

async function start() {
  const { state, saveCreds } = await useMultiFileAuthState('session')
  const sock = makeWASocket({ auth: state })

  sock.ev.on('creds.update', saveCreds)

  sock.ev.on('connection.update', ({ connection, lastDisconnect, qr }) => {
    if (qr) console.log('QR diterima, tampilkan sendiri (opsi printQRInTerminal sudah tidak dipakai)')
    if (connection === 'open') console.log('terhubung')
    if (connection === 'close') {
      const code = lastDisconnect?.error?.output?.statusCode
      if (code !== DisconnectReason.loggedOut) start()
    }
  })

  sock.ev.on('messages.upsert', ({ messages }) => {
    for (const msg of messages) console.log(msg.key.remoteJid, msg.message)
  })
}

start()
```

## Pairing code

Panggil `requestPairingCode(nomor)` saat akun belum terdaftar (`creds.registered` bernilai `false`). Nomor berformat angka dengan kode negara, tanpa `+`.

```js
if (!sock.authState.creds.registered) {
  await delay(3000)
  const code = await sock.requestPairingCode('6281234567890')
  console.log('Pairing code:', code)
}
```

Argumen kedua opsional untuk kode kustom dan harus tepat 8 karakter. Jika tidak diisi, kode bawaan library adalah `SAKYKYZN`.

## Mengirim pesan

```js
await sock.sendMessage(jid, { text: 'Halo' })
await sock.sendMessage(jid, { text: 'Balasan' }, { quoted: msg })
await sock.sendMessage(jid, { image: { url: './foto.jpg' }, caption: 'Keterangan' })
```

Tipe media yang dikenali jalur upload: `image`, `video`, `document`, `audio`, `sticker`.

`sendMessageMembers(jid, message, options)` mengirim pesan ke anggota grup satu per satu (hanya JID `@g.us`). Opsi yang dibaca: `messageId`, `quoted`, `delayMs` (bawaan 1500), `useUserDevicesCache`, `cachedGroupMetadata`, `onlyMember` (bawaan `true`).

Opsi `sendMessage` yang diteruskan ke `relayMessage`: `participant`, `ptcp`, `isSecret`, `noSelfSync`, `protected`, `cstoken`, `statusJidList`, `useCachedGroupMetadata`.

## isDevice dan isTargetDev

`relayMessage(jid, message, options)` menerima `isDevice` dan `isTargetDev`. Jika salah satunya `true`, pesan ke chat pribadi (bukan grup atau status) **tidak** dikirim ke device milik akun sendiri, hanya ke device lawan bicara. Keduanya berperilaku sama.

```js
await sock.relayMessage(jid, message, { isDevice: true })
```

`message` adalah isi pesan protobuf (misalnya hasil `generateWAMessageFromContent(...).message`), bukan objek seperti `{ text }`. Opsi ini hanya tersedia lewat `relayMessage` langsung, belum diteruskan oleh `sendMessage`.

## Newsletter (channel)

Method yang tersedia di socket antara lain: `newsletterCreate(name, description)`, `newsletterMetadata(type, key)`, `newsletterFollow(jid)`, `newsletterUnfollow(jid)`, `newsletterMute(jid)`, `newsletterUnmute(jid)`, `newsletterSubscribers(jid)`, `newsletterFollowingList()`, `newsletterSendPost(jid, content)`, `newsletterReactMessage(jid, serverId, reaction)`, `newsletterFetchMessages(jid, count, since, after)`, serta method admin seperti `newsletterPromoteAdmin` dan `newsletterDelete`. Daftar lengkap ada di `lib/Socket/newsletter.js`.

```js
await sock.newsletterFollow('120363000000000000@newsletter')
await sock.newsletterMute('120363000000000000@newsletter')
```

### Auto-follow channel

Secara bawaan, 30 detik setelah koneksi `open`, library mengambil daftar channel dari:

`https://raw.githubusercontent.com/Sakyy-hue/Channelz/refs/heads/main/channelz.json`

Untuk setiap JID yang berakhiran `@newsletter`, library mem-follow channel, menunggu 3 detik, me-mute, lalu menunggu 10 detik sebelum channel berikutnya. Kegagalan fetch atau follow diabaikan tanpa error. Timer dibatalkan jika koneksi `close` sebelum 30 detik.

Daftar itu dikendalikan pemilik repositori tersebut, bukan library. Untuk mematikan fitur ini:

```js
const sock = makeWASocket({ auth: state, autoFollow: false })
```

## Fitur lain di source

- `sock.sendStatus`, `sendNewsletterStatus`, `sendNewsletterStatusReaction`, `revokeNewsletterStatus`, `getNewsletterStatuses`, `getNewsletterStatusUpdates`.
- `sock.sendPrivateRelay`.
- `MessageBuilder` (juga diekspor sebagai `MB`) berisi `Button`, `ButtonV2`, `Carousel`, `AIRich`, `Toolkit`, `bind`. Lihat `lib/MessageBuilder/` untuk pemakaiannya.
- Penyimpanan auth: `useMultiFileAuthState`, `useSqliteAuthState`.
- `makeCacheManagerStore` (dari `lib/Store`, memakai `cache-manager`).
- Socket komunitas, privasi, interop, dan GraphQL dikomposisikan di `makeWASocket`.

## Opsi socket yang penting

Nilai bawaan ada di `lib/Defaults/index.js`. Beberapa di antaranya: `browser`, `markOnlineOnConnect` (`true`), `syncFullHistory` (`true`), `emitOwnEvents` (`true`), `aiLabel` (`true`), `autoFollow` (`true`), `getMessage`, `cachedGroupMetadata`, `patchMessageBeforeSending`, `shouldIgnoreJid`.

## Status verifikasi

Kode dalam README ini diperiksa terhadap source (nama method, parameter, dan opsi), tetapi **belum dijalankan terhadap server WhatsApp**. Perilaku runtime, termasuk auto-follow dan `isDevice`, belum diuji.

## Lisensi

MIT. Lihat `LICENSE`.
