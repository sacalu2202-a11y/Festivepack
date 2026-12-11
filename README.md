# FestivePack – resource pack FestiveCraft S2

Sunete custom pentru evenimentele de pe server (Daniel băiatul vulture, Fănică).

**Link pentru server** (în `plugins/FestivePack/config.yml`, cu `mod: link`):

```
https://raw.githubusercontent.com/sacalu2202-a11y/festivepack/main/pack.zip
```

## Cum schimbi un sunet

1. Intră în `pack/assets/festive/sounds/daniel` sau `.../fanica`.
2. **Add file → Upload files**, trage fișierul tău `.ogg` cu **exact același nume** ca cel vechi (ex. `buna.ogg`) și apasă **Commit changes**.
3. Așteaptă 1–2 minute: GitHub face singur `pack.zip` nou (vezi tab-ul **Actions**).
4. Pe server scrie `/festivepack reload`. Dacă se încarcă tot cel vechi, mai așteaptă câteva minute (GitHub ține link-ul în cache ~5 minute) și dă reload din nou.

## Sunetele

| Fișier | Când se aude | Cine aude |
|---|---|---|
| `daniel/raspuns.ogg` | Daniel răspunde la fraza din chat | cei din apropiere |
| `daniel/urmarire.ogg` | Daniel îți scrie o replică cât te urmărește | doar ținta |
| `daniel/ascuns.ogg` | Daniel se ascunde după ce te-ai uitat la el | doar ținta |
| `daniel/atac.ogg` | Daniel începe să atace | cei din apropiere |
| `daniel/omorat.ogg` | Daniel omoară pe cineva | tot serverul |
| `fanica/buna.ogg` | „Bună!” înainte de lovitură | cei din apropiere |
| `fanica/lovitura.ogg` | după ce te lovește | cei din apropiere |
| `fanica/prins.ogg` | când îl prinzi | cei din apropiere |
| `fanica/ratare.ogg` | când fugi și ratează | cei din apropiere |
| `fanica/stire.ogg` | BREAKING NEWS | tot serverul |
| `fanica/omorat.ogg` | Fănică omoară pe cineva | tot serverul |

## Reguli pentru fișiere

- `.ogg` (Ogg Vorbis), **mono**, scurte (câteva secunde).
- Fără poză în fișier: la export în Audacity, în *Metadata editor* șterge rândul `METADATA_BLOCK_PICTURE`.
- Nume doar cu litere mici, fără spații sau diacritice.
