## Technical Design Document

# [Incremental Game]

## Content version history

|Time|Ver|Author|Changes/improvement|
|----|----|------|----------|
|06 - 10 - 2021|0. 0|Elisia|InitialDocument|
|07 - 10 - 2021|0. 1|Elisia|Pembuatan 2 branch untuk save-load dari local dan save-load dari cloud firebase|


## 1 Introduction
```
Incremental Game merupakan sebuah game di mana player bertujuan untuk meng-upgrade setiap resource yang ada untuk
selalu memajukan progress-nya. Game ini menggunakan elemen tap-tap untuk menghasilkan gold yang memperkaya player.
Game ini akan menggunakan Canvas UI dan komponennya di Unity dan penerapan Singleton pada script.
```

### 1. 1 Purpose&Objective
```
Incremental Game ditargetkan untuk pemain casual dan dapat dimainkan di sela-sela aktivitas para pemain.Target utama
dalam game ini adalah untuk memperoleh tambahan angka yang terjadi setiap saat atau dengan cara tap-tap koin untuk
kemudian dapat meng-upgrade setiap resource yang ada untuk selalu memajukan progress.
```

### 1. 2 Project Scope
```
Pada game ini akan diimplementasikan fitur-fitur berikut:
- Auto Collect Resource
- Tap to Collect Resource
- Unlock and Upgrade Resource
- Save/Load Data
```

## 2 Technical Overview
### 2. 1 Target System Requirements
```
**Platform/OS** :Android 12. 0 APIlevel 31
**RAM** : 512 MB
```
### 2. 2 ToolsUsed
|Users|Tool|Use|
|-----|----|---|
|Programmer|Unity|Ver 2018.3.3f1|
|Programmer|Android SDK|Ver 31.0.3|
|Service|Firebase|Ver 8.3.0|
### 2. 3 Engines & Middleware
```
Game ini akan dibuat dengan menggunakan Unity2D game engine. Canvas UI dalam game pun akan menggunakan fitur Canvas
dari Unity untuk mempermudah pengerjaan.
```
### 2. 4 File Format
|Filetype|Extension|Description|
|--------|---------|-----------|
|Assets|.png|Gambar yang digunakan di game|
|Code script|.cs|Game script|
### 2. 5 Technical Code
**2. 5. 1 Technical specification
|Type|Description|
|---|------------|
|Platform:|AndroidMobile|
|Programming Language:|C#|

## 3 Technical Feature
### 3.1 Auto Collect Resource
```
Selama game berjalan (dibuka), game akan menambahkan angka gold dengan sendirinya sesuai dengan kecepatan penambahan
angka.
```
**3.1.1 Solution 1 - Game Manager**
```
Pada script game manager akan mengeksekusi fungsi auto-collect yang dibuat per second dan akan ditambahkan ke dalam
total gold. Sehingga dengan fitur ini player tidak perlu melakukan tap pada area tertentu untuk mendapatkan penambahan
angka gold.
```
**3.1.2 Selected Implementation**
```
Pengimplementasian dilakukan di gamemanager. Karena pengaturan auto collect system akan lebih mudah jika dilakukan
secara langsung di game manager.
```
### 3.2 Tap to Collect Resource
```
Jika player melakukan tap pada area yang telah ditentukan, maka akan menghasilkan output berupa penambahan angka gold.
```
**3.2.1 Solution 1 - Tap Area**
```
Pembuatan sebuah game object dengan nama TapArea yang mencakup semua wilayah atau area yang dapat di-tap oleh player
untuk mendapatkan penambahan angka gold.
```
**3.2.2 Selected Implementation**
```
Pembuatan game object TapArea diimplementasikan agar player dapat melakukan upgrade
resource sesuai dengan cost yang diperlukan.
```
### 3.3 Unlock and Upgrade Resource
```
Player dapat melakukan upgrade resource dengan cara unlock resource dengan menggunakan gold sesuai dengan cost/biaya.
```
**3.3.1 Solution 1 - Active and Deactive Game Object**
```
Pembuatan game bject Resource Unlock Cost pada script ResourceController, di mana jika aktif maka player akan dapat
melakukan upgrade resource sesuai dengan biaya atau cost yang dibutuhkan.
```
**3.3.2 Selected Implementation**
```
Pembuatan game object Resource Unlock Cost diimplementasikan agar lebih efisien dalam pengerjaannya.
```
### 3.4 Save/Load Data
```
Save data digunakan untuk menyimpan progress yang telah dilakukan oleh player sebelumnya. Hal ini akan membuat player
tidak perlu mengulang game dari awal lagi.
```
**3.4.1 Solution 1 - Save/Load Data dari Local**
```
Penggunaan PlayerPrefs yang bertujuan untuk load data dari progress yang sebelumnya telah dilakukan olehp layer. Data
yang dibuat akan dimasukkan ke dalam bentuk JSON dan kemudian akan dikonversikan menuju class UserProgressData. Nantinya
akan dicek apakah terdapat unique key pada data. Jika tidak, maka akan terload. Jika iya, maka game akan melanjutkan
progress berikutnya.
```
**3.4.2 Solution 2 - Save/Load Data dari Cloud**
```
Pengunaan Firebase dilakukan untuk Save/Load dari cloud. Data yang diperoleh dari cloud storage akan dikonversikan
dari bentuk JSON ke User Progress  Data. Jika berhasil, maka progress akan berlanjut. Jika tidak, maka game akan load data
dari storage.
```
**3.4.3 Selected Implementation**
```
Pada game ini, akan diimplementasikan kedua solusi tersebut agar game dapat melakukan load data dari local maupun
dengan firebase.
```

## 4 TechnicalDesign
### 4. 1 ClassDiagram
Diagram class yang digunakan dalam game adalah sebagai berikut.
![](https://firebasestorage.googleapis.com/v0/b/dilo---incremental-game-a0046.appspot.com/o/Technical%20Diagram%20Incremental%20Game%2Fclass%20diagram.jpg?alt=media&token=7a536db7-a792-4a37-9be4-37c7e60f9d69)
### 4. 2 ActivityDiagram
Diagram aktivitas untuk menggambarkan alur permainan dalam Incremental Game adalah sebagai berikut.
![](https://firebasestorage.googleapis.com/v0/b/dilo---incremental-game-a0046.appspot.com/o/Technical%20Diagram%20Incremental%20Game%2Factivity%20diagram.jpg?alt=media&token=3f661dc7-a5bc-45fa-8fbb-9091e802df6e)

## 5 AdministrativeData

Firebase Account: elisiadwirahayu@gmail.com
