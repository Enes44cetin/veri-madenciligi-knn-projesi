# Veri Madenciliği: NASA Uzay Cisimleri Tehlike Sınıflandırması (KNN)

Bu proje, Veri Madenciliği dersi kapsamında geliştirilmiştir. Amacı, NASA'nın 1910-2024 yılları arasında kayıt altına aldığı Dünya'ya yakın uzay cisimlerine ait verileri kullanarak, bu cisimlerin gezegenimiz için tehlikeli olup olmadığını (`is_hazardous`) tahmin etmektir. Sınıflandırma algoritması olarak **K-Nearest Neighbors (KNN)** kullanılmıştır.

## 📊 Veri Seti Hakkında Önemli Not
Projede kullanılan **NASA Nearest Earth Objects** veri seti toplam 338.199 satır ve yaklaşık 32 MB boyutundadır. GitHub'ın standart web yükleme limitlerini (25 MB) aştığı için veri seti dosyası (`.csv`) bu repoya doğrudan yüklenmemiştir. 
* Veri setine buradan ulaşabilirsiniz: https://www.kaggle.com/datasets/ivansher/nasa-nearest-earth-objects-1910-2024/data

## ⚙️ Proje Adımları ve Metodoloji

Ham veri üzerinde kurulan temel model, veri dengesizliği ve ölçek farklılıkları nedeniyle adım adım iyileştirilmiştir:

1. **Veri Ön İşleme:** * Eksik veriler (28 satır) temizlendi.
   * Modelin mesafe hesabını bozmaması için metin (string) tipli sütunlar (`name`, `orbiting_body`) veri setinden çıkarıldı.
2. **Sınıf Dengesizliğinin Giderilmesi (SMOTE):** * Veri setindeki tehlikeli cisimlerin oranı yalnızca %12.8'di. Modelin azınlık sınıfını daha iyi öğrenmesi için eğitim setine **SMOTE** tekniği uygulandı ve sınıflar eşitlendi.
3. **Özellik Ölçekleme (StandardScaler):** * KNN mesafe tabanlı bir algoritma olduğu için, farklı birimlerdeki verilerin (milyonlar mertebesindeki mesafe ile onlar mertebesindeki büyüklük) birbirini ezmemesi adına tüm özellikler standartlaştırıldı.
4. **Model Optimizasyonu:** * Farklı K komşuluk değerleri denenerek, modeli en yüksek performansa ulaştıran **K=2** değeri tespit edildi.

## 📈 Sonuçlar ve Model Performansı

Yapılan optimizasyonlar sonucunda modelin performansı ciddi şekilde artırılmıştır:

* **Temel Model (Ham Veri + K=5):** Genel doğruluk %85 olsa da, tehlikeli cisimleri yakalama oranı (Recall) sadece **%7**'de kalmıştı.
* **Final Modeli (SMOTE + Scaler + K=2):** Tehlikeli cisimleri yakalama oranı (Recall) **%58.7**'ye, F1-Skoru ise 0.12'den **0.52**'ye yükselmiştir. Genel model doğruluğu (Accuracy) **%86.00** olarak ölçülmüştür.

Elde edilen sonuçlar, KNN algoritmasında veri dengeleme ve ölçekleme adımlarının ne kadar kritik bir öneme sahip olduğunu açıkça göstermektedir.
