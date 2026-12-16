# Gestion des périphériques sous Linux

## Introduction

Chaque périphérique se voit assigné un "driver", quel que soit son mode de connection à la machine


##  Connexion en USB

Etape 1: identifier le bus USB:
```
$ lsusb
```

Ceci doit amener pour le périphérique concerné une ligne comme celle-ci:
```
Bus 001 Device 005: ID 10c4:ea60 Silicon Labs CP210x UART Bridge
```
La connexion à la machine doit nécéssairement être percue par le kernel, on doit donc retrouver dans le log kernel l'entrée correspondante.
Par exemple, avec cette commande exécutée juste après la connexion physique:
```
$ dmesg | tail -20
```
On doit retrouver des lignes correspondant à la connexion de l'appareil.

Ici pour une imprimante, ça ressemblera à ceci:
```
[1825902.034155] usb 1-3: new full-speed USB device number 48 using xhci_hcd
[1825902.184274] usb 1-3: New USB device found, idVendor=0922, idProduct=0027, bcdDevice= 1.12
[1825902.184295] usb 1-3: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[1825902.184303] usb 1-3: Product: DYMO LabelWriter Wireless
[1825902.184309] usb 1-3: Manufacturer: DYMO
[1825902.184315] usb 1-3: SerialNumber: 1731005271500
[1825902.197116] usblp 1-3:1.0: usblp0: USB Bidirectional printer dev 48 if 0 alt 0 proto 2 vid 0x0922 pid 0x0027
```

Les drivers de périphériques sont souvent chargés sous forme de module dynamiques.
On peut voir tous les modules chargés avec:
```
$ lsmod
```
(typiquement entre 200 et 300)

Le driver à considérer peut-être déduit des informations ci-dessus.
Par exmple, ici, il est "mappé" sur
`/dev/usb/lp0`

("`lp`" signifiant "_Line Printer_", ce périphérique sera donc vu comme un imprimante.)

On peut ensuite vérifier le driver avec la commande 
`udevadm`, qui est l'outil de gestion des "devices":
```
$ udevadm info -a -n /dev/usb/lp0
```
(Remplacer le chemin `/dev/usb/lp0` par celui trouvé plus haut).

L'option `-n` permettant de préciser le périphérique qui nous intéresse, et `-a` indiquant que l'on souhaite une énumération complète
(on peut aussi essayer sans cette dernière option).

On peut ensuite avoir des infos sur le driver avec:
```
$ modinfo NOM-DRIVER
```

Dans l'exemple ici: `modinfo usblp`





