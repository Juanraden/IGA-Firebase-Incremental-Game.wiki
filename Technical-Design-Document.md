# [Incremental Game]
<br>

##  Content version history

Time | Ver | Author | Changes
--- | --- | --- | ---
04-01-2022 | 0.0 | Juan | Initial Document

<br>

## 1 Introduction
Incremental Game merupakan game *idle clicker* di mana pemain menekan layar smartphone mereka untuk mendapatkan koin yang dapat digunakan untuk membeli sesuatu di dalam game. Game ini juga disebut *idle* game ini dapat memperoleh koin secara otomatis sehingga pemain dapat bersantai ketika memainkan game ini. Barang yang dapat dibeli di game ini antara lain peningkatan jumlah koin yang didapat per klik maupun peningkatan jumlah koin yang diperoleh game secara otomatis.

### 1.1 Purpose & Objective
Incremental Game ditargetkan untuk pemain casual, terutama penggemar game *mobile* ringan yang dapat dimainkan disela-sela aktivitas para pemain.
Target utama dalam game ini adalah untuk mengumpulkan koin sebanyak mungkin dan membeli semua barang di dalam game yang dapat dibeli. Pemain mengumpulkan koin untuk membeli *upgrade* yang meningkatkan penghasilan koin per klik maupun otomatisnya sehingga pemain dapat membeli *upgrade* yang lebih tinggi dan seterusnya hingga semua barang terbeli.

<br>

### 1.2 Project Scope
Pada game ini akan diimplementasikan fitur - fitur berikut :
* Auto collect system
* Incremental tap
* Upgrade level
* Unlock resources
* Achievement
* Save/Load user progress lokal
* Save/Load user progress cloud

<br>

## 2 Technical Overview

### 2.1 Target System Requirements
Platform/OS: Android 4.1 API level 16 <br>
RAM: 512MB

<br>

### 2.2 Tools Used
Users | Tools | Uses 
--- | --- | ---
Programmer | Java SDK | jdk_v1.8.0 and jre_v1.8.0
Programmer | Unity | Ver 2018.3.3f1
Programmer | Android SDK | Build-Tools 28.0.3
Programmer | Firebase Unity SDK | FirebaseAnalytics & FirebaseStorage

<br>

### 2.3 Engines & Middleware
Game ini akan dibuat dengan menggunakan Unity2D game engine

<br>

### 2.4 File Format
Assets | Format file | Description 
--- | --- | ---
Sprites | .png | Images used in game
Scripts | .cs | Game scripts

<br>

### 2.5 Technical Code

#### 2.5.1 Technical specification
Platform: Android *Mobile* <br>
Programming Language: C#

<br>

## 3 Technical Feature

### 3.1 Auto collect system
Pemain akan mendapatkan gold secara otomatis tiap detiknya meskipun jumlah koin yang didapatkan lebih sedikit dibandingkan ketika pemain mengklik sendiri.

#### 3.1.1 Implementation - Game Manager
Membuat script GameManager dengan fungsi CollectPerSecond() yang akan dipanggil di dalam method Update() dengan Time.unscaledDeltaTime yang akan menghitung waktu secara terus menerus sehingga fungsi CollectPerSecond() akan terpanggil setiap 1 detik. Untuk jumlah koin yang diperoleh akan bergantung pada level dan jenis resources yang sudah dibuka/dibeli.

<br>

### 3.2 Incremental tap
Pemain akan mendapatkan sejumlah koin setiap kali pemain menekan atau mengeklik layar yang sudah ditentukan (Tap Area).

#### 3.2.1 Implementation – Tap Area
Membuat game object image yang berperan sebagai area untuk membaca tap dari pemain dengan fungsi onPointerDown() yang kemudian akan memanggil fungsi CollectByTap().

<br>

### 3.3 Upgrade Level
Pemain dapat mengupgrade level dari resources yang telah mereka buka dengan biaya koin tertentu sehingga penghasilan koin otomatis maupun per tap pemain bertambah.

#### 3.3.1 Implementation – Button
Membuat list button di samping layar dari masing-masing resources yang telah dibuka pemain. Tiap button diberi onClick() listener yang akan memanggil fungsi UpgradeLevel() ketika tombol ditekan sehingga dapat menambahkan level dari resources yang dipilih jika koin pemain mencukupi.

<br>

### 3.4 Unlock resources
Pemain dapat membuka (unlock) resources dengan tingkat yang lebih tinggi yang menghasilkan lebih banyak koin dengan biaya yang sudah ditentukan game.

#### 3.4.1 Implementation – Active/Deadactive Game Object
Membuat Game Object dari masing-masing resources sehingga yang sebelumnya belum aktif dapat diaktifkan/dibuka dengan menggunakan button yang sudah diberi onClick() listener yang akan memanggil fungsi unlockResource().

<br>

### 3.5 Achievement
Pemain dapat memperoleh penghargaan setelah melakukan tugas tertentu seperti mengeklik sebanyak X kali maupun setelah membuka resource tertentu.

#### 3.5.1 Implementation – Achievement Controller
Membuat Achievement Controller yang memiliki method untuk mengecek apakah suatu kondisi achievement sudah terpenuhi dan akan menampilkan achievement tersebut ke layar. Method ini dapat dipanggil di kelas lain yang berpotensi untuk membuka suatu achievement.

<br>

### 3.6 Save/Load user progress lokal
Pemain dapat menyimpan dan melanjutkan progress game mereka di perangkat mobile masing-masing secara lokal tanpa membutuhkan koneksi internet.

#### 3.6.1 Implementation - PlayerPrefs
Memanfaatkan PlayerPrefs yang telah disediakan oleh Unity untuk menyimpan data aplikasi ke dalam format JSON yang berbentuk key-value. Value akan diserialize menggunakan System.Serializable menjadi string untuk disimpan, lalu dideserialize kembali menjadi object agar dapat diload.

<br>

### 3.7 Save/Load user progress cloud
Pemain dapat menyimpan dan mengambil progress game mereka melalui cloud sehingga lebih aman dan dapat mengurangi penggunaan memori perangkat.

#### 3.7.1 Implementation – Firebase
Membuat Proyek di Firebase untuk penyimpanan cloud statistik dan juga progres pemain. Data pemain akan diproses ke dalam bentuk JSON untuk disimpan, Lalu konversi data JSON tersebut ke class User Progress Data untuk diload. Jika file JSON tidak ditemukan, maka game akan diload dari penyimpanan lokal dan kemudian akan diunggah ke penyimpanan cloud Firebase.

<br>

## 4 Technical Design

### 4.1 Class Diagram
![Untitled Diagram drawio (4)](https://user-images.githubusercontent.com/87130305/148095273-24c5f602-0142-4e43-a17e-e134729460d4.png)

<br>

### 4.2 Activity Diagram
![Untitled Diagram drawio (5)](https://user-images.githubusercontent.com/87130305/148099964-c641acb1-783c-4e8e-a832-824e35ff17ab.png)

<br>

## 5 Administrative Data

### 5.1 Firebase
Email: juanraden@gmail.com