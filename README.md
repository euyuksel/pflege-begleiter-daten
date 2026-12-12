# pflege-begleiter-daten

Aktuelle Leistungsbeträge der Pflegeversicherung für die App Pflege-Begleiter. Die App liest `rules.json` über
`https://raw.githubusercontent.com/euyuksel/pflege-begleiter-daten/main/rules.json` und übernimmt die Datei nur,
wenn `updated` neuer ist als ihr eigener Stand und `version` von der App unterstützt wird.

## Tutarlar nasıl güncellenir

1. `rules.json` dosyasını aç, kalem simgesiyle düzenle.
2. Eski dönemleri silme. `periods` listesinin sonuna yeni bir dönem ekle (`"from": "2027-01-01"` ve yeni tutarlar).
3. `updated` alanını bugünün tarihine çek (YYYY-AA-GG). Artmazsa telefonlar dosyayı almaz.
4. Gerekirse `notice` metnini güncelle ve commit et. Telefonlar en geç bir gün içinde yeni değerleri alır.
5. Uygulamanın bir sonraki sürümünden önce aynı içeriği uygulama reposundaki `docs/rules.json` dosyasına kopyala.

Dosyanın yapısı değişirse (yeni zorunlu alan) `version` artırılmalı ve uygulamada `SUPPORTED_RULES_VERSION` yükseltilmeli.
Bu repo herkese açık olmalı; uygulamanın kodu burada değil.
