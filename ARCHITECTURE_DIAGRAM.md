## Berikut adalah jawaban untuk soal nomor 1
Deskripsi terkait diagram yang diberikan, saya bagi ke beberapa section
## Summary
Diagram yang menunjukan sistem dengan gaya arsitektur **SOA** (Service Oriented Architecture) untuk aplikasi peminjaman online yang mempunyai **tiga service** berjalan, saya asumsikan semuanya menggunakan Java Spring framework dengan asumsi setiap service adalah: *User service*, *Loan service*, dan *Transaction service*; setiap service mempunyai database masing-masing. Selain ketiga service tersebut, terdapat *satu background service* dengan asumsi sebuah *notification service* yang berjalan secara asynchronous, integrasi ke Core Banking System, kontrak API berbasis OpenAPI 3.1, observability dengan Kibana, dan CI/CD dengan Jenkins. Asumsikan semua service berjalan pada platform openshift redhat. 
### Service Oriented Architecture (SOA)
Sebuah asrchitecture style yang memecah sistem besar menjadi service yang berorientasi bisnis. Pada SOA yang saya ketahui, terdapat satu layer khusus (middleware) untuk komunikasi antar service ESB (Enterprise Service Bus) yang bertugas sebagai orkerstrator antar service, bisa juga untuk routing dan transformasi payload.
#
## Peran Setiap Komponen
Berikut adalah peran setiap service yang saya asumsikan berdasarkan diagram tersebut:
### User Service
Menghandle fitur-fitur seperti *Authentication* asumsikan memakai JWT untuk security pada Authentication, dan karena targetnya adalah mobile apps, lalu ada juga Authorization untuk mengatur data kepemilikan user, dan fitur standar lainnya seperti register, login, dan pengaturan profile user dengan catatan tambahan service ini terintegrasi dengan dukcapil lengkap dengan fitur e-KYC (electronic Know Your Customer) untuk memastikan keaslian data dan verifikasi identitas client/customer sebelum mengajukan pinjaman.
### Loan Service
Core service dari bisnis flow ini, service ini yang menghandle hampir semua bisnis flow yang ada, seperti pengajuan peminjaman, pengecekan status peminjaman, pengajuan tenor pembayaran, installment, pengecekan SLIK OJK, sampai dengan risk management.
### Transaction Service
Service ini yang menghandle semua hal yang berhubungan dengan uang, seperti pencairan uang, peminjaman uang, dan juga pembayaran angsuran dengan asumsi bahwa service inilah yang terintegrasi dengan **core banking system** melewati sebuah middleware gateway dan ESB (Enterprise Service Bus) untuk transformasi, routing, dan juga orkestrasi untuk menjaga agar system lebih aman serta dapat mengatur keamanan hanya untuk mesin yang "terpilih" saja yang dapat berkomunikasi, contohnya memakai sistem keamanan mTLS, IP whitelist, api key, atau bahkan key antar mesin seperti ed25519.
### Background Service
bertugas untuk menyampaikan notifikasi kepada customer atau client terkait flow bisnis yang diproses di belakang layar ketika ada sebuah event muncul, contohnya seperti status pengajuan pinjaman, atau mengirim notifikasi lewat SMS atau email.
## Integrasi Antar Komponen
### Mobile Apps Gateway
Dalam diagram tersebut tidak disebutkan bagaimana mobile apps berkomunikasi dengan backend service, di sini saya akan mengusulkan untuk memakai sebuah API Gateway internal sehingga service tidak secara langsung diekspos ke internet.
### Komunikasi Antar Service
Saya akan menetapkan dua cara untuk berkomunikasi antar service, yaitu asynchronous dan synchronous.
1. Synchronous <br/>
Dipakai untuk request yang membutuhkan hasil secara real-time, contohnya validasi token JWT, register user baru, dan login
2. Asynchronous <br/>
Dipakai untuk proses yang berjalan dibelakang layar dan tidak harus ditunggu oleh user seperti status peminjaman, pengecekan status SLIK OJK, atau pengecekan status pembayaran dan pencairan.
### Integrasi Third Party Apps
Untuk menambah keamanan, saya sarankan untuk integrasi dengan **core banking** menggunakan ESB (Enterprise Service Bus) untuk transformasi payload, routing dan orkestrasi ke core data, dan juga tidak lupa untuk menambahkan retry untuk pencegahan ketika request gagal diproses. Adapun integrasi lainnya adalah dengan sistem dukcapil untuk memastikan identitas pengajuan sudah benar sesuai dengan data yang ada pada core sistem dukcapil untuk pencegahan penyalahgunaan data.
#
### API Contract
Seperti yang digambarkan pada diagram, untuk berkomunikasi antar service menggunakan Open API 3.1 untuk menetapkan sebuah standarisasi bagaimana cara service berkomunikasi lewat protokol HTTP. Sisi positif penggunaan Open API agar semua tim dapat bekerja secara pararel sehingga dapat mempersingkat waktu pengerjaan dan membuat versioning yang jelas untuk semua tim.
#
### Aspek non-fungsional
Untuk memudahkan tim developer dan tim operation mencari bottleneck atau bug pada aplikasi, alangkah baiknya memasang sebuah monitoring tools. Pada diagram tersebut menyebutkan sebuah UI visualization Kibana dengan data yang dikirim oleh worker Log aplikasi seperti Logstash yang bertugas untuk mengambil log data pada aplikasi, lalu menyimpannya ke elasticsearch agar dapat *divisualisasikan* di dashboard *Kibana*. Bukan hanya itu, untuk melihat lebih dalam untuk bottleneck pada layer aplikasi, saya juga akan menambahkan sebuah tools yang tidak kalah penting, yaitu Open Telemetery (Otlp) dengan menambahkan sebuah Trace ID pada setiap request. Dapat digunakan untuk melacak permintaan yang masuk dan memvisualisasikannya pada distributed tracing seperti *Jaeger*.
#
### CI/CD Pipeline
Terakhir adalah penggunaan otomisasi pada proses deployment dengan Jenkins. Tools ini dapat membuild, mengerjakan unit test, contract test terhadap spesifikasi OpenAPI, static analysis dan pemindaian kerentanan, pembuatan container image, lalu deploy bertahap (dev, staging, production). Production sebaiknya memakai persetujuan manual (gate) dan mekanisme rollback. Hasilnya, proses rilis konsisten antar environment dan tidak bergantung pada langkah manual.