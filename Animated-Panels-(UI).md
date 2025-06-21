# AnimatedPanels - Generic Panel Navigation System

Unity'de çoklu panel geçişleri için generic ve yeniden kullanılabilir bir çözüm. DOTween ile smooth animasyonlar sağlar ve event-driven architecture kullanır.

## Özellikler

- **Generic Yapı**: Herhangi bir UI projesinde kullanılabilir
- **Event Uyumlu**: UnityEvent sistemi ile esnek entegrasyon
- **Yumuşak Animasyonlar**: DOTween ile profesyonel geçişler
- **Loop Navigation**: İsteğe bağlı döngüsel navigasyon
- **Direct Navigation**: Belirli panele direkt geçiş
- **Progress İzleme**: Panel durumu takibi

## Kurulum

### 1. UnityPackage İndirme

1. [Releases](https://github.com/RaijuMounun/my-unity-tools/releases) sayfasından `AnimatedPanels_System_v1.0.unitypackage` dosyasını indirin
2. Unity Editor'da **Assets > Import Package > Custom Package...** seçeneğine tıklayın
3. İndirdiğiniz UnityPackage dosyasını seçin ve "Import" butonuna tıklayın

### 2. Dependencies

Bu sistem DOTween paketini gerektirir. Releases sekmesinden indirirseniz asset'e DOTween paketi dahil.
Eğer projenizde yüklü değilse:

1. **Window > Package Manager** açın
2. **+** butonuna tıklayın
3. **Add package from git URL** seçin
4. `com.demigiant.dotween` yazın ve **Add** butonuna tıklayın


## Temel Kullanım

### 1. Script Ekleme

```csharp
using CharacterCreation;

public class Script : MonoBehaviour
{
    [SerializeField] private AnimatedPanels panelController;
}
```

### 2. Inspector Ayarları

- **Panels**: RectTransform array'ine panellerinizi sürükleyin
- **Transition Duration**: Animasyon süresi (varsayılan: 0.5f)
- **Transition Ease**: Animasyon eğrisi (varsayılan: InOutSine)
- **Loop Navigation**: Son panelden sonra ilk panele dönüş
- **Allow Back On First Panel**: İlk panelde geri tuşu çalışsın mı?

### 3. Basit Navigasyon

```csharp
// İleri git
panelController.GoNext();

// Geri git
panelController.GoBack();

// Belirli panele git
panelController.GoToPanel(2);

// İlk panele dön
panelController.ResetToFirst();
```

## 🎨 Event Sistemi

### Event Listesi

| Event                  | Açıklama                                   | Parametre        |
| ---------------------- | ------------------------------------------ | ---------------- |
| `onPanelChanged`       | Panel değiştiğinde                         | `int panelIndex` |
| `onFirstPanelReached`  | İlk panele ulaşıldığında                   | -                |
| `onLastPanelReached`   | Son panele ulaşıldığında                   | -                |
| `onNextRequested`      | İleri tuşuna basıldığında (son paneldeyse) | -                |
| `onBackRequested`      | Geri tuşuna basıldığında (ilk paneldeyse)  | -                |
| `onTransitionStart`    | Animasyon başladığında                     | -                |
| `onTransitionComplete` | Animasyon bittiğinde                       | -                |

### Event Kullanımı

```csharp
// Panel değiştiğinde
panelController.onPanelChanged.AddListener((index) => {
    Debug.Log($"Panel {index} aktif");
});

// Son panele ulaşıldığında
panelController.onLastPanelReached.AddListener(() => {
    Debug.Log("Son panel!");
});

// İleri tuşuna basıldığında (son paneldeyse)
panelController.onNextRequested.AddListener(() => {
    // Karakter oluştur, özet göster vs.
});
```

## Property'ler

```csharp
int currentIndex = panelController.CurrentIndex;        // Mevcut panel
int totalPanels = panelController.PanelCount;          // Toplam panel sayısı
bool isTransitioning = panelController.IsTransitioning; // Animasyon durumu
bool isFirst = panelController.IsOnFirstPanel;         // İlk panelde mi?
bool isLast = panelController.IsOnLastPanel;           // Son panelde mi?
```

## Gelişmiş Kullanım

### Buton Durumu Yönetimi

```csharp
private void UpdateButtonStates()
{
    nextButton.interactable = !panelController.IsOnLastPanel;
    backButton.interactable = !panelController.IsOnFirstPanel;
}
```

### Progress Bar

```csharp
private void UpdateProgressBar()
{
    float progress = (float)panelController.CurrentIndex / (panelController.PanelCount - 1);
    progressSlider.value = progress;
}
```

### Animasyon Sırasında UI Kilitleme

```csharp
panelController.onTransitionStart.AddListener(() => {
    SetAllButtonsInteractable(false);
});

panelController.onTransitionComplete.AddListener(() => {
    SetAllButtonsInteractable(true);
});
```

## Örnek Senaryolar

### Karakter Oluşturma

```csharp
panelController.onNextRequested.AddListener(() => {
    // Son panelde ileri tuşuna basıldığında
    ShowCharacterSummary();
    CreateCharacter();
});
```

### Ayarlar Menüsü

```csharp
panelController.onBackRequested.AddListener(() => {
    // İlk panelde geri tuşuna basıldığında
    SaveSettings();
    ReturnToMainMenu();
});
```

### Tutorial Sistemi

```csharp
panelController.onPanelChanged.AddListener((index) => {
    ShowTutorialStep(index);
    UpdateTutorialProgress(index);
});
```

## Debug Araçları

Inspector'da sağ tık → Context Menu:

- **Reset Panels**: Panelleri başlangıç durumuna getir
- **Go Next**: Test için ileri git
- **Go Back**: Test için geri git

## Notlar

- Panel genişlikleri eşit olmalı (farklıysa animasyon bozulabilir, test etmedim)
- Event'ler null-safe, boş bırakılabilir
- Namespace `CharacterCreation` kullanılıyor, değiştirebilir veya silebilirsiniz. Export almadan önce yapmayı unuttum ve pek umursamadım.

## Yeniden Kullanım

Bu sistemi başka projelerde kullanmak için:

1. `AnimatedPanels.cs` dosyasını kopyalayın
2. `CharacterCreation` namespace'ini değiştirin
3. DOTween paketinin yüklü olduğundan emin olun
4. Panellerinizi atayın ve event'leri bağlayın

## UnityPackage İçeriği
(Test etmedim, CharacterCreation veya benzeri bir parent klasör ile gelebilir)

```
AnimatedPanels.unitypackage
├── Scripts/
│   ├── AnimatedPanels.cs
│   └── AnimatedPanelsExample.cs
└── Dependencies/
    └── DOTween (Gerekli)
```

## Destek

Bir hata bildirmek veya özellik önermek için:

- [Issue oluşturun](https://github.com/RaijuMounun/my-unity-tools/issues/new)

---

**Versiyon**: 0.1  
**Unity**: 2021.3+
**Dependencies**: DOTween  
**Lisans**: MIT
