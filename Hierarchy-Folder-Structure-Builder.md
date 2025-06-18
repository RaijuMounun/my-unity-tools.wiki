# Hierarchy & Folder Structure Builder

![Hierarchy & Folder Structure Builder](https://raw.githubusercontent.com/username/my-unity-tools/main/docs/images/hierarchy-folder-structure-builder.png)

Unity projelerinizde tutarlı bir hierarchy ve klasör yapısı oluşturmanızı sağlayan bir editor tool'u. Bu araç, hem sahne hierarchy'si için GameObject yapıları oluşturmanıza hem de proje için klasör yapıları oluşturmanıza olanak tanır.

> **⚠️ Önemli Uyarı:** Bu tool, projenizin yapısında kalıcı değişiklikler yapar. Kullanmadan önce aşağıdaki önlemleri almanız önerilir:
> 
> - Versiyon kontrol sistemi (Git, SVN, vb.) kullanıyorsanız, değişiklikleri commit etmeden önce yapılan değişiklikleri kontrol edin
> - Önemli projelerinizde kullanmadan önce bir yedek alın veya test projesi üzerinde deneyin
> - Ekip projelerinde kullanırken, tüm ekip üyelerini yapılacak değişiklikler hakkında bilgilendirin
> - Folder yapısı oluşturma işlemi geri alınamaz, bu nedenle dikkatli kullanın

## İçindekiler

- [Özellikler](#özellikler)
- [Kurulum](#kurulum)
- [Kullanım](#kullanım)
  - [Hierarchy Builder](#hierarchy-builder)
  - [Folder Structure Builder](#folder-structure-builder)
  - [Kendi Template'lerinizi Oluşturma](#kendi-templatelerinizi-oluşturma)
- [Örnekler](#örnekler)
- [SSS](#sss)

## Özellikler

- **İki Ayrı Tool**: Hierarchy Builder ve Folder Structure Builder olarak iki ayrı tool ile daha odaklı çalışma imkanı
- **Önceden Tanımlanmış Şablonlar**: Hızlı başlangıç için hazır hierarchy ve klasör şablonları
- **Özel Şablonlar**: Kendi hierarchy ve klasör şablonlarınızı oluşturma ve kaydetme
- **Görsel Önizleme**: Şablonları uygulamadan önce görsel olarak önizleme
- **Kolay Erişim**: Unity Editor'da Tools menüsü üzerinden kolay erişim

## Kurulum

### Yöntem 1: Unity Package Olarak İçe Aktarma

1. [Releases](https://github.com/username/my-unity-tools/releases) sayfasından en son "HierarchyFolderStructureBuilder.unitypackage" dosyasını indirin
2. Unity Editor'da **Assets > Import Package > Custom Package...** seçeneğine tıklayın
3. İndirdiğiniz UnityPackage dosyasını seçin ve "Import" butonuna tıklayın

### Yöntem 2: Manuel Kurulum

1. Bu repo'yu klonlayın veya ZIP olarak indirin
2. `Assets/Editor/HierarchyFolderStructureBuilder` klasörünü Unity projenizin Assets klasörüne kopyalayın

## Kullanım

Tool'lara erişmek için Unity Editor'da üst menüden aşağıdaki seçenekleri kullanabilirsiniz:

- **Tools > Hierarchy & Folder Structure > Open Builder Tools**: Her iki tool'u da yan yana açar
- **Tools > Hierarchy & Folder Structure > Hierarchy Builder**: Sadece Hierarchy Builder'ı açar
- **Tools > Hierarchy & Folder Structure > Folder Structure Builder**: Sadece Folder Structure Builder'ı açar

### Hierarchy Builder

![Hierarchy Builder](https://raw.githubusercontent.com/username/my-unity-tools/main/docs/images/hierarchy-builder.png)

#### Hierarchy Yapısı Oluşturma

1. Hierarchy Builder penceresinden bir template seçin
2. Template'in önizlemesini kontrol edin
3. "Create Hierarchy Structure" butonuna tıklayarak seçili template'i aktif sahnenize uygulayın

#### Önceden Tanımlanmış Hierarchy Template'leri

- **Empty Scene**: Boş bir sahne yapısı
- **Basic Game Setup**: Temel oyun yapısı (GameManagement, Environment, UI, Cameras, Characters)
- **3D Game Setup**: 3D oyunlar için genişletilmiş yapı
- **2D Game Setup**: 2D oyunlar için özelleştirilmiş yapı

### Folder Structure Builder

![Folder Structure Builder](https://raw.githubusercontent.com/username/my-unity-tools/main/docs/images/folder-structure-builder.png)

#### Folder Yapısı Oluşturma

1. Folder Structure Builder penceresinden bir template seçin
2. Template'in önizlemesini kontrol edin
3. "Create Folder Structure" butonuna tıklayarak seçili template'i projenize uygulayın

#### Önceden Tanımlanmış Folder Template'leri

- **Empty Project**: Boş bir proje yapısı
- **Basic Project Structure**: Temel proje klasör yapısı
- **3D Game Project**: 3D oyunlar için genişletilmiş klasör yapısı
- **2D Game Project**: 2D oyunlar için özelleştirilmiş klasör yapısı

### Kendi Template'lerinizi Oluşturma

#### Hierarchy Template Oluşturma

1. Hierarchy Builder penceresinden "Create New Hierarchy Template" butonuna tıklayın
2. Template'e bir isim verin
3. "Add Root Node" butonu ile root node'lar ekleyin
4. Her node için "Add Child Node" butonu ile çocuk node'lar ekleyin
5. "Save Template" butonuna tıklayarak template'i kaydedin

#### Folder Template Oluşturma

1. Folder Structure Builder penceresinden "Create New Folder Template" butonuna tıklayın
2. Template'e bir isim verin
3. Klasör yollarını ekleyin (Assets klasörüne göre relatif olarak, örn. "Scripts/Managers")
4. Hızlı şablonlar ile yaygın klasör yapılarını ekleyebilirsiniz
5. "Save Template" butonuna tıklayarak template'i kaydedin

## Örnekler

### Örnek Hierarchy Yapısı

```
_GameManagement
  ├── GameManager
  ├── UIManager
  ├── AudioManager
  └── InputManager
_Environment
  ├── Lighting
  ├── Level
  └── Props
_UI
  ├── Canvas
  │   ├── MainMenu
  │   ├── HUD
  │   └── Pause
  └── EventSystem
_Cameras
  ├── MainCamera
  └── UICamera
_Characters
  ├── Player
  └── NPCs
```

### Örnek Folder Yapısı

```
Scripts/
  ├── Core/
  ├── Managers/
  ├── Player/
  ├── Enemy/
  ├── UI/
  └── Utils/
Art/
  ├── Models/
  ├── Textures/
  ├── Materials/
  ├── Animations/
  └── UI/
Prefabs/
  ├── Characters/
  ├── Environment/
  ├── UI/
  └── Effects/
Scenes/
  ├── Levels/
  └── MainMenu/
Audio/
  ├── Music/
  └── SFX/
Resources/
Editor/
```

## SSS

### Q: Template'lerim nerede saklanıyor?
A: Oluşturduğunuz tüm template'ler "Assets/Editor/Templates" klasöründe JSON formatında saklanır.

### Q: Önceden tanımlanmış template'leri silebilir miyim?
A: Hayır, önceden tanımlanmış template'ler silinemez. Ancak kendi oluşturduğunuz template'leri silebilirsiniz.

### Q: Template'leri güncelleyebilir miyim?
A: Doğrudan güncelleme özelliği bulunmamaktadır. Template'i güncellemek için yeni bir template oluşturun veya mevcut template'i silin ve yeniden oluşturun.

### Q: Oluşturulan GameObject'leri geri alabilir miyim?
A: Evet, hierarchy yapısı oluşturulduktan sonra Ctrl+Z (veya Command+Z) ile geri alabilirsiniz.

### Q: Oluşturulan klasör yapısını geri alabilir miyim?
A: Hayır, klasör yapısı oluşturulduktan sonra otomatik olarak geri alma işlemi yapılamaz. Bu nedenle, önemli projelerde kullanmadan önce yedek almanız önerilir.

---

Bu tool hakkında sorularınız veya geri bildirimleriniz varsa, lütfen [GitHub Issues](https://github.com/username/my-unity-tools/issues) üzerinden iletişime geçin. 