# Technical Design Document
***
## Fandi Wahyu R
***

## Incremental Game Firebase

| Time | Ver | Author | Changes |
| --- | --- | --- | --- |
| 06-10-2021 | 1.0 | Fandi Wahyu R | _Initial Document_ |
| 06-10-2021 | 2.0 | Fandi Wahyu R | _add Introduction and Technical Overview_ |

# Table of Content
Dapat dilihat pada _sidebar_ yang ada di samping halaman ini.

# 1. Introduction
_Incremental Game_ adalah clicker game, game yang dapat dimainkan secara casual dan tidak perlu banyak tenaga untuk berpikir. Cara bermainnya hanya dengan click atau tap pada objek yang ada pada game. Tap atau Click ini bertujuan untuk mendapatkan gold atau in-game currency lain pada game, gold ini nantinya akan dapat digunakan untuk upgrade resource yang akan memperbesar pemasukan gold.

Game ini dapat disimpan pada file local dalam device masing-masing player maupun penyimpanan dalam cloud. Selain itu, game ini menggunakan fitur analytic. Fitur cloud dan analytic ini disediakan oleh Firebase. Game ini dapat dimainkan dengan platform android

## _1.1 Purpose & Objective_
_Incremental Game_ tujuannya adalah mengumpulkan resource sebanyak-banyaknya, mengupgrade semua resource ke level tertinggi dan mendapatkan semua _achievement_

## _1.2 Project Scope_
Fitur-fitur yang diimplementasikan pada _Incremental game_ ini adalah sebagai berikut:
- Mendapatkan _Gold_ dengan _tap atau _click_ pada objek
- Mendapatkan _Gold_ secara pasif
- Achievement apabila player mencapai _milestone_ tertentu
- Menampilkan detail resource yang dimiliki dan _autocollect_ _gold_ yang didapat
- Upgrade Resources dengan membayar sejumlah _Gold_ tertentu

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
Gim ini dibuat menggunakan Unity _game engine_ dengan _workspace_ 2D. Adapun penggunaan UI dan gameObject yang ada berasal dari Unity untuk mempermudah pengerjaan.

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

## _3.1 Mendapatkan _gold_ atau koin dengan menggunakan _right click mouse_ atau _finger touch_ _
Pemain dapat mengumpulkan _gold_ dengan cara melakukan _tap tap_ pada layar perangkat, jumlah koin yang didapat berdasarkan _unlocked resource_ maupun _upgraded resource_

### 3.1.1 
### 3.1.2
### 3.1.3


## 3.2
## 3.3
## 3.4
## 3.5

# 4. Technical Design
Pada bab ini akan membahas desain-desain yang digunakan pada pengembangan gim ini.

## _4.1 Class Diagram_

## _4.2 Activity Diagram_

# 5. Administrative Data
# 6. Reusable Codes
# 7. Other Notes