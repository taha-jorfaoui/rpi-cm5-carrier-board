# Carte porteuse industrielle pour Raspberry Pi Compute Module 5

> *Industrial carrier board for the Raspberry Pi CM5, designed as an Edge-AI node for predictive maintenance. 6-layer PCB, controlled-impedance routing, 80 % validation rate on the prototype.*

![Prototype](images/prototype.jpg)

## Contexte

Projet de fin d'études, OCP Maintenance Solutions, 2026. Carte porteuse pour un nœud d'Edge AI destiné à la maintenance prédictive : acquisition, stockage et traitement local des données, y compris en cas d'indisponibilité du réseau.

## Architecture

```mermaid
flowchart LR
PWR["Alimentation 12 V vers 5 V (buck)"] --> CM5
CM5["Raspberry Pi CM5"]
CM5 --- ETH["2 ports Ethernet"]
CM5 --- USB["USB 2.0 / 3.0 + USB-C, hub USB 2.0"]
CM5 -- "PCIe" --- SSD["SSD NVMe"]
CM5 --- LTE["Modem 4G LTE (Mini PCIe + micro-SIM)"]
CM5 --- SER["RS-232 / RS-485 (mode sélectionnable)"]
CM5 --- SD["microSD"]
CM5 --- IO["Boutons, LED, RTC, ventilateur, header Zigbee"]
```

## Spécifications

- Raspberry Pi Compute Module 5 (CM5)
- Interfaces : double Ethernet, USB 2.0/3.0, RS-232/RS-485, modem 4G LTE, SSD NVMe, microSD
- Alimentation 12 V vers 5 V / 9 A max, pic estimé à 8,4 A sous 5 V
- Carte de 120 × 93 mm, PCB 6 couches sous EasyEDA Pro, empilage JLCPCB JLC06161H-3313 (1,54 mm)
- Paires différentielles à impédance contrôlée : USB 90 Ω, Ethernet 100 Ω, PCIe 85 Ω, RS-485 120 Ω

## Ma contribution

Cahier des charges, architecture matérielle et bilan de puissance ; sélection des composants (contraintes techniques, disponibilité, coût, plage de température) ; schéma et intégration des blocs USB, Ethernet, RS-232/RS-485, 4G LTE et NVMe ; routage du PCB.

## Résultats

- Schéma et routage finalisés, contrôles DRC sans erreur, fichiers de fabrication préparés pour JLCPCB
- Prototype intégré et testé, **taux de validation de 80 %**
- Refroidissement actif pour maîtriser la température en fonctionnement
- Modèle d'IA quantifié déployé en local : 5,7 tokens/s mesurés en inférence

### Schéma électronique (extrait)

![Schéma](images/schema-electronique.png)

### Routage du PCB 6 couches

![Routage](images/routage-pcb-6-couches.jpg)

### Vue 3D

![Vue 3D](images/vue-3d.jpg)

## Difficultés rencontrées et ce que j'ai appris

### Deux difficultés

1. **Alimenter un module d'Edge AI sans surchauffe.** La carte porte le CM5, un SSD NVMe, un modem 4G et deux ports Ethernet : le pic estimé atteint 8,4 A sous 5 V, pour une alimentation dimensionnée à 9 A. Un refroidissement actif a été nécessaire pour maîtriser la température pendant l'inférence du modèle d'IA en local.
2. **Router des interfaces rapides sur 6 couches.** Quatre paires différentielles à impédance contrôlée (USB 90 Ω, Ethernet 100 Ω, PCIe 85 Ω, RS-485 120 Ω) doivent respecter l'empilage du fabricant (JLC06161H-3313) ; le routage a été validé par un DRC sans erreur.

### Trois apprentissages

1. **Le bilan de puissance se fait avant le schéma.** Additionner la consommation de chaque bloc donne le courant maximal, qui dicte le choix du convertisseur et du refroidissement.
2. **L'empilage du fabricant fixe les largeurs de pistes.** Les impédances USB, Ethernet et PCIe se calculent à partir de l'empilage choisi, donc ce choix se fait avant le routage.
3. **Un prototype se teste interface par interface.** Modèle d'IA (performances, puissance, chaleur), vitesses des ports, connexion 4G : tester chaque fonction séparément a conduit à un taux de validation de 80 % sur le prototype.

## Remarque

Projet réalisé pour une entreprise : seuls des extraits sont présentés ici. Les fichiers de conception (projet EasyEDA, fichiers de fabrication) ne sont pas publiés.
