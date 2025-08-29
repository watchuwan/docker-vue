# Dokumentasi Docker: Project kosan-rafif

## 1. Prasyarat

- Pastikan sudah menginstall:
  - Docker
  - Docker Compose

## 2. Struktur Direktori Penting

- `Dockerfile` (root dan di dalam `kosan-rafif/`)
- `docker-compose.yml`
- `docker/nginx/default.conf`
- Source code aplikasi di `kosan-rafif/`

## 3. Setup Docker

### a. Build dan Jalankan Container

Jalankan perintah berikut di terminal pada direktori `kosan-rafif`:

```bash
docker-compose up --build -d
```

- `--build`: membangun ulang image jika ada perubahan.
- `-d`: menjalankan container di background.

### b. Mengecek Status Container

```bash
docker-compose ps
```

### c. Melihat Log Container

```bash
docker-compose logs app
docker-compose logs nginx
```

## 4. Konfigurasi Docker

### a. Dockerfile

- Mendefinisikan image untuk aplikasi (PHP, Node.js, dsb).
- Contoh instruksi: install dependencies, copy source code, expose port.

### b. docker-compose.yml

- Mendefinisikan service:
  - `app`: aplikasi utama (Laravel + Node.js)
  - `nginx`: web server
  - `db`: database (jika ada)
- Contoh konfigurasi:
  - Volume untuk sinkronisasi file
  - Port mapping (misal: 8000:80 untuk nginx)
  - Environment variables

### c. Konfigurasi Nginx

- File: `docker/nginx/default.conf`
- Mengatur routing ke aplikasi Laravel dan asset frontend.

### d. Database

- Jika menggunakan SQLite, file ada di `database/database.sqlite`.
- Untuk MySQL/Postgres, tambahkan service di `docker-compose.yml`.

### e. Vite Host

- Untuk development frontend dengan Vite, pastikan Vite dijalankan dengan host `0.0.0.0` agar dapat diakses dari luar container.
- Contoh konfigurasi di `vite.config.ts`:

```js
export default defineConfig({
  server: {
    host: '0.0.0.0',
    port: 5173,
  },
});
```
- Pastikan port Vite (misal 5173) di-expose di `docker-compose.yml`.

## 5. Build Frontend

Jalankan perintah berikut di dalam container app:

```bash
docker-compose exec app npm install
docker-compose exec app npm run build
```

## 6. Migrasi & Seeder Database

Jalankan perintah berikut di dalam container app:

```bash
docker-compose exec app php artisan migrate
docker-compose exec app php artisan db:seed
```

## 7. Testing

Jalankan perintah berikut di dalam container app:

```bash
docker-compose exec app php artisan test
```

## 8. Shutdown

Untuk menghentikan semua container:

```bash
docker-compose down
```

---

Dokumentasi ini mencakup setup, konfigurasi, dan pengaturan Vite host agar dapat diakses dari luar container.
