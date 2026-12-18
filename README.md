# Godot-Tetris

Godot Engine 3.6 ile geliştirilen, klasik Tetris oyun deneyimini temel alan bir 2D masa oyunu.
## Özellikler
- 7 farklı tetromino şekli
- 7 şekilli karışık parça sırası (bag/permütasyon sistemi)
- Sonraki parçaların önizlemesi
- Parça tutma (hold) desteği
- Ghost (düşecek konum) gösterimi
- Saat yönünde ve saat yönünün tersine döndürme
- Super Rotation System (SRS) benzeri kick tablosu
- Yumuşak düşüş, hızlı düşüş ve parça kilitleme
- Tam satırları temizleme
- Duraklatma ve yeniden başlatma menüsü
## Gereksinimler
- [Godot Engine 3.6](https://godotengine.org/download/3.x/)
> Bu proje `config_version=4` ve Godot 3 API'leri kullanır. Godot 4 ile doğrudan açılması önerilmez.
## Çalıştırma
1. Bu depoyu klonlayın:
   ```bash
   git clone https://github.com/UmutSanci01/Godot-Tetris.git
   cd Godot-Tetris
   ```
2. Godot 3.6'yı açın.
3. Godot proje yöneticisinde **Import** seçeneğini kullanarak klasördeki `project.godot` dosyasını içe aktarın.
4. Ana ekrandaki **Start** düğmesine basın veya Godot'da proje başlatma tuşunu kullanın.
## Kontroller
| Tuş | İşlev |
| --- | --- |
| `←` / `→` | Şekli sola veya sağa hareket ettir |
| `↓` | Hızlı düşüş |
| `↑` / `X` | Saat yönünde döndür |
| `Z` | Saat yönünün tersine döndür |
| `Boşluk` | Hızlı bırak (hard drop) |
| `C` | Şekli tut / tutulan şekli değiştir |
| `P` | Oyunu duraklat veya devam ettir |
## Proje Yapısı
```text
Godot-Tetris/
├── Board.gd / Board.tscn       # Oyun tahtası, hareket, çarpışma ve kilitleme
├── Shape.gd / Shape.tscn       # Tetromino rotasyon ve matris mantığı
├── Shapes/                     # I, J, L, O, S, T ve Z şekilleri
├── GUI/                        # Ana menü ve oyun arayüzü
├── Scripts/GameState.gd        # Oyun durumu ve puan tanımları
├── images/                     # Sprite ve arka plan görselleri
├── Main.gd / Main.tscn         # Oyun giriş noktası
└── project.godot               # Godot proje ayarları
```
## Geliştirme Durumu
Proje aktif geliştirme aşamasındadır. Puan hesaplama, seviye ilerleyişi, oyun sonu ekranı ve ses efektleri gibi bazı özellikler henüz tamamlanmış olmayabilir.
