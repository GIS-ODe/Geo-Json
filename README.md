# 🗺️ Data GeoJSON Jalan Sekitar Blok 8 Sarijadi - Bandung

## 📌 Deskripsi
Repository ini berisi data **GeoJSON** yang merepresentasikan beberapa ruas jalan di sekitar **Blok 8 Sarijadi**, Bandung.  
Setiap jalan direpresentasikan dalam bentuk **LineString** dengan koordinat lintang dan bujur yang menunjukkan arah jalan dari titik awal hingga akhir.

---

## 🧩 Struktur Data GeoJSON
File `jalan.geojson` menggunakan format **FeatureCollection**, di mana setiap ruas jalan direpresentasikan sebagai `Feature` bertipe `LineString`.

Contoh struktur data:

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "nama_jalan": "Jalan Sariasih"
      },
      "geometry": {
        "type": "LineString",
        "coordinates": [
          [107.57561307860561, -6.87488924289687],
          [107.5783545084019, -6.8760854445059465]
        ]
      }
    }
  ]
}
```

---

## 🧭 Visualisasi
Data GeoJSON ini telah diuji menggunakan [geojson.io](https://geojson.io) dan berhasil ditampilkan dengan benar tanpa error.  
Kamu dapat membuka file `.geojson` ini langsung di situs tersebut untuk melihat garis jalan secara interaktif.

---

## 💾 Penyimpanan di MongoDB
Setiap jalan disimpan dalam satu dokumen MongoDB dengan struktur berikut:

```json
{
  "nama_jalan": "Jalan Sariasih",
  "geometry": {
    "type": "LineString",
    "coordinates": [
      [107.575613, -6.874889],
      [107.578354, -6.876085]
    ]
  }
}
