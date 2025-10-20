# 🗺️ Data GeoJSON Jalan Sekitar Blok 8 Sarijadi - Bandung

## 📌 Deskripsi
Repository ini berisi data **GeoJSON** berupa kumpulan ruas jalan (LineString) di sekitar **Blok 8 Sarijadi**, meliputi area **Sariasih dan Sarimanah**, Kecamatan Sukasari, Kota Bandung.  
Data ini dapat digunakan untuk visualisasi peta, sistem informasi geografis (SIG), maupun disimpan dalam database **MongoDB** melalui backend berbasis **Go Fiber**.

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
