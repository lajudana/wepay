PayPal Checkout v6 dalam iframe

Simpan panduan ini di docs/paypal-iframe-sandbox.md. Untuk menyimpan demo yang boleh diuji bersama kod projek, import contoh rasmi PayPal ke examples/paypal-iframe/.

```bash

|Komponen                                                |Alamat tempatan        |
|--------------------------------------------------------|-----------------------|
|Halaman merchant                                        |`http://localhost:3001`|
|Halaman PayPal dalam iframe                             |`http://localhost:3000`|
|API Node.js untuk client token, create order dan capture|`http://localhost:8080`|
```

- Vite pada port 3000 memproksi permintaan /paypal-api ke backend. Contoh ini menggunakan iframe dengan sekatan pelayar dan akaun PayPal Sandbox untuk transaksi ujian.

## Import demo ke repo

- Jalankan dari root checkout repo sedia ada. Folder examples/paypal-iframe/ perlu belum wujud. Import ini membawa satu snapshot lengkap daripada repo contoh PayPal, termasuk lesen, backend dan contoh lain yang dikongsi.

```javascript

(
  set -eu
  git rev-parse --is-inside-work-tree >/dev/null
  cd "$(git rev-parse --show-toplevel)"
  demo_dir=examples/paypal-iframe
  if [ -e "$demo_dir" ]; then
    printf '%s\n' "Folder sudah wujud: $demo_dir" >&2
    exit 1
  fi

  paypal_tmp=$(mktemp -d)
  git clone --depth 1 https://github.com/paypal-examples/v6-web-sdk-sample-integration.git "$paypal_tmp/source"
  git -C "$paypal_tmp/source" archive --format=tar -o "$paypal_tmp/paypal.tar" HEAD
  mkdir -p "$demo_dir"
  tar -xf "$paypal_tmp/paypal.tar" -C "$demo_dir"
  git -C "$paypal_tmp/source" rev-parse HEAD > "$demo_dir/UPSTREAM_COMMIT"
  rm -r -- "$paypal_tmp"
)
```

```sh
git archive menyalin fail yang dijejak Git. SHA dalam UPSTREAM_COMMIT merekodkan versi yang diimport.
```

# Isi kelayakan Sandbox dan jalankan demo

- Gunakan Node.js 24 untuk langkah ini. Dapatkan kelayakan aplikasi melalui PayPal Developer Dashboard. Dari root repo, jalankan:

```bash

git check-ignore -v examples/paypal-iframe/.env
cd examples/paypal-iframe
cp -i .env.sample .env
nano .env
```

## Pastikan git check-ignore memaparkan peraturan yang mengabaikan .env sebelum mengisi nilai. Simpan Client Secret dalam .env backend dan commit .env.sample yang kosong.

##### `PAYPAL_SANDBOX_CLIENT_ID=client_id_sandbox_anda`
##### `PAYPAL_SANDBOX_CLIENT_SECRET=client_secret_sandbox_anda`

- Jalankan setiap blok dalam sesi terminal berasingan. Mulakan kedua-duanya dari root repo utama.

## Terminal 1 — API PayPal

```bash

cd examples/paypal-iframe/server/node
npm ci
npm start
```

## Terminal 2 — halaman merchant dan iframe

```sh
cd `examples/paypal-iframe/client/components/paypalPayments/oneTimePayment/html/src/advanced/sandboxedIframe`
npm install
npm start
```

```tsx

Buka halaman merchant pada peranti yang menjalankan demo. Jika demo berjalan pada EC2, gunakan SSH local port forwarding untuk port 3001 dan 3000 daripada peranti yang membuka halaman. Port 8080 kekal sebagai sambungan dari Vite ke backend pada EC2. Pastikan terminal menunjukkan port asal kerana origin mesej dan URL iframe bergantung pada port tersebut.
```

***Semak sebelum commit***

```bash

git add -- examples/paypal-iframe/
git status --short
git diff --cached --name-only
```

 *Semak bahawa senarai staged hanya mengandungi perubahan yang anda mahu commit dan .env sebenar tiada dalam senarai. Kemudian jalankan git commit -m `Add PayPal iframe sandbox exampe`*

## `Jika disambungkan kepada laman sebenar`

```bash

##### • Gunakan origin HTTPS yang berasingan untuk halaman merchant dan iframe. Pada merchant, tetapkan frame-src kepada origin iframe. Pada respons HTTP iframe, tetapkan frame-ancestors kepada origin merchant yang dibenarkan. X-Frame-Options: SAMEORIGIN pada respons iframe bercanggah dengan embed merchant cross-origin.
```

```bash

##### • Semak event.origin, event.source dan struktur mesej. Tetapkan targetOrigin yang tepat untuk postMessage dan guna textContent jika mesej perlu dipaparkan dalam UI.
```

```bash

##### • Kira amaun di server dan sahkan transaksi serta status capture COMPLETED pada backend sebelum menandakan invois sebagai dibayar. Mesej iframe berfungsi sebagai maklum balas UI.
```

[Panduan PayPal · README contoh iframe · MDN frame-ancestors](https://github.com/paypal-examples/v6-web-sdk-sample-integration.git/)