# Bisiklet Fiyat Tahmin Modeli

Bu proje, makine öğrenimi teknikleri kullanarak ikinci el bisikletlerin fiyatını tahmin etmek için geliştirilmiş bir modeldir. Bisikletin özelliklerine (marka, model, yaş, durum vb.) dayalı olarak en doğru fiyat tahminini sağlamayı amaçlar.

## Proje Yapısı

Projenin ana bileşeni `bisiklet_fiyati_modeli.ipynb` adlı Jupyter Notebook dosyasıdır. Bu dosya aşağıdaki adımları içermektedir:

1.  **Veri Hazırlığı:** Modelin eğitilmesi için kullanılacak verilerin (CSV dosyası) yüklenmesi ve ön işleme tabi tutulması.
2.  **Veri Bölme:** Veri setinin `X` (özellikler) ve `y` (hedef değişken) olarak ayrılması ve ardından eğitim (`train`) ve test (`test`) olmak üzere ikiye bölünmesi.
3.  **Ön İşleme ve Ölçekleme:** Sayısal verilerin `StandardScaler` kullanılarak ölçeklenmesi ve kategorik verilerin One-Hot Encoding ile dönüştürülmesi.
4.  **Model Oluşturma:** TensorFlow ve Keras kütüphaneleri kullanılarak bir Derin Öğrenme (Deep Learning) modelinin (Sequential modeli) tanımlanması.
5.  **Model Eğitimi:** Tanımlanan modelin eğitim verileri üzerinde eğitilmesi.
6.  **Tahmin ve Değerlendirme:** Eğitilen modelin test verileri üzerinde tahminler yapması ve performans metriklerinin (örneğin, Ortalama Mutlak Hata - MAE) hesaplanarak modelin başarısının değerlendirilmesi.
7.  **Model Kaydetme:** Eğitilmiş modelin daha sonra kullanılmak üzere kaydedilmesi.
8.  **Model Yükleme ve Kullanma:** Kaydedilen modelin yüklenmesi ve yeni bir veri girdisi ile tahmin yapılması.

## Kullanılan Teknolojiler

* **Python:** Projenin temel programlama dilidir.
* **TensorFlow & Keras:** Derin Öğrenme modeli oluşturmak ve eğitmek için kullanılır.
* **Pandas:** Veri işleme ve analizi için kullanılır.
* **Scikit-learn:** Veri bölme, ölçekleme ve model değerlendirme için kullanılır.
* **Jupyter:** Kodun interaktif olarak çalıştırıldığı ve görselleştirildiği ortam.

## Kurulum ve Çalıştırma

Projeyi yerel makinenizde çalıştırmak için aşağıdaki adımları izleyebilirsiniz:

1.  **Gerekli Kütüphaneleri Yükleme:**
    ```bash
    pip install tensorflow pandas scikit-learn jupyter
    ```
2.  **Jupyter Notebook'u Başlatma:**
    ```bash
    jupyter notebook
    ```
3.  **Notebook'u Açma:**
    Açılan arayüzden `bisiklet_fiyati_modeli.ipynb` dosyasını seçerek çalıştırabilirsiniz.

## Katkıda Bulunma

Projenin geliştirilmesine katkıda bulunmak isterseniz, lütfen bir "pull request" oluşturunuz veya bir "issue" açınız. Her türlü katkı memnuniyetle karşılanır.

## Lisans

[Lisans Bilgisi Buraya Gelecek]

---
Bu `README.md` dosyasını, projenizin bulunduğu GitHub deposuna ekleyebilirsiniz. Lisans bölümünü, projeniz için seçtiğiniz lisansa göre doldurmayı unutmayın.
