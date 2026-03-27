# BambangShop Publisher App
Tutorial and Example for Advanced Programming 2024 - Faculty of Computer Science, Universitas Indonesia

---

## About this Project
In this repository, we have provided you a REST (REpresentational State Transfer) API project using Rocket web framework.

This project consists of four modules:
1.  `controller`: this module contains handler functions used to receive request and send responses.
    In Model-View-Controller (MVC) pattern, this is the Controller part.
2.  `model`: this module contains structs that serve as data containers.
    In MVC pattern, this is the Model part.
3.  `service`: this module contains structs with business logic methods.
    In MVC pattern, this is also the Model part.
4.  `repository`: this module contains structs that serve as databases and methods to access the databases.
    You can use methods of the struct to get list of objects, or operating an object (create, read, update, delete).

This repository provides a basic functionality that makes BambangShop work: ability to create, read, and delete `Product`s.
This repository already contains a functioning `Product` model, repository, service, and controllers that you can try right away.

As this is an Observer Design Pattern tutorial repository, you need to implement another feature: `Notification`.
This feature will notify creation, promotion, and deletion of a product, to external subscribers that are interested of a certain product type.
The subscribers are another Rocket instances, so the notification will be sent using HTTP POST request to each subscriber's `receive notification` address.

## API Documentations


After you download the Postman Collection, you can try the endpoints inside "BambangShop Publisher" folder.
This Postman collection also contains endpoints that you need to implement later on (the `Notification` feature).

Postman is an installable client that you can use to test web endpoints using HTTP request.
You can also make automated functional testing scripts for REST API projects using this client.
You can install Postman via this website: https://www.postman.com/downloads/

## How to Run in Development Environment
1.  Set up environment variables first by creating `.env` file.
    Here is the example of `.env` file:
    ```bash
    APP_INSTANCE_ROOT_URL="http://localhost:8000"
    ```
    Here are the details of each environment variable:
    | variable              | type   | description                                                |
    |-----------------------|--------|------------------------------------------------------------|
    | APP_INSTANCE_ROOT_URL | string | URL address where this publisher instance can be accessed. |
2.  Use `cargo run` to run this app.
    (You might want to use `cargo check` if you only need to verify your work without running the app.)

## Mandatory Checklists (Publisher)
-   [ ] Clone https://gitlab.com/ichlaffterlalu/bambangshop to a new repository.
-   **STAGE 1: Implement models and repositories**
    -   [ ] Commit: `Create Subscriber model struct.`
    -   [ ] Commit: `Create Notification model struct.`
    -   [ ] Commit: `Create Subscriber database and Subscriber repository struct skeleton.`
    -   [ ] Commit: `Implement add function in Subscriber repository.`
    -   [ ] Commit: `Implement list_all function in Subscriber repository.`
    -   [ ] Commit: `Implement delete function in Subscriber repository.`
    -   [ ] Write answers of your learning module's "Reflection Publisher-1" questions in this README.
-   **STAGE 2: Implement services and controllers**
    -   [ ] Commit: `Create Notification service struct skeleton.`
    -   [ ] Commit: `Implement subscribe function in Notification service.`
    -   [ ] Commit: `Implement subscribe function in Notification controller.`
    -   [ ] Commit: `Implement unsubscribe function in Notification service.`
    -   [ ] Commit: `Implement unsubscribe function in Notification controller.`
    -   [ ] Write answers of your learning module's "Reflection Publisher-2" questions in this README.
-   **STAGE 3: Implement notification mechanism**
    -   [ ] Commit: `Implement update method in Subscriber model to send notification HTTP requests.`
    -   [ ] Commit: `Implement notify function in Notification service to notify each Subscriber.`
    -   [ ] Commit: `Implement publish function in Program service and Program controller.`
    -   [ ] Commit: `Edit Product service methods to call notify after create/delete.`
    -   [ ] Write answers of your learning module's "Reflection Publisher-3" questions in this README.

## Your Reflections
This is the place for you to write reflections:

### Mandatory (Publisher) Reflections

#### Reflection Publisher-1
1. **In the Observer pattern diagram explained by the Head First Design Pattern book, Subscriber
is defined as an interface. Explain based on your understanding of Observer design patterns,
do we still need an interface (or trait in Rust) in this BambangShop case, or a single Model
struct is enough?**  
Berdasarkan pemahaman saya, satul model struct saja sudah cukup. Hal ini karena di case Bambangshop hanya ada satu jenis subscriber, yaitu receiver app. yang menerima satu cara notifikasi (HTTP post ke URL mereka). Kecuali misalnya di masa depan Bambangshop ingin mendukung berbagai jenis notifikasi lain dengan metode yang berbeda, maka barulah penggunaan trait di rust ini diperlukan.  

2. **id in Program and url in Subscriber is intended to be unique. Explain based on your
understanding, is using Vec (list) sufficient or using DashMap (map/dictionary) like we currently
use is necessary for this case?**  
Berdasarkan pemahaman saya, penggunaan dashmap nya sangat disarankan dalam kasus ini karena id dan url bersifat unique, sehingga kita perlu struktur data yang bisa menjamin keunikan dan memudahkan pencarian/penghapusan berdasarkan key tersebut. Apabila hanya dengan Vec saja, pencarian akan sangat tidak efisien walaupun secara teknis masih bisa dilakukan.  
3. **When programming using Rust, we are enforced by rigorous compiler constraints to make a
thread-safe program. In the case of the List of Subscribers (SUBSCRIBERS) static variable, we
used the DashMap external library for thread safe HashMap. Explain based on your
understanding of design patterns, do we still need DashMap or we can implement Singleton
pattern instead?**  
Berdasarkan pemahaman saya, kita tetap memerlukan DashMap karena singleton tidak menyelesaikan masalah thread-safety ketika ada banyak thread mengakses dan memodifikasi data secara bersamaan yang berpotensi menyebabkan race condition. Jadi keduanya harus dipakai secara bersamaan, dimana singleton digunakan untuk menjamin keunikan instance, dan DashMap digunakan agar concurrency bisa jalan dengan aman. 

#### Reflection Publisher-2
1. **In the Model-View Controller (MVC) compound pattern, there is no “Service” and “Repository”.
Model in MVC covers both data storage and business logic. Explain based on your
understanding of design principles, why we need to separate “Service” and “Repository” from
a Model?**  
Menurut pemahaman saya, service dan repository pada MVC harus dipisah karena dengan memisah keduanya kita jadi mengikuti prinsip Single Responsibility Principle (SRP) pada SOLID principle. Karena repository fokus untuk menangani teknis penyimpanan data, sedangkan service menjadi tempat penyimpanan logika bisnis dan koordinasi, dengan memisahkannya kode akan menjadi lebih modular, lebih mudah dibaca, dan lebih mudah diubah di masa depan.  

2. **What happens if we only use the Model? Explain your imagination on how the interactions
between each model (Program, Subscriber, Notification) affect the code complexity for
each model?**  
Jika kita hanya menggunakan model, maka model akan menjadi terlalu besar dan kompleks. Pada case ini model product harus tau cara mengirim notifikasi via HTTP, model subscriber harus tau cara melakukan validasi terhadap dirinya sendiri ke database, dan model notification harus menangani logika filtering tipe produk. Interaksi-interaksi ini akan saling berkaitan, sehingga apabila kita ingin mengubah kode salah satu model misal model Subscriber, hal ini bisa merusak model lain misal Product. 

3. **Have you explored more about Postman? Tell us how this tool helps you to test your current
work. You might want to also list which features in Postman you are interested in or feel like it
is helpful to help your Group Project or any of your future software engineering projects.?**  
Ya, saya sudah mengexplore postman, dan postman sangat membantu saat mengerjakan proyek/modul. Misal dalam tutorial ini, ketika saya baru clone github repo dari yang diberikan, kode belum memiliki frontend, namun saya bisa menggunakan postman dan mengirim GET request terlebih dahulu uuntuk memastikan bahwa endpoint BambangShop benar-benar bekerja di backend. Untuk fitur yang saya suka dan membantu group project antara lain: environments (dimana kita bisa berpindah antara localhost dan production), Pre-request Scripts & Tests (kita bisa menulis script otomatis untuk validate response), dan auto-save response (response dari setiap request tersimpan sehingga mudah untuk dicompare dengan request sebelumnya).
#### Reflection Publisher-3
1. **Observer Pattern has two variations: Push model (publisher pushes data to subscribers) and
Pull model (subscribers pull data from publisher). In this tutorial case, which variation of
Observer Pattern that we use?**  
Pada case tutorial ini kita menggunakan push model, dimana NotificationService secara aktif mengirim payload data lengkap HTTP POST request ke setiap subscriber yang terdaftar melalui notify(). Sehingga, publisher yang mendorong data ke subscriber.  

2. **What are the advantages and disadvantages of using the other variation of Observer Pattern
for this tutorial case? (example: if you answer Q1 with Push, then imagine if we used Pull)**  
Karena disini kita menggunakan push, misal jika kita menggunakan pull, kelebihannya adalah subscriber jadi punya kendali penuh atas kapan ia mau mengambil data, jadi misal subscriber sedang down, tidak ada notifikasi yang hilang karena subscriber bisa mengambil data kapanpun ia online. Selain itu, data juga menjadi konsisten karena subscriber selalu mengambil data terbaru saat mereka siap memproses data tersebut. Namun kekurangannya, Publisher harus menyediakan endpoint tambahan untuk melayani permintaan data dari subscriber, dan sistem harus menangani kemungkinan race condition jika data berubah lagi diantara waktu notifikasi dan waktu pull.  

3. **Explain what will happen to the program if we decide to not use multi-threading in the
notification process.**  
Jika kita tidak menggunakan multi-threading untuk proses notifikasi, maka program akan berjalan secara sinkronus/satu-satu. Sehingga, publisher harus menunggu hingga notifikasi ke subscriber pertama selesai dikirim sebelum mengirim ke subscriber kedua, begitu seterusnya. Apabila salah satu URL subscriber lambat atau timeout, maka seluruh proses BambangShop bisa ikut terhenti sampai koneksinya putus.

