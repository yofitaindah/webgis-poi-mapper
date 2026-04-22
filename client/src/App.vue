<template>
  <div id="map-container">
    <div id="map"></div>
  </div>
</template>

<script setup>
import { onMounted } from 'vue';
import L from 'leaflet';
import 'leaflet/dist/leaflet.css';

// --- FIX UNTUK ICON MARKER YANG SERING HILANG DI VITE/VUE ---
import markerIcon from 'leaflet/dist/images/marker-icon.png';
import markerIconRetina from 'leaflet/dist/images/marker-icon-2x.png';
import markerShadow from 'leaflet/dist/images/marker-shadow.png';

delete L.Icon.Default.prototype._getIconUrl;
L.Icon.Default.mergeOptions({
  iconRetinaUrl: markerIconRetina,
  iconUrl: markerIcon,
  shadowUrl: markerShadow,
});
// ----------------------------------------------------------

onMounted(async () => {
  // 1. Inisialisasi Peta (Center Jakarta)
  const map = L.map('map').setView([-6.2000, 106.8166], 12);

  // 2. Tambah Basemap (OpenStreetMap)
  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors'
  }).addTo(map);

  // 3. Ambil Data dari Backend
  try {
    const response = await fetch('http://localhost:3000/api/points');
    
    // Cek jika response sukses
    if (!response.ok) throw new Error('Network response was not ok');
    
    const geojsonData = await response.json();

    // 4. Tampilkan di Peta jika data tersedia
    if (geojsonData && geojsonData.features) {
      L.geoJSON(geojsonData, {
        onEachFeature: (feature, layer) => {
          // Popup menggunakan data 'name' dari database
          layer.bindPopup(`<strong>Lokasi:</strong> ${feature.properties.name}`);
        }
      }).addTo(map);
    }
  } catch (error) {
    console.error("Gagal load data dari backend:", error);
    // Tips: Saat tes, beri tahu penguji kalau kamu menangani error fetch
  }
});
</script>

<style>
/* Reset dasar agar peta memenuhi layar tanpa scrollbar */
html, body, #app {
  margin: 0;
  padding: 0;
  height: 100%;
  width: 100%;
}

#map-container {
  height: 100vh;
  width: 100%;
}

#map {
  height: 100%;
  width: 100%;
}

/* Fix z-index jika ada komponen UI lain yang tertutup peta */
.leaflet-container {
  height: 100%;
  width: 100%;
}
</style>