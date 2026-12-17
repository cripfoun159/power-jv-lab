---
title: Super Pico Vision
category: termine
date: 2026-12-17
summary: >-
  cartouche multi-jeux RP2040 pour la Super Cassette Vision


  La Super Pico Vision est une cartouche flash multi-jeux conçue sur mesure pour
  la Yeno / Epoch Super Cassette Vision (SCV), la console 8 bits japonaise
  sortie en 1984. Basée sur un microcontrôleur RP2040 doté de 16 Mo de mémoire
  Flash, elle remplace les anciennes puces ROM masquées par une émulation
  directe sur le bus cartouche et embarque un menu de sélection 100 % natif
  affichable directement sur téléviseur CRT
---
**cartouche multi-jeux RP2040 pour la Super Cassette Vision**

La Super Pico Vision est une cartouche flash multi-jeux conçue sur mesure pour la Yeno / Epoch Super Cassette Vision (SCV), la console 8 bits japonaise sortie en 1984. Basée sur un microcontrôleur RP2040 doté de 16 Mo de mémoire Flash, elle remplace les anciennes puces ROM masquées par une émulation directe sur le bus cartouche et embarque un menu de sélection 100 % natif affichable directement sur téléviseur CRT  
  
Sur la Super Cassette Vision, le processeur principal (**NEC uPD7801G**) et le processeur vidéo (**EPOCH TV-1**) résident dans la console ; la cartouche contient uniquement la mémoire ROM du jeu (et parfois une logique de pagination ou de RAM additionnelle). La Super Pico Vision exploite la rapidité du **RP2040** pour émuler cette mémoire en temps réel directement sur le bus matériel  
  
La **Super Pico Vision** s'intègre dans le boîtier d'une cartouche d'origine, avec une découpe à prévoir pour le port USB-C. Sur mon premier prototype, le Pico était orienté vers le haut, mais il dépassait de la cartouche d'un demi-millimètre ; j'ai donc changé son orientation. L'ouverture à réaliser se situera ainsi à droite ou à gauche selon la version du Pico utilisée *(PS : la coque utilisée provient d'une cartouche dont la ROM était hors service)*.

Un modèle 3D de la coque d'origine est disponible ici, déjà pourvu de l'ouverture USB-C et du logo — imprimable en deux couleurs si vous disposez d'un système multicolore sur votre imprimante 3D.

## Deux versions matérielles

La **Super Pico Vision** existe en deux versions : l'une pour le **Purple RP2040** et l'autre pour le **YD-RP2040**. Chaque version possède un brochage différent, mais cela ne change rien au fonctionnement de la cartouche, qui reste strictement identique entre les deux modèles.

**Mise en route :** une fois le Pico soudé sur le PCB, il suffit de glisser le firmware `.uf2` sur la carte, puis d'y copier vos ROMs pour jouer sur la console.

## Les formats de cartouche pris en charge

La Super Cassette Vision a connu plusieurs formats de cartouche selon les jeux ; la Super Pico Vision sait reproduire chacun d'eux :  
  
Type de cartouche Mémoire de programme (ROM) Mémoire vive supplémentaire (RAM) Exemples  

|  | Type de cartouche | Mémoire de programme (ROM) | Mémoire vive supplémentaire (RAM) | Exemples |
| --- | ------------------------------ | -------------------------- | --------------------------------- | ---------------------------------------------------- |
|  | Cartouche simple | 8 à 128 Ko | aucune | la majorité des jeux SCV |
|  | Cartouche à RAM | 32 Ko | 8 Ko | BASIC Nyuumon, Dragon Slayer, Pop &amp; Chips, Shogi |
|  | Cartouche à RAM (grand format) | 128 Ko | 4 Ko | Pole Position II |

## Explication du firmware

La cartouche dispose de son propre firmware qui permet de charger les jeux via USB-C.

Il suffit de brancher le Pico en USB à un ordinateur : il apparaît alors comme un disque amovible nommé **« SUPERPICO »**. On y copie directement les fichiers de ROM (`.bin`, `.scv` ou `.rom`), comme on copierait n’importe quel fichier sur une clé USB.

Pour une cartouche à RAM sauvegardée (*BASIC Nyuumon*, *Dragon Slayer*, *Pop &amp; Chips*, *Shogi*, *Pole Position II*), il faut ajouter **« \[RAM\] »** à la fin du nom du fichier — par exemple `Dragon Slayer [RAM].bin` — afin que la cartouche lui réserve sa mémoire vive et sa sauvegarde.

L'une des particularités de la cartouche est de pouvoir ajouter des sauvegardes aux jeux `[RAM]` *(fonctionnalité encore en BÊTA)*. Quand vous sauvegardez avec un jeu `[RAM]`, celui-ci crée un fichier de sauvegarde qui peut ensuite être partagé avec d'autres personnes — particulièrement pratique pour la cartouche *BASIC* afin de partager ses programmes avec d'autres utilisateurs. Si vous importez une sauvegarde avec un jeu `[RAM]`, cela recharge directement le jeu avec la sauvegarde en question.

- **Retour au menu :** durant un jeu, il suffit de maintenir le bouton **PAUSE** de la console pendant quelques secondes.
- **Bouton 2 :** permet d'accéder au test de la manette afin de vérifier le joystick et chaque bouton.  

  ![](image/f5e20075-b57f-4d62-85c8-33af1a5a5dd0.png)
  ![](image/155b65e0-2864-4ccd-9fa4-b2a2bf367375.png)
- **Touche 3 :** lance un test matériel complet de la console (puces, RAM, ROM) pour s'assurer que tout fonctionne correctement.  

Le projet est disponible sur **GitHub** et sur **PCBWay** (*Shared Projects*).

**Je la vends ici :**

- **40 €** sans la coque *(frais de port inclus)*
- **50 €** avec la coque imprimée en 3D *(frais de port inclus)*

Expédition dans la plupart des pays *(frais de douane à prévoir selon certains pays)*