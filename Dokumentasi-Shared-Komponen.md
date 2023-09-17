# Overview
Semua shared komponen terletak di folder app/components/shared. Saat ini ada 4 komponen yang telah dibuat yaitu **Button, Input, Select, dan Card**. Seluruh komponen harus diimport kedalam client komponen **(kalo diimport ke server komponen bakal error!)**

## Menggunakan komponen Button
Saat ini terdapat 3 tipe varian button yaitu **primary,light,dark,success,dan danger**. Cara menggunakan komponen ini sebagai berikut :

### 1. Import terlebih dahulu komponen Button
![code](https://github.com/ibrahimaji/project-novatica/assets/68658696/9eb87891-e9a2-4bfe-848d-1fbe87b4a155)
### 2. Gunakan komponen di dalam template
![code](https://github.com/ibrahimaji/project-novatica/assets/68658696/0b35767f-8d6e-4138-a6dc-966a24c259d5)

### Available Props
Terdapat beberapa props yang dapat digunakan diantaranya
* **children** : untuk menyematkan elemen/text ke dalam button
* **type** : untuk memilih tipe varian button
* **callback** : untuk memasukan fungsi onClick ke button
![code](https://github.com/ibrahimaji/project-novatica/assets/68658696/667336a1-6381-41d0-b59f-301e728665f6)


## Menggunakan komponen Input
Komponen input ini mendukung untuk berbagai tipe input seperti text,number,email,password,dll. Cara menggunakan komponen adalah sebagai berikut:

### 1. Import terlebih dahulu komponen Input
![code](https://github.com/ibrahimaji/project-novatica/assets/68658696/af2a1afa-9410-40bf-a10f-2b69b976bbf2)
### 2. Gunakan komponen di dalam template
![code](https://github.com/ibrahimaji/project-novatica/assets/68658696/2a56f37f-d531-41e9-ad3c-63cf10fc67ae)

### Available Props
Terdapat beberapa props yang dapat digunakan diantaranya
* **type** : untuk memilih tipe text input
* **placeholder** : untuk memasukan text placeholder ke dalam text
* **callback** : untuk memasukkan fungsi onchange ke input text
![code](https://github.com/ibrahimaji/project-novatica/assets/68658696/456fbeeb-e25f-4237-91a0-0f52067bf763)

