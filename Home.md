# Technical Design Document
***
## Fandi Wahyu R
***

## Incremental Game Firebase

| Time | Ver | Author | Changes |
| --- | --- | --- | --- |
| 06-10-2021 | 1.0 | Fandi Wahyu R | _Initial Document_ |
| 06-10-2021 | 2.0 | Fandi Wahyu R | _add Introduction and Technical Overview_ |
| 06-10-2021 | 2.0 | Fandi Wahyu R | _add Technical structure number, Reusable Codes, and Other Notes_ |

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
- Upgrade level Resources dengan membayar sejumlah _Gold_ tertentu
- Unlock Resources baru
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

### 3.1.1 Solution 1
### 3.1.2 Selected Implementation


## 3.2 Mendapatkan _Gold_ secara pasif

### 3.2.1 Solution 1
### 3.2.2 Selected Implementation


## 3.3 Achievement apabila player mencapai _milestone_ tertentu

### 3.3.1 Solution 1
### 3.3.2 Selected Implementation


## 3.4 Menampilkan detail resource yang dimiliki dan _autocollect_ _gold_ yang didapat

### 3.4.1 Solution 1
### 3.4.2 Selected Implementation


## 3.5 Upgrade level Resources dengan membayar sejumlah _Gold_ tertentu

### 3.5.1 Solution 1
### 3.5.2 Selected Implementation

 
## 3.6 Unlock Resources baru

### 3.6.1 Solution 1
### 3.6.2 Selected Implementation


## 3.7 Save/Load user progress pada local

### 3.7.1 Solution 1
### 3.7.2 Selected Implementation


## 3.8 Save/Load user progress pada cloud

### 3.8.1 Solution 1
### 3.8.2 Selected Implementation


## 3.9 Melakukan _Fire Analytics_

### 3.9.1 Solution 1
### 3.9.2 Selected Implementation


# 4. Technical Design
Pada bab ini akan membahas desain-desain yang digunakan pada pengembangan gim ini.

## _4.1 Class Diagram_

## _4.2 Activity Diagram_

# 5. Administrative Data


# 6. Reusable Codes
Tidak ada _Reusable Codes_ yang digunakan dalam pengembangan _game_ ini

# 7. Other Notes
Pengembangan _Incremental Game_ ini dilakukan dengan game engine Unity pada Sistem Operasi Windows 10, namun _final produk_ dari game ini adalah pada platform android