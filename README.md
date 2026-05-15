# Kronik Böbrek Hastalığı (CKD) Erken Teşhis Modeli

Bu proje, makine öğrenmesi teknikleri kullanarak hastalara ait klinik ve laboratuvar test verileri üzerinden **Kronik Böbrek Hastalığının (Chronic Kidney Disease - CKD)** erken teşhisini yapmayı amaçlamaktadır. Projede 6 farklı makine öğrenmesi algoritması kullanılmış ve hastalık teşhisinde kritik olan "Hastayı gözden kaçırma" (False Negative) riskini en aza indirmek için özel eşik optimizasyonları (F2-Score) yapılmıştır.

## 📊 Veriseti Hakkında
Kullanılan veriseti, Apollo Hastaneleri (Hindistan) tarafından sağlanan **Early stage of Indians Chronic Kidney Disease(CKD)** verisetidir.
* **Örnek Sayısı:** 400 (250 CKD hastası, 150 Sağlıklı birey)
* **Özellik Sayısı:** 24 bağımsız değişken (11 sayısal, 14 nominal) ve 1 hedef sınıf değişkeni (class).
* **Özellikler:** Yaş, Kan Basıncı (bp), Kan Şekeri (bgr), Kan Üresi (bu), Serum Kreatinin (sc), Sodyum, Potasyum, Hemoglobin vb.
* **Dosyalar:** `chronic_kidney_disease.arff` ve `chronic_kidney_disease_full.arff`

## 🧠 Kullanılan Makine Öğrenmesi Modelleri
Performans karşılaştırması ve en iyi teşhis yeteneğine sahip olanı seçmek için, farklı matematiksel altyapılara sahip 6 temel model eğitilmiştir:
1. **K-Nearest Neighbors (KNN)**
2. **Random Forest** (Ensemble Karar Ağaçları)
3. **Support Vector Machines (SVM)**
4. **Naive Bayes**
5. **Karar Ağacı (Decision Tree)**
6. **Yapay Sinir Ağları (YSA - MLPClassifier)**

## 🚀 Projede Uygulanan Temel Adımlar

1. **Veri Ön İşleme (Data Preprocessing):** 
   - Hatalı okunan sınıf etiketleri (`ckd\t`, vb.) temizlendi.
   - Kategorik ('nominal') ve sayısal ('numeric') sütunlar otomatik tespit edildi.
   - Eksik (missing) veriler `SimpleImputer` ile dolduruldu.
   - Kategorik değişkenler `OneHotEncoder` ile dönüştürülüp `StandardScaler` ile ölçeklendirildi.
2. **Model Eğitimi ve Boru Hattı (Pipeline):** Veri kaçağını (data leakage) engellemek adına ön işlemler ve algoritmalar tek bir `Pipeline` çatısı altında toplanıp çalıştırıldı.
3. **Makine Öğrenmesi Değerlendirmeleri:** Accuracy (Doğruluk), Precision (Hassasiyet), Recall (Duyarlılık), F1-Score hesabı ile modeller karşılaştırıldı. ROC Analizi gerçekleştirildi.
4. **Eşik Optimizasyonu (F2-Score Threshold Tuning):** Tıbbi bir veri seti olduğu için, **hasta olan birine "sağlıklı" denmesi (False Negative) ölümcül bir hatadır**. Bu yüzden Recall (yakalama) metriklerini ağırlıklandıran `F2-Score` optimizasyonu kullanılarak eşik (threshold) değerleri optimize edilmiş, kaçırılan hasta sayısı başarıyla minimum seviyelere çekilmiştir.
5. **Canlı Test Simülasyonu:** Rastgele klinik veriler kullanılarak oluşturulan profilin model tarafından gerçek zamanlı değerlendirilmesini yapan bir simülasyon testi kodlanmıştır.

## 📁 Proje Dosya Yapısı
* `proje_6model.ipynb`: Modellerin kurulduğu, analizlerin, optimizasyonların ve grafiksel gösterimlerin yapıldığı ana Jupyter Notebook dosyası.
* `chronic_kidney_disease.arff`: Eğitim ve testin yapıldığı standart CKD veriseti.
* `chronic_kidney_disease.info.txt`: Araştırma arka planının ve verisetinin klinik terimlerinin açıklaması.
* `ckd_best_model.joblib`: Eğitim sonucunda en yüksek skora ulaşıp saklanan model dosyası (Deployment veya canlı kullanım amaçlı).
* `README.md`: Projenin bu açıklama belgesi.
* `LICENSE`: Proje lisans dosyası.

## 🛠 Kurulum ve Çalıştırma

Projeyi kendi bilgisayarınızda çalıştırabilmek için aşağıdaki gereksinimleri yüklemeniz gerekmektedir:

```bash
pip install scikit-learn pandas numpy matplotlib seaborn joblib shap
```

Ardından [proje_6model.ipynb](proje_6model.ipynb) dosyasını çalıştırarak modelleri eğitebilir ve tahlil test simülatöründe model testlerini gerçekleştirebilirsiniz.

