# Myco — Feuille de Route Produit

> Capteur de plante connecté | BTHome · Zigbee · Matter — Fabriqué au Québec | Open firmware
> Migré depuis Google Drive vers le Wiki GitHub le 2026-09-01, dans le cadre de la consolidation
> de toute la documentation projet dans `ludodefgh/PlantSensor`.
>
> ⚠️ Certains éléments techniques ci-dessous (MCU, spacing capacitif, prix cible, état des phases)
> sont dépassés par le travail réel du repo — voir `docs/pcb-design-decisions.md` et les issues
> GitHub pour l'état technique courant. Ce document reste la référence pour la vision produit et
> les phases business, mais les détails techniques datés de mars 2026 sont à prendre avec réserve.

---

## Vision

Gamme de capteurs de plantes connectés, open firmware, intégration native Home Assistant sans configuration. Boîtiers design distinctifs (champignon, fleur) en PETG coloré. Fabriqué au Québec.

### Gamme prévue

| Modèle | MCU | Protocole | Batterie | Cible |
| :---- | :---- | :---- | :---- | :---- |
| **Myco Mini** | nRF54L15 (module AN54LQ-15 — voir note ci-dessous) | BTHome BLE | CR2032 | Autonomie maximale, ultra compact, intégration HA plug-and-play |
| **Myco Pro** | À confirmer — voir note ci-dessous | Zigbee · Matter · BLE | LiPo rechargeable USB-C | Flexibilité protocole, mesh Zigbee, utilisateurs avancés |

> **Note (2026-09-01) :** le tableau ci-dessus référençait à l'origine le module AN54LV-15 et
> EFR32MG21 pour le Pro. Le repo utilise en réalité le module **AN54LQ-15**. Le nRF54L15 supporte
> nativement le 802.15.4 (Zigbee/Matter/Thread), ce qui rouvre la question d'un PCB partagé
> Mini/Pro — un firmware dual-protocol (branche `feature/an54lq15-dual-protocol`) et une app
> compagnon Android existent déjà en développement. Voir `docs/plant-sensor-ideas.md` dans le repo
> pour l'état actuel de cette question.

### Capteurs communs aux deux modèles

- Humidité sol (capacitif intégré sur PCB)
- Température + humidité air (SHT40)
- Luminosité (BH1750)
- Batterie (ADC / diviseur résistif)

### Prix cibles

- Myco Mini : ~20–25 CAD (cible originale — le coût hardware direct mesuré est actuellement plus
  proche de ~34 CAD/unité, voir `docs/cost-tracking.md` dans le repo ; à réévaluer)
- Myco Pro : TBD

---

## État actuel — Mars 2026 (voir repo pour l'état réel courant)

| Élément | Statut (mars 2026) |
| :---- | :---- |
| Prototype XIAO nRF52840 | ✅ Validé — 2 unités en production dans HA, 1 unité tests batterie |
| PCB custom Myco Mini v1 | 🔄 Design en cours (KiCad) |
| Firmware Zephyr | 🔜 Prochain chantier majeur |
| Boîtier | 🔄 v1 PLA fonctionnel, v2 PETG à concevoir |
| Myco Pro | 📋 Planifié, pas démarré |

> Cet état est dépassé — le Host PCB v1.0.0 est routé, DRC propre, mergé sur `main`, et déjà
> commandé chez JLCPCB. Voir `CLAUDE.md` et les issues GitHub du repo pour l'état réel.

---

## Phase 1 — Validation Prototype ✅ EN COURS

**Objectif :** Confirmer stabilité, autonomie, et précision capteurs avant d'investir dans le PCB custom.

- [ ] Valider autonomie réelle sur 4–8 semaines (proto avec MOSFET boost control) — issue #3
- [ ] Valider stabilité BTHome + HA sur la durée (pas de déconnexions intempestives)
- [ ] Valider précision capteur sol capacitif (tendances cohérentes)
- [ ] Documenter tous les irritants pour correction sur PCB v1

**Critères de passage à la Phase 2 :**

- Autonomie conforme aux attentes (~1–2 ans sur proto = bon signal)
- Aucune instabilité BLE notable
- Valeurs capteurs cohérentes et exploitables

---

## Phase 2 — PCB Custom Myco Mini v1 🔄 EN COURS

**Objectif :** Premier PCB custom Myco Mini, propre et production-ready.

**Hardware**

- [ ] Finaliser schématique KiCad (MCU AN54LQ-15, XC9145, SHT40, BH1750)
- [ ] Finaliser géométrie traces capteur sol — voir issue #24 (spacing corrigé 0.15→0.75mm,
      profondeur de champ toujours limitée, piste V2 topologie différente à l'étude)
- [ ] Confirmer empreinte cristal LFXO — voir issue #10
- [ ] Concevoir jig pogo pins SWD pour programmation
- [ ] Intégrer protection inverse polarité CR2032 — fait (Q1/AO3401), voir issue #17 (fermée)
- [ ] Commande proto JLCPCB — fait, Host PCB v1.0.0 commandé

**Firmware**

- [ ] Porter BTHome BLE advertising sur Zephyr RTOS
- [ ] Configurer drivers natifs Zephyr : SHT40, BH1750, SAADC
- [ ] DeviceTree overlay pour pinout nRF54L15
- [ ] Valider deep sleep Zephyr — attention issue #19 (I2C pins flottants quand SENSOR_EN bas)

**Validation PCB**

- [ ] Vérifier assemblage PCBA JLCPCB (Basic Parts vs Extended Parts)
- [ ] Tester autonomie PCB vs prototype
- [ ] Comparer précision capteur sol intégré vs module externe
- [ ] Voir aussi issue #23 (EMC — plans de masse fragmentés, non-bloquant)

---

## Phase 3 — Boîtier Myco

**Objectif :** Boîtiers distinctifs qui différencient Myco visuellement.

- [ ] Prototyper forme champignon (PETG, P1S) — issue #13
- [ ] Prototyper forme fleur (PETG, P1S)
- [ ] Intégrer contraintes PCB v1 (dimensions, accès pogo pins, ouverture capteur sol)
- [ ] Ventilation latérale SHT40 (fentes haut + bas — critique) — issue #4
- [ ] Ouverture directe BH1750 (pas de fenêtre PETG transparent)
- [ ] Tester résistance humidité PETG en conditions réelles
- [ ] Définir palette de couleurs (vert en priorité)
- [ ] Évaluer finitions alternatives pour volumes > 200 unités

---

## Phase 4 — Variantes Alimentation

**Objectif :** Préparer la version LiPo pour Myco Pro.

- [ ] Évaluer si PCB partagé Myco Mini / Pro est faisable — question rouverte, voir note en haut
      de page et `docs/plant-sensor-ideas.md` dans le repo
- [ ] Valider circuit charge LiPo + USB-C pour Myco Pro
- [ ] Définir autonomie cible Myco Pro (rechargeable → pas la même contrainte)

---

## Phase 5 — Myco Pro (Zigbee / Matter)

**Objectif :** Valider le choix MCU et démarrer le design.

- [ ] Réévaluer le MCU Pro à la lumière du support 802.15.4 natif du nRF54L15 (voir note en haut
      de page) avant de statuer définitivement sur une puce dédiée type EFR32MG21
- [ ] Confirmer support Zigbee + Matter + BLE sur même chip
- [ ] Décision finale MCU Pro

---

## Phase 6 — Validation Produit

**Objectif :** Tester le produit complet, collecter du feedback avant lancement.

- [ ] Assembler 5–10 unités complètes (PCB v1 + boîtier final)
- [ ] Tests terrain prolongés (chez soi + proches non-techniques)
- [ ] Post r/homeassistant pour feedback communauté
- [ ] Ajuster design selon retours
- [ ] Définir prix final (cible originale : ~20–25 CAD Myco Mini — à réévaluer, voir
      `docs/cost-tracking.md`)

---

## Phase 7 — Mise en Marché

**Légal & Business**

- [ ] Incorporation entreprise au Québec — issue #14
- [ ] Assurance responsabilité produit
- [ ] Conditions d'utilisation + avertissements

**Certification**

- [ ] Certification IC Canada — issue #15 (module AN54LQ-15 pré-certifié FCC/IC/CE — valider couverture)
- [ ] FCC si ventes aux États-Unis envisagées

**Production première run**

- [ ] Jig de programmation SWD (pogo pins)
- [ ] Script de test fonctionnel automatisé (BLE + valeurs capteurs)
- [ ] Commande 30–50 unités JLCPCB PCBA
- [ ] Emballage (boîte kraft, QR code instructions)

**Lancement**

- [ ] Page Tindie
- [ ] Post de lancement r/homeassistant
- [ ] Premières 30–50 unités

---

## Questions Ouvertes

| Question | Priorité | Notes |
| :---- | :---- | :---- |
| PCB partagé Mini / Pro faisable? | Haute (rouverte) | nRF54L15 supporte le 802.15.4 nativement — firmware dual-protocol déjà en développement, voir branches `feature/an54lq15-*` |
| Topologie V2 du capteur sol capacitif | Moyenne | Peigne interdigité coplanaire limité à ~1mm de pénétration même avec spacing corrigé — électrodes plus larges à l'étude, voir issue #24 |
| Ventes Canada seulement ou inclure USA (FCC)? | Basse | Module pré-certifié FCC |
| Nom de domaine + handles réseaux sociaux | Basse | Nom "Myco" déjà validé — à réserver tôt avant lancement |

---

## Idées Backlog (non planifiées)

- Dashboard HA personnalisé par plante
- OTA firmware via BLE (Nordic DFU) — complexe, bas sur priorité
- Application mobile dédiée — un premier jet existe déjà côté dual-protocol (app compagnon
  Android Kotlin/Compose pour la config BLE/Zigbee), à évaluer si ça devient le socle
- Emballage éco-responsable (kraft, sans plastique)

---

## Décisions Produit Clés (historiques — mars 2026)

| Sujet | Décision | Raison |
| :---- | :---- | :---- |
| Protocole Mini | BTHome BLE | Autodiscovery HA, zéro config, ultra low power |
| Protocole Pro | Zigbee / Matter / BLE | Flexibilité maximale |
| Capteur sol | Capacitif intégré PCB | Pas de corrosion, intégré, coût minimal |
| Finition PCB | ENIG | Résistance corrosion pour traces sol exposées |
| Alimentation Mini | CR2032 | Autonomie 3–5 ans, format compact |
| Alimentation Pro | LiPo + USB-C | Rechargeable, pas de contrainte autonomie extrême |
| Boîtiers | Champignon + fleur, PETG coloré | Différenciateur visuel fort |
| Nom | Myco | Court, nature/tech, cohérent avec forme champignon |
| Fabrication | JLCPCB PCBA + LCSC | Coût optimal pour petites séries |
| Open firmware | Oui | Argument de vente fort pour communauté maker/HA |

> Décisions MCU (module, choix Pro) et capteur sol (géométrie précise) retirées de ce tableau —
> périmées, voir `docs/pcb-design-decisions.md` dans le repo pour le détail à jour.

> Pour le détail des évaluations techniques et alternatives rejetées : `docs/pcb-design-decisions.md`
> et `docs/proto-history.md` dans le repo.
