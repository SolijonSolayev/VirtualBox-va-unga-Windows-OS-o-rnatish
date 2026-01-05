VirtualBox — bu kompyuteringiz ichida "ikkinchi kompyuter" (virtual mashina) yaratishga imkon beruvchi bepul dastur. Bu orqali siz asosiy tizimingizga zarar yetkazmasdan Windows, Linux yoki boshqa operatsion tizimlarni o‘rnatib ishlatishingiz mumkin.

Quyida VirtualBox va uning ichiga Windows (masalan, Windows 10\) o‘rnatish bo‘yicha to‘liq qo‘llanma keltirilgan.

### ---

**1-qadam: Kerakli fayllarni yuklab olish**

Ishni boshlashdan oldin ikkita narsa kerak bo‘ladi:

1. **VirtualBox dasturi:** [virtualbox.org](https://www.virtualbox.org/) saytiga kiring va katta "Download VirtualBox" tugmasini bosing (Windows hosts versiyasini tanlang).  
2. **Windows ISO fayli:** Windows operatsion tizimining o‘rnatish fayli. Buni Microsoft rasmiy saytidan bepul yuklab olishingiz mumkin (masalan, Windows 10 yoki 11).

### **2-qadam: VirtualBox dasturini o‘rnatish**

VirtualBox o‘rnatish jarayoni oddiy dasturlarnikiga o‘xshaydi:

1. Yuklab olingan .exe faylni ishga tushiring.  
2. **Next** tugmalarini bosib davom eting.  
3. O‘rnatish paytida internet aloqasi bir muddatga uzilishi mumkin (bu normal holat, tarmoq drayverlari o‘rnatilayotgani uchun).  
4. **Install** va yakunida **Finish** tugmasini bosing.

### ---

**3-qadam: Yangi virtual mashina yaratish**

Endi Windows uchun "joy" tayyorlaymiz.

1. VirtualBox dasturini oching va yuqoridagi **New** (Yangi) tugmasini bosing.  
2. **Name (Nom):** Mashinaga nom bering (masalan, "Windows 10").  
3. **ISO Image:** Yuklab olgan Windows ISO faylingizni shu yerda tanlang.  
   * *Eslatma:* Agar "Skip Unattended Installation" (Avtomatik o‘rnatishni o‘tkazib yuborish) katagi chiqsa, unga belgi qo‘yganingiz ma’qul (qo‘lda sozlash ishonchliroq).  
4. **Hardware (Uskuna):**  
   * **Base Memory (RAM):** Kamida **4 GB (4096 MB)** ajratish tavsiya etiladi.  
   * **Processors (CPU):** Yashil chiziq chegarasida kamida **2 yadroni** tanlang.  
5. **Hard Disk (Qattiq disk):**  
   * "Create a Virtual Hard Disk Now" tanlangan bo‘lsin.  
   * Hajmini kamida **50 GB** yoki undan ko‘proq qilib belgilang.  
6. **Finish** tugmasini bosing.

### ---

**4-qadam: Windowsni o‘rnatish**

Mashina tayyor, endi uni ishga tushirib, o‘rnatishni boshlaymiz.

1. Chap tomondagi ro‘yxatdan yangi yaratilgan "Windows 10" mashinasini tanlang va **Start** tugmasini bosing.  
2. Qora ekran paydo bo‘ladi va "Press any key to boot from CD or DVD..." yozuvi chiqsa, klaviaturadagi istalgan tugmani tezda bosing.  
3. Windows o‘rnatish oynasi ochiladi:  
   * Tilni tanlang va **Next** \-\> **Install Now** ni bosing.  
   * Kalit so‘rasa, "I don't have a product key" ni tanlang (keyinroq faollashtirish mumkin).  
   * Versiyani tanlang (masalan, Windows 10 Pro) va **Next**.  
4. **Muhim joyi:** O‘rnatish turini so‘raganda **Custom: Install Windows only (advanced)** ni tanlang.  
5. Ajratilgan disk joyini (masalan, 50 GB) ko‘rasiz. Uni tanlab **Next** ni bosing.  
6. O‘rnatish boshlanadi. Bu jarayonda virtual mashina bir necha marta o‘chib-yonadi.

### ---

**5-qadam: Muhim sozlamalar (Guest Additions)**

Windows o‘rnatilib bo‘lgach, ekran kichkina bo‘lib qolishi va ishlash tezligi past bo‘lishi mumkin. Buni to‘g‘rilash uchun **Guest Additions** o‘rnatish shart.

1. Virtual mashina oynasining yuqori menyusidan **Devices** \-\> **Insert Guest Additions CD image** ni bosing.  
2. Virtual Windows ichida "This PC" (Mening kompyuterim) ga kiring.  
3. CD disk paydo bo‘lganini ko‘rasiz (VirtualBox Guest Additions). Uni oching.  
4. VBoxWindowsAdditions.exe faylini ishga tushiring.  
5. Barchasiga **Next**, **Install** deb rozilik bering.  
6. Oxirida **Reboot now** (Qayta yuklash) ni tanlang va **Finish** ni bosing.

Qayta yongandan so‘ng, ekran o‘lchami avtomatik moslashadi, fayllar almashish imkoniyati paydo bo‘ladi va tizim tezroq ishlaydi.

### ---

**Foydali maslahatlar:**

* **Sichqoncha qamalib qolsa:** Agar sichqonchangiz virtual mashina ichidan chiqmay qolsa, klaviaturadagi o‘ng tomondagi **Ctrl** tugmasini bosing.  
* **Fayl almashish:** Asosiy kompyuteringizdagi fayllarni virtual mashinaga o‘tkazish uchun "Drag and Drop" (tutatib tashlash) funksiyasini **Devices \-\> Drag and Drop \-\> Bidirectional** qilib yoqib qo‘yishingiz mumkin.
