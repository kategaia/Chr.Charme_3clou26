# Étude de dimensionnement et de coûts

## Cluster Proxmox pour cours DevOps / Cloud

---

# 1) Besoin en ressources (capacité)

## Hypothèse raisonnable par étudiant·e (4 VM)

Tailles adaptées à un contexte pédagogique (SSH, apt, logs, charge web/db modérée).

| VM                     | vCPU       | RAM        |
| ---------------------- | ---------- | ---------- |
| Bastion                | 1          | 0,5 Go     |
| Reverse proxy NGINX    | 1          | 1 Go       |
| Web+PHP+MariaDB #1     | 2          | 2 Go       |
| Web+PHP+MariaDB #2     | 2          | 2 Go       |
| **Total / étudiant·e** | **6 vCPU** | **5,5 Go** |

---

## Total pour 40 étudiant·es

* **vCPU demandés** : 40 × 6 = **240 vCPU**
* **RAM demandée** : 40 × 5,5 = **220 Go RAM**

---

## Marges indispensables

* ~10–15% pour l’hyperviseur, buffers, cache disque
* Marge "cours" (pics simultanés : installations, tests, CI, etc.)

### ➜ Cible recommandée côté cluster

* **RAM physique** : 256 à 512 Go
* **CPU physique** : 48 à 96 cœurs

  * Surallocation vCPU typique en pédagogie : **3:1 à 5:1**

---

# 2) Stockage et réseau

## Stockage (ordre de grandeur)

Hypothèse : **20 Go par VM** (OS + paquets + logs + DB + marge)

* 160 VM × 20 Go = **3,2 To**
* Snapshots + images + marge

### ➜ Viser ~5 To utiles minimum

---

## Réseau

### Cluster Proxmox simple (ZFS local + backup)

* 2×10GbE recommandé
* 1GbE possible mais limitant

### Cluster avec Ceph (HA + réplication)

* **10GbE fortement recommandé**

---

# 3) Coût si infrastructure "on premise"

## Architecture recommandée

* **4 nœuds Proxmox**
* Stockage :

  * ZFS local + sauvegarde centrale
  * ou Ceph (plus robuste mais plus coûteux en RAM/IO)

---

## CAPEX (achat matériel)

Estimation pour serveurs formation (~24 cœurs, 256 Go RAM, NVMe, 10GbE)

* Serveurs (×4) : **20 000 à 32 000 €**
* Switch 10GbE + DAC/SFP : **1 500 à 4 000 €**
* Baie/rack + onduleur (UPS) : **1 000 à 3 000 €**
* Divers (rails, câblage, spare SSD, etc.) : **500 à 2 000 €**

### ➜ Total CAPEX estimé : **23 000 à 41 000 €**

Amortissement typique : 4–5 ans.



## Logiciels

* Proxmox VE : gratuit
* Support Proxmox : abonnement annuel par socket (optionnel)

---

# 4) Coût si location de serveurs dédiés

## Avantages

* Zéro CAPEX
* Déploiement rapide
* Maintenance matérielle déléguée

## Inconvénients

* Coût mensuel récurrent
* Dépendance WAN

---

## Scénario A – Budget

6 serveurs dédiés entrée/milieu de gamme

* 6 × 149,99 € HT/mois
* **≈ 900 € HT/mois (plancher)**

RAM à dimensionner précisément.

---

## Scénario B – Confort

4 serveurs plus puissants

* 4 × 379,99 € HT/mois
* **≈ 1 520 € HT/mois (plancher)**

---

# 5) Comparatif synthétique

## On premise

* CAPEX : 23k–41k€
* OPEX énergie : 3,2k–5,5k€/an

Amortissement exemple :

* 30k€ sur 5 ans ≈ 500 €/mois
* Énergie ≈ 270–460 €/mois

### ➜ Coût réel mensuel estimé : **770–960 €/mois**

Avec gestion matérielle à votre charge.

---

## Location dédiée

* Budget : ~900 € HT/mois
* Confort : ~1 520 € HT/mois

---

# Conclusion

* **Simplicité / rapidité / peu d’administration matérielle** → Location dédiée
* **Souveraineté / optimisation long terme / TP réseau local** → On premise

Le choix dépend principalement de :

* Capacité d’administration interne
* Budget initial disponible
* Objectifs pédagogiques (réseau local, HA, stockage distribué, etc.)