# software-terminology-guide

#  Software Engineering Terminology: Junior to Senior

Bu rehber, profesyonel yazılım dünyasında sıkça duyacağınız ama bazen karıştırılan kritik terimleri ve konseptleri içerir.

---

##  Mimari & Genel Kavramlar

### **1. Idempotency (Eşgüçlülük)**
Bir işlemi kaç kez yaparsanız yapın, sonucun değişmemesidir. 
* **Örnek:** Bir dosyayı silme komutu (zaten silindiyse yine silinmiş kalır) veya HTTP `GET` isteği.

### **2. Race Condition (Yarış Durumu)**
İki veya daha fazla işlemin aynı veri kaynağına aynı anda erişmeye çalışıp birbirinin sonucunu bozmasıdır.
* **Çözüm:** Mutex, Lock veya Atomic işlemler.



---

##  Performans & Web

### **3. Hydration (Hidrasyon)**
Server-side rendered (SSR) bir sayfada, sunucudan gelen "cansız" HTML'in, tarayıcıda JavaScript tarafından "canlandırılması" (event listener'ların eklenmesi) işlemidir.

### **4. Technical Debt (Teknik Borç)**
"Şimdilik çalışsın da sonra düzeltiriz" denilerek yapılan kalitesiz kodun, ileride projeyi yavaşlatması ve maliyeti artırmasıdır.

---

##  DevOps & Deployment

### **5. Blue-Green Deployment**
Uygulamanın yeni versiyonunu yayına alırken kesinti yaşamamak için kullanılan yöntem. İki sistem vardır (Mavi ve Yeşil). Yeni kod Yeşile yüklenir, test edilir ve trafik bir anda oraya yönlendirilir.

### **6. Stateless vs Stateful**
* **Stateless:** Uygulama kullanıcı bilgisini (session) kendi üzerinde tutmaz (Örn: JWT). Yatayda büyümek (scaling) çok kolaydır.
* **Stateful:** Uygulama veriyi kendi hafızasında tutar. Yönetmesi daha zordur.

---

##  Temel Prensipler (Quick Table)

| Terim | Kısa Tanım | Neden Önemli? |
| :--- | :--- | :--- |
| **SOLID** | 5 Temel Tasarım Prensibi | Esnek ve sürdürülebilir kod. |
| **KISS** | Keep It Simple, Stupid | Gereksiz karmaşıklıktan kaçınma. |
| **DRY** | Don't Repeat Yourself | Kod tekrarını önleme. |
| **YAGNI** | You Ain't Gonna Need It | İhtiyaç olmayan özelliği eklememe. |

---

##  AI / LLM Terminolojisi

### **7. Hallucination (Halüsinasyon)**
Yapay zekanın (LLM) çok emin bir şekilde yanlış bilgi vermesi durumudur.

### **8. Zero-Shot Prompting**
Modele hiçbir örnek vermeden direkt olarak bir görevi yapmasını söylemektir.
