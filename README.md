# Data Science Intern Case Study — Physical Medicine & Rehabilitation

Name Surname: Zeynep Aydınlı  
Email: zeyaydinli@gmail.com

Bu repo, 2235 gözlem ve 13 özellikten oluşan veri seti için EDA ve model-hazır (model-ready) veri hazırlama çalışmasını içerir.  
Hedef değişken: TedaviSuresi (işlenmiş hali: `TedaviSuresi_sessions`).

## İçerik
- notebooks/ — EDA ve ön işleme adımlarının işlendiği notebook(lar)
- data/raw/ — Ham veri (Excel/CSV)
- data/processed/ — Model-ready çıktı (örn. `model_ready.csv` / `.parquet`)
- reports/ — EDA özet dokümanı (opsiyonel)
- src/ — (opsiyonel) tekrar kullanılabilir yardımcı fonksiyon/pipeline dosyaları
- README.md — bu dosya

## Kurulum
```bash
pip install -r requirements.txt
# veya conda:
# conda install -c conda-forge pandas numpy scikit-learn matplotlib seaborn openpyxl pyarrow
