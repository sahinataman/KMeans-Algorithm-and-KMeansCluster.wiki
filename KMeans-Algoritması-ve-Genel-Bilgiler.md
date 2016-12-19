* K-means , bilinen kümeleme problemini çözen en basit  algoritmalarından birisidir.
* Genel kural belirli bir veri kümesini , belirli kümeler üzerinden sınıflandırmanın basit ve kolay bir yoludur.
* Temel fikir, her küme için bir tane merkez nokta tanımlamaktır.Bu merkez noktalar , farklı konuma göre farklı sonuçlara neden olacağından dikkatli bir biçimde yerleştirilmelidir.
* Bu yüzden seçim noktaları olabildiğince birbirinden uzak seçilmelidir.
* Daha sonra, her bir nokta verilen bir veri kümesine (Cluster) ait olacak şekilde ve en yakın merkez noktası ile ilişkilendirilir.
* Bu merkez noktalarına sahip Cluster lar ile en yakın Cluster  merkez noktası arasında yeni bir ilişki oluşturmanız gerekir.
* Bu şekilde bir döngü oluşturulur.
* Bu döngü sonucunda, Cluster merkezlerinde daha fazla değişiklik yapılıncaya kadar kademeli olarak Cluster ların konumlarını değiştirdiklerini görebiliriz.
* Son olarak, KMeans algoritmasının objektif en önemli amacı fonksiyonlarda gerçekleşen hataları en aza indirmektir.