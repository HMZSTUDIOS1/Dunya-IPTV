# 📺 Dunya-IPTV

M3U ve HLS (`.m3u8`) canlı TV yayınlarını Android cihazlarda yüksek performans, minimum bellek kullanımı ve donmasız (low-latency) bir şekilde oynatmak amacıyla geliştirilmiş özel medya oynatıcı.

---

## 🎯 Kullanım Amacı

**Dunya-IPTV**, hantal, karmaşık ve reklama boğulmuş standart IPTV uygulamalarına alternatif olarak tasarlanmış hafif (lightweight) ve hızlı bir Android uygulamasıdır. 

Uygulamanın temel amacı; uzaktan alınan M3U yayın listelerini otomatik kategorize ederek kullanıcıya sunmak, kanal arama ve favorilere ekleme süreçlerini olabildiğince pratik hale getirmek ve **Media3 (ExoPlayer)** altyapısı sayesinde canlı yayın gecikmesini (buffer) minimum seviyede tutarak akıcı bir izleme deneyimi sağlamaktır.

---

## ✨ Öne Çıkan Özellikler

* ⚡ **Düşük Gecikme (Low-Latency):** Özel ExoPlayer konfigürasyonu ile canlı yayınlarda minimum tamponlama ve hızlı kanal geçişleri.
* 📑 **Otomatik M3U Parsing:** Playlist dosyalarındaki `#EXTINF` etiketlerini ayrıştırarak kanal adı, kategori (`group-title`) ve akış bağlantılarını otomatik listeleme.
* 🔍 **Anlık Arama & Filtreleme:** Kategorilere göre liste daraltma ve kanal adı üzerinden anında arama yapabilme.
* ⭐ **Favori Sistemi:** Sık izlenen kanalları yerel hafızaya kaydedip tek tıkla erişim sağlama.
* 🎨 **Sade ve Hafif Arayüz:** Düşük donanımlı Android cihazlarda dahi kasmadan çalışan optimize UI yapısı.

---

## 🛠️ Teknik Mimari & Teknolojiler

* **Dil:** Kotlin
* **Medya Motoru:** AndroidX Media3 (ExoPlayer - HLS / m3u8 desteği)
* **Asenkron Yapı:** Kotlin Coroutines
* **Ağ İşlemleri:** OkHttp
* **Veri Saklama:** SharedPreferences / Room Database

---

## 🔒 Lisans & Kullanım Koşulları

Bu proje **kapalı kaynaklı (proprietary)** bir yazılımdır. Tüm hakları saklıdır.

* Kaynak kodların, görsellerin veya derlenmiş çıktıların (APK/AAB) izinsiz kopyalanması, çoğaltılması, dağıtılması, tersine mühendislik (Reverse Engineering) işlemine tabi tutulması veya değiştirilmesi kesinlikle yasaktır.
* Detaylı bilgi için repository içerisinde bulunan `LICENSE.txt` dosyasını inceleyebilirsiniz.

---
*Copyright © 2026 Dunya-IPTV. All rights reserved.*
