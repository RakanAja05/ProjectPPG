# Splashfall: Poison Arena

Game arena PvP 1v1 lokal (*couch multiplayer* / *split-screen* horizontal) berbasis **Unreal Engine 5**, di mana dua pemain saling berduel melempar botol racun dan memperebutkan kontrol area genangan (*poison AOE*) dalam format **Best-of-3**.

> Dokumen rencana pengerjaan dan aturan development tersedia di [`AGENTS.md`](AGENTS.md). Catatan progres dan log sesi tersedia di [`PROGRESS.md`](PROGRESS.md). Log playtest tersedia di [`docs/playtest-log.md`](docs/playtest-log.md).

---

## Fitur Utama

- **Local Split-Screen 1v1**: Dua pemain di satu PC dengan layar terbagi horizontal (P1 atas, P2 bawah), mendukung 2 gamepad PlayStation (DualShock 4 / DualSense) atau fallback Keyboard + Mouse untuk Player 1.
- **Charged Throw & Trajectory Preview**: Tahan tombol lempar untuk mengatur jarak lemparan (`MinThrowSpeed`–`MaxThrowSpeed`) sambil melihat prediksi lintasan proyektil secara *real-time*, dengan cooldown `0.75 s`.
- **Poison AOE, VFX & AOE Contest**: Botol racun pecah saat mengenai permukaan (memicu partikel splash Niagara + SFX) dan menghasilkan genangan AOE berdurasi `5 s` dengan warna pemilik (**Hijau** P1, **Ungu** P2) + partikel Niagara ringan. AOE hanya melukai lawan (`5 DPS`, tick `0.5 s`, tanpa *friendly fire* & tanpa *stacking*). AOE baru yang menimpa AOE lawan langsung **menggantikan penuh** AOE lawan tersebut.
- **Potion Resource & 5-Point Random Pickup Spawner**: Pemain mulai dengan 3 potion (maksimal 5). `BP_PotionPickupSpawner` memunculkan pickup berwarna **Biru Cyan** secara acak di 5 titik bertanda *floor pad* tiap `12 s` (maksimal 2 pickup aktif bersamaan, +1 potion, tidak bisa diambil saat 5/5).
- **Arena Simetris 60×60 m**: Dilengkapi 2 spawn berhadapan, center landmark, 8 cover simetris, 2 jalur flank, dan 5 pad titik pickup dengan material pembeda.
- **Match Loop Best-of-3 & Manual Round Reset**: `BP_MatchManager` mengatur `MainMenu` → `Intermission` (`3 s`) → `RoundActive` (`120 s`) → `RoundEnd` (`3 s`) → `MatchEnd`. Menang saat HP=0 atau HP lebih tinggi saat timeout; HP sama saat timeout menghasilkan `"DRAW - REPLAY ROUND"` tanpa poin. Reset antar ronde dilakukan manual tanpa reload level.
- **HUD, Menu & Audio**: HUD per pemain (`WBP_PlayerHUD`), Shared HUD tengah atas (`WBP_SharedHUD` skor + timer `MM:SS` + banner), `WBP_MainMenu`, `WBP_Pause`, `WBP_ResultScreen` (`REMATCH` / `MAIN MENU`) dengan fokus tombol gamepad eksplisit, serta 5 SFX dasar (throw, shatter, damage tick, pickup, round win).
- **Data-Driven Balancing (`DA_Tuning`)**: Seluruh 15 parameter gameplay tersentralisasi di `/Game/Splashfall/Blueprints/DA_Tuning`.

---

## Kontrol

| Aksi | Gamepad PlayStation (Utama) | Keyboard + Mouse (Fallback Dev P1) |
|---|---|---|
| Gerak | Left Stick | `W` `A` `S` `D` |
| Bidik / Kamera | Right Stick | Mouse |
| Charge & Lempar Potion | `R2` (Tahan lalu lepas) | Klik Kiri (Tahan lalu lepas) |
| Lompat | `Cross` (X) | `Space` |
| Pause / Resume | `Options` (`Gamepad_Special_Right`) | `P` *(di PIE)* / `Esc` *(di Packaged Build)* |
| Navigasi Menu | D-Pad / Left Stick + `Cross` | Mouse / Keyboard |

---

## Persyaratan & Cara Menjalankan

- **Engine**: Unreal Engine 5 (lihat `EngineAssociation` di `ProjectUAS.uproject`).
- **Platform**: Windows PC (1 PC, 2 gamepad PlayStation).

### Menjalankan di Unreal Editor (PIE)
1. Buka `ProjectUAS.uproject` menggunakan Unreal Editor.
2. Pastikan level aktif adalah `/Game/ThirdPerson/Lvl_ThirdPerson`.
3. Tekan **Play (PIE)** → tekan **PLAY** pada Main Menu untuk memulai match Best-of-3.
4. Untuk menguji Pause di PIE, gunakan tombol **`P`** di keyboard atau tombol **`Options`** di stik PS *(tombol `Esc` di PIE dipakai shortcut Stop-PIE Unreal Editor, namun aktif normal di Packaged Build)*.

### Setup Controller PlayStation di Windows
- **2 Stik PS (DualShock 4 / DualSense):**
  - Jika Windows/UE5 tidak membaca stik PS secara native, jalankan **DS4Windows** (profil Xbox 360) atau jalankan game via **Steam Input** agar kedua controller dikenali sebagai Gamepad 0 (P1) dan Gamepad 1 (P2).
  - Pastikan `bOffsetPlayerGamepadIds=False` di `Project Settings > Project > Maps & Modes > Local Multiplayer` (*Skip Assigning Gamepad to Player 1 = False*) saat memakai 2 stik PS.
- **Mode Dev (1 Keyboard + Mouse untuk P1, 1 Stik PS untuk P2):**
  - Aktifkan **Skip Assigning Gamepad to Player 1** (`bOffsetPlayerGamepadIds=True` di `Config/DefaultEngine.ini`) sehingga stik PS pertama otomatis mengontrol Player 2.

---

## Struktur Folder Utama

```text
ProjectUAS/
├── Config/                      # Konfigurasi engine, input, dan split-screen
├── Content/
│   ├── Characters/              # BP_Player, BP_PlayerController, Mannequin & animasi
│   ├── Components/              # Komponen Health (TakeDamage, ResetHealth)
│   ├── GameMode/                # BP_ThirdPersonGameMode
│   ├── Input/                   # IMC_Default & Input Actions (IA_Move, IA_Throw, IA_Pause, dll.)
│   ├── Splashfall/
│   │   ├── Audio/               # SFX_Throw, SFX_Shatter, SFX_DamageTick, SFX_Pickup, SFX_RoundWin
│   │   ├── Blueprints/          # BP_GameInstance, BP_MatchManager, BP_PoisonProjectile,
│   │   │                        # BP_PoisonAOE, BP_PotionPickup, BP_PotionPickupSpawner,
│   │   │                        # PDA_Tuning, DA_Tuning
│   │   ├── Materials/           # MI_Poison_P1/P2, MI_PotionPickup, MI_Arena*, MI_PickupPad
│   │   ├── UI/                  # WBP_PlayerHUD, WBP_SharedHUD, WBP_MainMenu,
│   │   │                        # WBP_Pause, WBP_ResultScreen
│   │   └── VFX/                 # NS_PoisonAOE, NS_PoisonSplash
│   └── ThirdPerson/             # Map aktif Lvl_ThirdPerson (arena 60x60 m)
├── docs/
│   └── playtest-log.md          # Template pencatatan playtest, FPS, & tuning DA_Tuning
├── AGENTS.md                    # Scope, aturan agent, dan rencana berbasis langkah (Langkah 1–8)
├── PROGRESS.md                  # Status terkini, fakta project, dan log sesi
└── ProjectUAS.uproject          # File project Unreal Engine
```
