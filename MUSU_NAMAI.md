# Mūsų namai – peržiūrėta kopija

Bazė: blakeblackshear/frigate-hass-integration v5.16.0 (b62b56a, 2026-12-06; anksčiau 46403b3 v5.15.7). v5.16.0 peržiūrėta 2026-12-06 – saugu: MQTT laukimas + taisymo pranešimas, `sort` parametras įvykiams, latest.jpg `height` (Frigate 0.15+), įrašai pagal laiko žymą (pusvalandžio zonos ir vasaros laikas), vertimai. Naujų priklausomybių, išorinių ryšių ar neautentifikuotų kelių nėra. v5.15.7 – VOD parašo saugumo pataisa (2026-11-22). Saugumo peržiūra 2026-11-08 – kenkėjiško kodo nerasta.

Mūsų pakeitimai (turi likti po kiekvieno atnaujinimo):
- Pranešimų nuorodos be prisijungimo (notification proxy) – pagal nutylėjimą IŠJUNGTOS; įjungus – galioja 1 val. (`config_flow.py`, `views.py`).

Atnaujinimai – tik po peržiūros (savaitinė patikra kartu su Dreame / VW).
