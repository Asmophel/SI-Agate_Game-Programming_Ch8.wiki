# Technical Design Document
***
## Fandi Wahyu R
***

## Incremental Game Firebase

| Time | Ver | Author | Changes |
| --- | --- | --- | --- |
| 06-10-2021 | 1.0 | Fandi Wahyu R | _Initial Document_ |
| 06-10-2021 | 2.0 | Fandi Wahyu R | _add Introduction and Technical Overview_ |
| 06-10-2021 | 3.0 | Fandi Wahyu R | _add Technical structure number, Reusable Codes, and Other Notes_ |
| 06-10-2021 | 4.0 | Fandi Wahyu R | _add Technical Feature_ |
| 06-10-2021 | 5.0 | Fandi Wahyu R | _add Diagram_ |

# Table of Content
Dapat dilihat pada _sidebar_ yang ada di samping halaman ini.

# 1. Introduction
_Incremental Game_ adalah clicker game, game yang dapat dimainkan secara casual dan tidak perlu banyak tenaga untuk berpikir. Cara bermainnya hanya dengan click atau tap pada objek yang ada pada game. Tap atau Click ini bertujuan untuk mendapatkan gold atau in-game currency lain pada game, gold ini nantinya akan dapat digunakan untuk upgrade resource yang akan memperbesar pemasukan gold.

Game ini dapat disimpan pada file local dalam device masing-masing player maupun penyimpanan dalam cloud. Selain itu, game ini menggunakan fitur analytic. Fitur cloud dan analytic ini disediakan oleh Firebase. Game ini dapat dimainkan dengan platform android

## _1.1 Purpose & Objective_
_Incremental Game_ tujuannya adalah mengumpulkan resource sebanyak-banyaknya, mengupgrade semua resource ke level tertinggi dan mendapatkan semua _achievement_

## _1.2 Project Scope_
Fitur-fitur yang diimplementasikan pada _Incremental game_ ini adalah sebagai berikut:
- Mendapatkan _Gold_ dengan _tap_ atau _click_ pada objek
- Mendapatkan _Gold_ secara pasif
- Menampilkan detail resource yang dimiliki
- Visualisasi Gold yang didapat dari tap
- Upgrade level & unlock Resources dengan membayar sejumlah _Gold_ tertentu
- Achievement apabila player mencapai _milestone_ tertentu
- Save/Load user progreess pada local
- Save/Load user progreess pada cloud
- Melakukan _Fire Analytics_

# 2. Technical Overview
Pada bab ini akan membahas kebutuhan _technical_ yang digunakan dalam pengembangan gim ini.

## _2.1 Target System Requirements_
- **Platform/OS**: Android 4.1 API level 16
- **RAM**: 512MB

## _2.2 Tools Used_
| User(s) | Tool | Use |
| --- | --- | --- | 
| Programmer | Unity | Version 2018.3.3f1 | 
| Programmer | Java SDK | jdk.1.8.0_241 |
| Programmer | Android SDK | API level 29 |

## _2.3 Engines & Middleware_
_Game Engine- yang digunakan dalam pembuatan _game_ ini adalah _Unity_ dengan _Workspace 2D_

## _2.4 File Format_
| Type | Format | Description |
| --- | --- | --- |
| Game Scene | .unity | digunakan untuk menyimpan gameObject |
| Asset(s) | .png | gambar yang digunakan dalam gim |
| Script(s) | .cs | _script_ yang digunakan dalam gim |

## _2.5 Technical Code_
### 2.5.1 Technical Specification
| - | - |
| --- | --- |
| **Platform** | Android/_mobile_ |
| **Programming Language** | C# |

# 3. Technical Feature
Pada bab ini akan membahas fitur-fitur apa saja yang digunakan pada gim ini.

## Mendapatkan _Gold_ dengan _tap atau _click_ pada objek
player mendapat resource dengan klik pada gambar koin

### 3.1.1 Solution 1
Menbuat _GameObject Image_ berisi asset gambar objek (coin) lalu implementasi dari _interface_ `IpointerDownHandler` untuk area yang dapat di _tap_ atau _click_ oleh player. 

### 3.1.2 Selected Implementation
_Solution 1_ dipilih karena dengan `IpointerDownHandler` dapat langsung menyesuaikan area _stretch_ untuk _tap- atau _click_

## 3.2 Mendapatkan _Gold_ secara pasif
Player mendapat sebagian _Gold_ secara pasif tanpa harus klik objek

### 3.2.1 Solution 1
Penambahan gold secara pasif dapat dihitung berdasarkan waktu, caranya adalah dengan menggunakan `Time.unscaledDeltaTime`

### 3.2.2 Selected Implementation
Solution 1 dipilih karena _Library Time_ sudah disediakan dan pastinya lebih mudah dan lebih cepat proses codingnya

## 3.3 Menampilkan detail resource yang dimiliki
Reource ditampilkan pada layar

### 3.3.1 Solution 1
Ui dibuat dengan Canvas dengan prefab yang sudah dibuat sebelumnya, lalu button-button akan diberi listener untuk nantinya diupgrade atau diunlock

### 3.3.2 Selected Implementation
Solution 1 dipilih paling mudah

## 3.4 Visualisasi Gold yang didapat dari tap
visualisasi gold yang bertambah setelah tap atau click akan ditampilkan

### 3.4.1 Solution 1
Menggunakan UI Canvas yaitu `Text` lalu value akan diatur pada script `GameManager`

### 3.4.2 Selected Implementation
Solusi 1 digunakan agar jumlah gold yang didapat menjadi dinamis karena diatur `GameManager`

## 3.5 Upgrade level & unlock Resources dengan membayar sejumlah _Gold_ tertentu
Resource yang ada dalam game dapat diunlock dan diupgrade

### 3.5.1 Solution 1
Unlock dan Upgrade Resource dapat dilakukan apabila player memiliki gold yang cukup. Object dapat digunakan dari prefab yang sudah dibuat sebelumnya lalu akan diatur pada script `ResourceContoller` dan `GameManager`

### 3.5.2 Selected Implementation
Solution 1 dipilih karena hanya itu yang dapat diimplementasikan
 
## 3.6 Achievement apabila player mencapai _milestone_ tertentu
Achievement akan didapat apabila player telah memenuhi kondisi tertentu

### 3.6.1 Solution 1
Untuk UI dapat dibuat dengan `Canvas` lalu akan diatur dengan script `AchievementController`

### 3.6.2 Selected Implementation
Solution 1 dipilih karena mudah untuk diimplementasikan

## 3.7 Save/Load user progress pada local
_Progreess_ yang telah dicapai user dapat disimpan pada storage local atau pada storage masing-masing device

### 3.7.1 Solution 1
_Progress_ dari Player akan diconvert ke JSON lalu dimasukkan ke `PlayerPrefs` dan saat Load akan diconvert kembali menjadi object saat 

### 3.7.2 Selected Implementation
Progress player masih simple dan ringan, jadi menggunakan JSON saja sudah cukup

## 3.8 Save/Load user progress pada cloud
_Progreess_ yang telah dicapai user dapat disimpan pada dengan menggunakan `Firebase`

### 3.8.1 Solution 1
_Progress_ dari Player akan disimpan dalam cloud, lalu jika ingin Load, akan merequest file yang disimpan tadi lalu akan dibuka lagi oleh Game. Pengiriman dilakukan dengan `Firebase`

### 3.8.2 Selected Implementation
Solution 1 digunakan karena `Firebase` kompatibel dengan Unity

## 3.9 Melakukan _Fire Analytics_
_Developer dari Game_ dapat melihat dan menganalisa _progress_ dari pemain

### 3.9.1 Solution 1
dari progress yang telah disimpan dalam cloud akan secara otomatis dapat dianalisa dengan fitur yang ada pada `Firebase`

### 3.9.2 Selected Implementation
Solution 1 dipilih karena simple dan sudah disediakan oleh `Firebase`

# 4. Technical Design
Pada bab ini akan membahas desain-desain yang digunakan pada pengembangan gim ini.

## _4.1 Class Diagram_
![Class Diagram](https://drive.google.com/uc?export=view&id=1SfG7y5g8uK_Mep21IN_kUtmNYfvWkbU1)

## _4.2 Activity Diagram_
![Activity Diagram](https://drive.google.com/uc?export=view&id=1er88mkQJNk6YVhaNDsO8HNypzbMSQp75)

# 5. Administrative Data
| Item(s) | Description |
| --- | --- |
| Email | f*******@gmail.com |
| Password | **************** |
| Project Name | Incremental Game |
| Project ID | dilo---incremental-game-5f741 |
| Project Number | 876025827169 |
| Default GCP Resource Location |  nam5 (us-central) |
| App ID | 1:876025827169:android:215fbc50eb044c9be6ff20 |
| Package Name | com.dilo.incrementalgame |

# 6. Reusable Codes
Tidak ada _Reusable Codes_ yang digunakan dalam pengembangan _game_ ini

# 7. Other Notes
Pengembangan _Incremental Game_ ini dilakukan dengan game engine Unity pada Sistem Operasi Windows 10, namun _final produk_ dari game ini adalah pada platform android