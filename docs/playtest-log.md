# Playtest Log — Splashfall: Poison Arena

Dokumen pencatatan hasil playtest internal (`L6-C3`), playtest ≥ 3 sesi / ≥ 6 match penuh dengan 2 gamepad PS (`L7-ALL1`), evaluasi performa split-screen (`L7-B2`), dan tuning parameter melalui `DA_Tuning` (`L7-A1`).

---

## 1. Playtest Internal 1 (`L6-C3`)

- **Tanggal:** YYYY-MM-DD
- **Build / Mode:** PIE / Packaged Build #2
- **Perangkat Kontrol:** [ ] 2× PS Controller (DS4/DualSense) | [ ] 1× K+M + 1× PS Controller
- **Penguji:** ___

### Checklist Cepat
- [ ] Alur penuh: Main Menu → Best-of-3 → Result → Rematch → Main Menu tanpa crash
- [ ] Split-screen horizontal nyaman (atau perlu evaluasi vertikal / arena 40×40 m)
- [ ] AOE contest (replace penuh) terasa adil & responsif
- [ ] Pickup spawner 5 titik acak (interval 12 s, maks 2 aktif, cap 5/5) berjalan lancar
- [ ] VFX Niagara (impact splash + AOE hijau/ungu) & 5 SFX terdengar jelas tanpa lag
- [ ] Pause menu (`Options` / `P` / `Esc`) & navigasi gamepad berjalan tanpa kehilangan fokus

### Catatan Feel Arena (`L6-C1`)
- Ukuran 60×60 m: ___ *(pas / terlalu luas → pertimbangkan 40×40 m)*
- Posisi 8 cover, center pillar, 2 flank, & 5 pickup pad: ___

---

## 2. Log Sesi Playtest (`L7-ALL1` — Target ≥ 3 Sesi, ≥ 6 Match)

| Sesi | Tanggal | Jumlah Match | Skor Match | Durasi Rata-Rata Ronde | Temuan Utama / Bug |
|---|---|---|---|---|---|
| Sesi 1 | | | | | |
| Sesi 2 | | | | | |
| Sesi 3 | | | | | |

---

## 3. Uji Performa Split-Screen (`L7-B2` — Target ≥ 30 FPS, Ideal 60 FPS)

| Skenario | FPS Min | FPS Rata-Rata | Catatan Scalability / Partikel |
|---|---|---|---|
| Idle / awal ronde (0 AOE) | | | |
| Duel normal (2–4 AOE aktif) | | | |
| Stress test (≥ 6 AOE aktif + splash) | | | |

---

## 4. Log Tuning `DA_Tuning` (`L7-A1` — Nilai Final untuk GDD Lampiran A)

| Parameter | Baseline (§4) | Uji 1 | Uji 2 | Nilai Final | Alasan Perubahan |
|---|---|---|---|---|---|
| `MaxHP` | 100 | | | | |
| `InitialPotionCount` / `MaxPotionCount` | 3 / 5 | | | | |
| `ThrowCooldown` | 0.75 s | | | | |
| `MinThrowSpeed` / `MaxThrowSpeed` | 600 / 2200 | | | | |
| `AOERadius` | 275 uu | | | | |
| `AOEDuration` | 5.0 s | | | | |
| `PoisonDamagePerTick` (per `0.5 s`) | 2.5 (5 DPS) | | | | |
| `PickupSpawnInterval` / `MaxActivePickups` | 12 s / 2 | | | | |
| `RoundDuration` | 120 s | | | | |

---

## 5. Daftar Bug & Prioritas (`L7-A2` / `L7-B1`)

| ID | Prioritas (P0/P1/P2) | Deskripsi Bug | Langkah Reproduksi | Status |
|---|---|---|---|---|
| BUG-01 | | | | |
