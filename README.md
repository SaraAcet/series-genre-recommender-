# Series Genre Recommender | Dizi Türü Öneri Sistemi



Bu proje, bir dizi veri setindeki **tür (genre)** bilgilerini kullanarak türler arasındaki ilişkileri analiz eder ve kullanıcıya **tür önerileri** sunar.

Projede **Apriori** ve **FP-Growth** algoritmaları kullanılarak türler arasındaki birliktelik kuralları çıkarılır. Bu sayede belirli bir türü izleyen kullanıcıların genellikle hangi diğer türleri tercih ettiği analiz edilir.

### Özellikler

- Tür birliktelik analizi
- Apriori algoritması
- FP-Growth algoritması
- Tür öneri sistemi
- Network grafiği ile tür ilişkilerinin görselleştirilmesi
- CSV veri seti kullanımı

### Kullanılan Teknolojiler

- Python
- Pandas
- MLXtend
- NetworkX
- Matplotlib
- Jupyter Notebook

### Veri Seti

Projede kullanılan veri seti CSV formatındadır ve aşağıdaki sütunları içermektedir:

- show_id
- title
- listed_in (tür bilgileri)

### Geliştirici

Sara Acet

---

## English

This project analyzes relationships between **series genres** using **association rule mining** techniques and generates genre recommendations.

Using **Apriori** and **FP-Growth** algorithms, the system identifies genre combinations frequently watched together and suggests new genres based on these patterns.

### Features

- Genre association analysis
- Apriori algorithm
- FP-Growth algorithm
- Genre recommendation system
- Network graph visualization
- CSV dataset support

### Technologies

- Python
- Pandas
- MLXtend
- NetworkX
- Matplotlib
- Jupyter Notebook

### Dataset

The dataset is stored in **CSV format** and contains:

- show_id
- title
- listed_in (genre information)

### Author

Sara Acet