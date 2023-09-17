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
* **onClick** : untuk memasukan fungsi onClick ke button
![code](https://github.com/ibrahimaji/project-novatica/assets/68658696/16bc7f60-c2e9-41b9-aa94-bbb12ff5f6c9)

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
* **onChange** : untuk memasukkan fungsi onchange ke input text
![code](https://github.com/ibrahimaji/project-novatica/assets/68658696/358773be-19d1-49d1-b668-d23cf251bb78)

## Menggunakan komponen Select
### 1. Import terlebih dahulu komponen Input
![code](https://github.com/ibrahimaji/project-novatica/assets/68658696/bf29611a-90a8-4a1b-a711-2a55999d779e)
### 2. Gunakan komponen di dalam template
![code](https://github.com/ibrahimaji/project-novatica/assets/68658696/cdf90928-a913-4e78-a14f-6a41d19bb319)

### Available Props
Terdapat beberapa props yang dapat digunakan diantaranya
* **children** : untuk menyematkan opsi-opsi dari select input
* **onChange** : untuk memasukkan fungsi onchange ke input text
![code](https://github.com/ibrahimaji/project-novatica/assets/68658696/69e66b52-1777-44ba-b712-f8396e268051)

## Menggunakan komponen BaseCard
Komponen ini digunakan untuk membuat base layer dari card (di dalem BaseCard bebas di isi elemen apa aja). Cara menggunakan komponen sebagai berikut:

### 1. Import terlebih dahulu komponen BaseCard
![code](https://github.com/ibrahimaji/project-novatica/assets/68658696/eb364430-d1a0-432e-b83c-da539abaa71a)
### 2. Gunakan komponen di dalam template
![code](https://github.com/ibrahimaji/project-novatica/assets/68658696/667ab088-59d7-44bf-ad1b-78f534174b31)

### Available Props
Terdapat beberapa props yang dapat digunakan diantaranya
* **children** : untuk menyematkan elemen-elemen di dalam card nya
* **withClass** : untuk menambahkan custom class ke dalam card
