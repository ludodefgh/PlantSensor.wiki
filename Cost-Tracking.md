# Suivi des coûts — Myco Mini

Doc vivant. Chaque section se met à jour au fil des vrais prix vérifiés (panier LCSC réel, devis fab, devis fournisseurs) plutôt que des estimations. Dater chaque mise à jour.

## 1. Host PCB (`hardware/myco-mini-host-pcb/`)

Source de vérité pour la BOM : `hardware/myco-mini-host-pcb/bom_jlcpcb.csv`.

### Composants (2026-08-26, panier LCSC réel, complété pour 5 cartes)

| | Coût |
|---|---|
| Total panier tel quel (couvre 3 cartes, goulot = AO3401A) | $38.86 |
| Complément pour 5 cartes pile (+5× AO3401A) | +$0.49 |
| **Total composants pour 5 cartes** | **$39.35** → **$7.87/carte** |

Hors panier (à sourcer séparément) :
- `J1`/`J2` connecteurs 1×17 — estimé ~$0.40/carte
- Pile CR2032 elle-même (le BOM ne référence que le support) — estimé ~$0.40/carte

### Fabrication PCB (devis JLCPCB, 5 pcs, 2026-08-26)

| Option | Total (5 pcs) | $/carte |
|---|---|---|
| Base (HASL) | $16 | $3.20 |
| ENIG | $32 | $6.40 |
| ENIG + edge plating | $84 | $16.80 |

**Retenu : ENIG, sans edge plating** — le fin-pitch de `U2`/`U3` justifie l'ENIG, l'edge plating coûte +162% pour un problème déjà couvert par du conformal coating manuel (quasi gratuit, prévu au post-traitement).

### Total host PCB (5 cartes)

**≈ $7.87 (composants) + $6.40 (fab ENIG) + ~$0.80 (connecteurs/pile) ≈ $15.07/carte**

## 2. Breakout AN54LQ-15

*(à compléter — l'utilisateur va fournir les prix précis)*

- Module `AN54LQ-15` (Raytac) : $4.10/u à Digikey qté 1, pas de palier volume visible sur leur fiche — **devis volume à demander directement à Raytac** avant de trancher sur un design bare-chip
- Passifs environnants (`C2,C3,C10,L1,R1,Y1,Reset1,J1,J4,J5`, cf. `NRF54L_breakout/review/bom.csv`) : estimé ~$0.70/u, **pas encore vérifié LCSC**
- Fab PCB du breakout : **pas encore devisée**

## 3. Autres composants matériels

| | Statut |
|---|---|
| SHT40-AD1B-R2 (sourcé hors BOM JLCPCB, probablement Digikey) | **$1.60/u** ($16/10, vérifié 2026-08-26) — remplace l'estimation $1.79 utilisée dans la BOM |
| Boîtier (issue [#13](https://github.com/ludodefgh/PlantSensor/issues/13), Fusion 360/PETG) | pas chiffré |

## 4. Overhead business (coûts fixes à amortir, pas par-unité intrinsèquement)

| | Issue | Statut |
|---|---|---|
| Certification IC Canada (dispositif BLE) | [#15](https://github.com/ludodefgh/PlantSensor/issues/15) | pas chiffré — probablement plusieurs milliers $, à amortir sur le volume total vendu |
| Incorporation entreprise (Québec) | [#14](https://github.com/ludodefgh/PlantSensor/issues/14) | pas chiffré |

Sensibilité de la certif selon le volume (exemple à $5000/$10000, hypothétique tant que non chiffré) :

| Unités vendues | @$5000 | @$10 000 |
|---|---|---|
| 100 | $50/u | $100/u |
| 500 | $10/u | $20/u |
| 2000 | $2.50/u | $5/u |

## 5. Total par unité — historique

| Date | Composition | Total |
|---|---|---|
| 2026-08-26 | Host PCB (estimé) + breakout (estimé) + DIP switch retiré | ~$19.87 → ~$19.06 |
| 2026-08-26 | Host PCB (prix réels LCSC, 5 cartes, ENIG) + breakout (estimé) + SHT40 réel | à recalculer avec panier complet |

**Hardware direct seul ne dit pas grand-chose sur le prix de vente viable** — règle générale hardware : prix de vente ≈ 3-5× coût matériel direct pour couvrir boîtier/assemblage/SAV/marge, *avant même* d'amortir la certification (§4). Repère à garder : sous ~$60-90 de prix de vente, la structure de coût actuelle ne laisse pas de marge réelle pour un vrai produit commercialisé (cf. discussion 2026-08-26) — reste viable comme projet à prix coûtant pour la communauté si c'est l'objectif visé.
