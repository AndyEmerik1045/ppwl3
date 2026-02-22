# ppwl3

To install dependencies:

```bash
bun install
```

To run:

```bash
bun run index.ts
```

This project was created using `bun init` in bun v1.3.8. [Bun](https://bun.com) is a fast all-in-one JavaScript runtime.


Prak.2: Tailwind v3 biasanya pergi ke tab "config" untuk mengubah file, sedangkan Tailwind v4 cukup menggunakan direktif @theme langsung didalam file CSS-nya. Tailwind v3 mendefinisikan array content: [...] unutk memberi tahu Tailwind file mana saja yang perlu fipindai agar class CSS-nya tidak terhapus, sedangkan Tailwind v4 tidak memerlukan pengaturan content lagi karena sudah dikonfigurasi secar otomatis dengan mendeteksi semua class yang digunakan di tab html.

Prak.6: komponen yang akan terpengaruhh adalah content area dimana warna backgroudnnya akan mengisi seluruh ruang, dan area padding diaman warna background elemen akan meluas hingga ke area padding. Ruang kosong di antara konten dan border juga akan berwarna biru.