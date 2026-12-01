# SISTEM DETEKSI TAS MENGGUNAKAN YOLO26
## 1. Apa Itu Proyek?

Sistem Deteksi Tas Menggunakan YOLO26 merupakan proyek kecerdasan buatan (Artificial Intelligence) dan Computer Vision yang bertujuan untuk mendeteksi serta mengenali objek tas secara otomatis melalui gambar atau video.

Proyek ini menggunakan algoritma YOLO26 sebagai model deteksi objek. Model dilatih menggunakan dataset gambar yang berisi berbagai jenis tas sehingga dapat mengenali dan menentukan lokasi objek tas pada gambar atau video.

Sistem ini juga dilengkapi dengan website sebagai antarmuka pengguna untuk memudahkan proses deteksi. Pengguna dapat mengunggah gambar dan melihat hasil deteksi secara langsung melalui website.

Backpack Detection AI Template | Roboflow

Bounding Box Annotation | Axximum

Pre-Trained Object Detection with YOLO · Andrew Kruger, PhD

## 2. Tujuan Proyek

Tujuan dari proyek ini adalah:

1. Mengembangkan sistem deteksi objek tas menggunakan algoritma YOLO26.
2. Mengimplementasikan teknologi Computer Vision untuk mengenali objek tas secara otomatis.
3. Mengklasifikasikan beberapa jenis tas berdasarkan kategori yang telah ditentukan.
4. Menampilkan lokasi objek tas menggunakan bounding box.
5. Menampilkan tingkat kepercayaan model (confidence score) terhadap hasil deteksi.
6. Membuat website yang mudah digunakan untuk melakukan deteksi tas.
7. Mempelajari penerapan teknologi Deep Learning dalam pengolahan citra digital.

## 3. Kategori Deteksi

Sistem dapat dikembangkan untuk mendeteksi beberapa kategori tas.

Яндекс Маркет

1. Backpack (Tas Ransel)

Tas yang digunakan di punggung dan memiliki dua tali.

pink women's stylish bag of rectangular shapes

2. Handbag (Tas Tangan)

Tas yang umumnya dibawa menggunakan tangan atau lengan.

How To Keep Handbag On Shoulder: Effortless Tips For A Slip-Free Style

3. Shoulder Bag (Tas Selempang Bahu)

Tas yang digunakan dengan tali pada bagian bahu.

Black travel suitcase

4. Suitcase (Koper)

Tas berukuran besar untuk membawa barang saat bepergian.

Catatan: Kategori tersebut merupakan contoh rancangan kelas deteksi. Kategori sebenarnya harus disesuaikan dengan dataset yang digunakan untuk training.

## 4. Fitur Utama

Beberapa fitur utama yang dapat diterapkan dalam sistem:

- Upload Image: Pengguna dapat mengunggah gambar untuk dideteksi.
- Object Detection: Sistem mendeteksi objek tas secara otomatis.
- Classification: Sistem mengidentifikasi jenis tas berdasarkan kategori model.
- Bounding Box: Menampilkan kotak pada objek tas yang berhasil dideteksi.
- Confidence Score: Menampilkan tingkat keyakinan model terhadap hasil deteksi.
- Detection Result: Menampilkan hasil deteksi berupa nama kelas dan jumlah objek.
- User-Friendly Interface: Website dirancang agar mudah digunakan.
- Real-Time Detection: Mendukung deteksi melalui kamera atau video jika fitur tersebut diimplementasikan.

## 5. Teknologi yang Digunakan

Berikut teknologi yang dapat digunakan untuk membangun proyek ini.

| Teknologi | Fungsi |
| --- | --- |
| Python | Bahasa pemrograman utama |
| YOLO26 | Algoritma deteksi objek |
| PyTorch | Framework Deep Learning |
| OpenCV | Pengolahan gambar dan video |
| Ultralytics | Pengelolaan model YOLO jika versi yang digunakan mendukungnya |
| Flask | Backend website |
| HTML | Struktur halaman website |
| CSS | Desain tampilan website |
| JavaScript | Interaksi website |
| NumPy | Pengolahan data numerik |
| Roboflow | Pengelolaan dan anotasi dataset (opsional) |

10 Best AI Coding Languages in 2025: Python, Julia, Java & More

Open Ecosystem

【机器学习】图像处理与深度学习利器：OpenCV实战攻略全面解析-腾讯云开发者社区-腾讯云

## 6. Alur Kerja Proyek

Alur kerja proyek terdiri dari beberapa tahapan berikut:

1. Dataset Collection

Mengumpulkan gambar berbagai jenis tas.

2\. Data Annotation

Memberikan label dan bounding box pada objek tas.

3\. Data Preprocessing

Mengatur ukuran gambar dan membagi dataset.

4\. Model Training

Melatih model YOLO26 menggunakan dataset.

5\. Model Evaluation

Mengevaluasi performa model menggunakan metrik evaluasi.

6\. Model Deployment

Mengintegrasikan model ke dalam backend website.

7\. Detection Result

Menampilkan hasil deteksi kepada pengguna.

## 7\. Dataset dan Pengaturan Training

### A. Dataset

Dataset merupakan kumpulan gambar yang digunakan untuk melatih model agar mampu mengenali objek tas.

Dataset dapat diperoleh dari:

- Roboflow Universe.
- Kaggle.
- Pengambilan gambar secara mandiri.
- Dataset publik yang memiliki lisensi sesuai kebutuhan.

Dataset harus memiliki anotasi berupa bounding box dan label kelas.

### B. Pembagian Dataset

Contoh pembagian dataset:

| Dataset | Persentase | Fungsi |
| --- | --- | --- |
| Training | 70% | Melatih model |
| Validation | 20% | Memantau performa model |
| Testing | 10% | Menguji model setelah training |

### C. Pengaturan Training

Contoh konfigurasi awal training:

| Parameter | Nilai Contoh |
| --- | --- |
| Model | YOLO26n |
| Epochs | 100 |
| Image Size | 640 × 640 |
| Batch Size | 16 |
| Optimizer | Sesuai konfigurasi model |
| Learning Rate | Sesuai konfigurasi model |
| Dataset Format | YOLO |
| Device | GPU / CPU |

Contoh kode training Python:

python

```python
from ultralytics import YOLO

# Load model YOLO26
model = YOLO("yolo26n.pt")

# Training model
results = model.train(
    data="data.yaml",
    epochs=100,
    imgsz=640,
    batch=16
)
```

Catatan: Nama bobot dan dukungan YOLO26 harus disesuaikan dengan versi paket Ultralytics yang digunakan. Konfigurasi di atas merupakan contoh, bukan hasil training aktual.

## 8\. Hasil Evaluasi Model

Evaluasi dilakukan untuk mengetahui kemampuan model dalam mendeteksi objek tas secara akurat.

Contoh tabel hasil evaluasi yang dapat digunakan dalam laporan:

| Metrik | Contoh Hasil |
| --- | --- |
| Precision | 92% |
| Recall | 89% |
| mAP@50 | 94% |
| mAP@50-95 | 78% |
| Accuracy | Tidak wajib digunakan |

Data ilustrasi Angka di atas hanya contoh format penyajian hasil. Ganti dengan hasil evaluasi dari training dan testing yang sebenarnya.

### Pengertian Metrik Evaluasi

- Precision: Mengukur seberapa banyak prediksi positif model yang benar dibandingkan seluruh prediksi positif.
- Recall: Mengukur kemampuan model menemukan seluruh objek yang benar-benar ada.
- mAP@50: Mengukur rata-rata performa deteksi pada ambang IoU 0,50.
- mAP@50-95: Mengukur rata-rata performa deteksi pada berbagai ambang IoU dari 0,50 hingga 0,95.
- Accuracy: Persentase prediksi yang benar dari seluruh prediksi. Metrik ini bukan metrik utama standar untuk evaluasi object detection.

## 9\. Implementasi Website

Website digunakan sebagai media interaksi antara pengguna dengan model YOLO26.

GoogleのUI生成AIツール「Stitch」を試してみた | DevelopersIO

Building a Real-Time Object Detection and Tracking App with YOLOv8 and Streamlit: Part 2 | by Rampal Punia | Medium

Aircraft Detection with YOLOv8 | Faisal Durbaa

### Halaman Website

1. Home Page: Halaman utama yang menjelaskan sistem deteksi tas.
2. Detection Page: Halaman untuk mengunggah gambar.
3. Result Page: Halaman untuk menampilkan hasil deteksi.
4. About Page: Halaman informasi mengenai proyek.

### Proses Implementasi

- Backend menggunakan Flask untuk menerima gambar dari pengguna.
- Model YOLO26 memproses gambar yang diunggah.
- OpenCV digunakan untuk membantu pengolahan gambar.
- Hasil deteksi dikirim kembali ke frontend.
- Website menampilkan gambar beserta bounding box dan confidence score.

## 10\. Struktur Proyek

Contoh struktur folder proyek:

text

```text
bag-detection-yolo26/
│
├── dataset/
│   ├── train/
│   ├── valid/
│   └── test/
│
├── models/
│   └── best.pt
│
├── static/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── script.js
│   ├── uploads/
│   └── results/
│
├── templates/
│   ├── index.html
│   ├── detection.html
│   ├── result.html
│   └── about.html
│
├── app.py
├── train.py
├── detect.py
├── data.yaml
├── requirements.txt
└── README.md
```

## 11\. Cara Menggunakan Website

Langkah-langkah penggunaan website:

1. Jalankan aplikasi website melalui server Flask.
2. Buka website menggunakan browser.
3. Masuk ke halaman Detection.
4. Klik tombol Upload Image.
5. Pilih gambar yang berisi objek tas.
6. Klik tombol Detect untuk memulai proses deteksi.
7. Tunggu hingga sistem selesai memproses gambar.
8. Lihat hasil deteksi berupa bounding box, nama kategori tas, dan confidence score.

Backpack Detection AI Template | Roboflow

Facebook Profile Picture Maker: Create 100% FREE PFP - AI Ease

Voidsolution | Interactive AI Prototypes & Technology Demos - Voidsolution

## 12\. Batasan Proyek

Beberapa batasan yang mungkin terdapat pada sistem:

1. Model hanya dapat mendeteksi kategori tas yang terdapat dalam dataset training.
2. Akurasi deteksi bergantung pada kualitas dan jumlah dataset.
3. Objek yang terlalu kecil atau tertutup sebagian dapat sulit dideteksi.
4. Pencahayaan yang buruk dapat memengaruhi hasil deteksi.
5. Objek yang memiliki bentuk atau warna mirip dapat menyebabkan kesalahan klasifikasi.
6. Performa deteksi bergantung pada spesifikasi perangkat keras.
7. Sistem belum tentu dapat mendeteksi objek secara real-time jika hanya menggunakan fitur upload gambar.
8. Model belum tentu dapat bekerja optimal pada kondisi lingkungan yang berbeda dari dataset training.

## 13\. Pengembangan Selanjutnya

Pengembangan yang dapat dilakukan pada proyek ini antara lain:

- Menambahkan lebih banyak kategori tas.
- Mengembangkan fitur deteksi real-time menggunakan webcam.
- Mengoptimalkan model agar lebih cepat dan ringan.
- Mengembangkan website agar responsif pada perangkat mobile.
- Menambahkan fitur penyimpanan riwayat deteksi.
- Menambahkan fitur deteksi menggunakan video.
- Mengintegrasikan sistem dengan CCTV untuk pemantauan otomatis.
- Meningkatkan jumlah dan variasi dataset agar performa model lebih baik.

# BAG DETECTION SYSTEM USING YOLO26

Part 2: English Version

## 1\. What Is This Project?

The Bag Detection System Using YOLO26 is an Artificial Intelligence (AI) and Computer Vision project designed to automatically detect and recognize bag objects from images or videos.

This project uses the YOLO26 object detection algorithm. The model is trained using a dataset containing various types of bags so that it can identify objects and determine their locations in images or videos.

The system is also integrated with a website as a user interface, allowing users to upload images and view detection results easily.

## 2\. Project Objectives

The objectives of this project are:

1. To develop a bag detection system using the YOLO26 algorithm.
2. To implement Computer Vision technology for automatic bag recognition.
3. To classify different types of bags based on predefined categories.
4. To identify bag locations using bounding boxes.
5. To display the model's confidence score for each detection.
6. To develop a user-friendly website for bag detection.
7. To understand the implementation of Deep Learning in digital image processing.

## 3\. Detection Categories

The system can be developed to detect several categories of bags.

Does Amazon Ship to the Czech Republic? (2026 Shipping Guide) | International Shopping Guides

1\. Backpack

A bag carried on the back using two shoulder straps.

pink women's stylish bag of rectangular shapes

2\. Handbag

A bag usually carried by hand or over the arm.

Leather Handbags For Women | Women's Handbags | Hotter UK

3\. Shoulder Bag

A bag carried using a strap over the shoulder.

Tekerlekli Bavul İmalatı & Üretimi | Creative Çanta® | Tekerlekli Bavul Üretimi

4\. Suitcase

A large bag used for carrying belongings during travel.

Note: These categories are examples. The actual detection categories depend on the dataset used during model training.

## 4\. Main Features

The main features of this system include:

- Image Upload: Allows users to upload images for detection.
- Object Detection: Automatically detects bag objects.
- Classification: Identifies the type of bag based on the trained model.
- Bounding Box: Displays rectangular boxes around detected objects.
- Confidence Score: Shows the model's confidence level for each detection.
- Detection Results: Displays detected object names and the total number of objects.
- User-Friendly Interface: Provides an easy-to-use website interface.
- Real-Time Detection: Supports webcam or video detection if implemented.

## 5\. Technologies Used

| Technology | Function |
| --- | --- |
| Python | Main programming language |
| YOLO26 | Object detection algorithm |
| PyTorch | Deep Learning framework |
| OpenCV | Image and video processing |
| Ultralytics | YOLO model management, if supported by the installed version |
| Flask | Website backend |
| HTML | Website structure |
| CSS | Website styling |
| JavaScript | Website interaction |
| NumPy | Numerical data processing |
| Roboflow | Dataset management and annotation (optional) |

## 6\. Project Workflow

The project workflow consists of the following stages:

1. Dataset Collection: Collect images containing different types of bags.
2. Data Annotation: Label bag objects and create bounding boxes.
3. Data Preprocessing: Resize images and split the dataset.
4. Model Training: Train the YOLO26 model using the prepared dataset.
5. Model Evaluation: Evaluate model performance using evaluation metrics.
6. Model Deployment: Integrate the trained model into the website backend.
7. Detection Results: Display detection results to users.

## 7\. Dataset and Training Configuration

### A. Dataset

A dataset is a collection of images used to train the model to recognize different types of bags.

The dataset can be obtained from:

- Roboflow Universe.
- Kaggle.
- Custom image collection.
- Public datasets with appropriate licenses.

Each image must contain annotations, including bounding boxes and class labels.

### B. Dataset Splitting

Example dataset distribution:

| Dataset | Percentage | Purpose |
| --- | --- | --- |
| Training | 70% | Model training |
| Validation | 20% | Monitoring model performance |
| Testing | 10% | Final model evaluation |

### C. Training Configuration

Example training configuration:

| Parameter | Example Value |
| --- | --- |
| Model | YOLO26n |
| Epochs | 100 |
| Image Size | 640 × 640 |
| Batch Size | 16 |
| Optimizer | Model default configuration |
| Learning Rate | Model default configuration |
| Dataset Format | YOLO |
| Device | GPU / CPU |

Example Python training code:

python

```python
from ultralytics import YOLO

# Load YOLO26 model
model = YOLO("yolo26n.pt")

# Train the model
results = model.train(
    data="data.yaml",
    epochs=100,
    imgsz=640,
    batch=16
)
```

Note: The model weight filename and YOLO26 support must be verified against the installed Ultralytics version. These parameters are examples, not actual training results.

## 8\. Model Evaluation Results

Model evaluation is performed to measure how accurately the system detects bag objects.

Example evaluation table:

| Metric | Example Result |
| --- | --- |
| Precision | 92% |
| Recall | 89% |
| mAP@50 | 94% |
| mAP@50-95 | 78% |
| Accuracy | Not mandatory |

Illustrative data These values are examples for report presentation only. Replace them with actual results obtained from model training and testing.

### Definition of Evaluation Metrics

- Precision: Measures how many objects predicted as positive are actually correct.
- Recall: Measures the model's ability to detect all existing objects.
- mAP@50: Measures the average detection performance at an IoU threshold of 0.50.
- mAP@50-95: Measures average detection performance across IoU thresholds ranging from 0.50 to 0.95.
- Accuracy: Measures the percentage of correct predictions among all predictions. It is not the primary standard metric for object detection.

## 9\. Website Implementation

The website serves as an interface between users and the YOLO26 model.

### Website Pages

1. Home Page: Introduces the bag detection system.
2. Detection Page: Allows users to upload images.
3. Result Page: Displays object detection results.
4. About Page: Provides information about the project.

### Implementation Process

- Flask is used as the backend to receive uploaded images.
- The YOLO26 model processes the uploaded images.
- OpenCV assists with image processing.
- Detection results are sent back to the frontend.
- The website displays images with bounding boxes and confidence scores.

## 10\. Project Structure

Example project directory:

text

```text
bag-detection-yolo26/
│
├── dataset/
│   ├── train/
│   ├── valid/
│   └── test/
│
├── models/
│   └── best.pt
│
├── static/
│   ├── css/
│   ├── js/
│   ├── uploads/
│   └── results/
│
├── templates/
│   ├── index.html
│   ├── detection.html
│   ├── result.html
│   └── about.html
│
├── app.py
├── train.py
├── detect.py
├── data.yaml
├── requirements.txt
└── README.md
```

## 11\. How to Use the Website

The following steps explain how to use the website:

1. Run the website application using the Flask server.
2. Open the website in a browser.
3. Navigate to the Detection page.
4. Click the Upload Image button.
5. Select an image containing a bag.
6. Click the Detect button to start the detection process.
7. Wait until the system finishes processing the image.
8. View the detection results, including bounding boxes, bag categories, and confidence scores.

## 12\. Project Limitations

Some limitations of this system include:

1. The model can only detect bag categories included in the training dataset.
2. Detection accuracy depends on dataset quality and quantity.
3. Small or partially hidden objects may be difficult to detect.
4. Poor lighting conditions may affect detection performance.
5. Objects with similar shapes or colors may cause classification errors.
6. Detection performance depends on hardware specifications.
7. Real-time detection may not be available if the system only supports image uploads.
8. The model may not perform optimally in environments different from the training dataset.

## 13\. Future Development

Possible future improvements include:

- Adding more bag categories.
- Implementing real-time detection using a webcam.
- Optimizing the model to improve speed and reduce computational requirements.
- Making the website responsive for mobile devices.
- Adding detection history storage.
- Supporting video-based object detection.
- Integrating the system with CCTV for automatic monitoring.
- Increasing dataset size and diversity to improve model performance.

## Kesimpulan / Conclusion

Bahasa Indonesia:

Proyek Sistem Deteksi Tas Menggunakan YOLO26 merupakan implementasi teknologi Artificial Intelligence dan Computer Vision untuk mendeteksi serta mengklasifikasikan berbagai jenis tas secara otomatis. Dengan mengintegrasikan model YOLO26 dan website berbasis Flask, sistem ini dapat membantu pengguna melakukan deteksi objek dengan mudah, cepat, dan praktis.

English:

The Bag Detection System Using YOLO26 is an implementation of Artificial Intelligence and Computer Vision technologies to automatically detect and classify different types of bags. By integrating the YOLO26 model with a Flask-based website, this system enables users to perform object detection easily, quickly, and efficiently.

Saran untuk laporan atau tugas akhir: Pastikan hasil evaluasi, jumlah dataset, kategori kelas, dan konfigurasi training nantinya menggunakan data eksperimen yang benar-benar diperoleh. Dengan demikian, dokumentasi proyek dapat dipertanggungjawabkan secara akademis.
