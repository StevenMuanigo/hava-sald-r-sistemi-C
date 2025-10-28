## Hava saldırı sistemi 
ÖNEMLİ NOT:Bu proje, tamamen bireysel olarak geliştirilmiştir Kodlama sürecinde herhangi bir yapay zeka aracı (ChatGPT, Copilot, vb.) kullanılmadığını gösterebilmek için kodlanmıştır eğitim, demo ve yazılım mühendisliği pratiği için paylaşılmıştır herhangi bi sorumluluk kabul edilmiyor,

## Temel özellikler

Çok Katmanlı Sensör Füzyonu (fuseSensorData)
Radar, termal, optik, akustik ve elektromanyetik sensörlerden gelen veriler birleştirilir

Hedefin pozisyonu ve hızı yaklaşık olarak hesaplanır

Hedefin gerçek olup olmadığı sinyal işleme ile belirlenir

2. Gerçek Zamanlı Güdüm Güncellemesi (realTimeComputation + adjustGuidance)
Ayrı bir thread içinde sürekli olarak hedefin yönü ve hızı güncellenir

pthread ve mutex kullanılarak senkronizasyon sağlanır

3. Güvenlik Protokolleri (safetyProtocol)
Hedefin yakınında dost birlik olup olmadığı kontrol edilir

Gerçek sistemlerdeki IFF (dost-düşman tanıma) mantığını simüle eder

4. Elektronik Karşı Önlemler (ECM) (electronicCountermeasures)
Negatif sinyaller sahte hedef (decoy) olarak algılanır

Basit sinyal analiziyle aldatma tespiti yapılır
