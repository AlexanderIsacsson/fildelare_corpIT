# Fildelaren - CorpIT

## Bakgrund och syfte

Syftet med denna labb är att hjälpa företaget CorpIT att ersätta OneDrive med en intern fildelningslösning i Linux.

Jag har skapat en NFS-server och två klienter samt använt Vagrant för att automatiskt skapa virtuella maskiner.

## NFS-server och Linuxklienter

Jag satte upp en NFS-server och två klienter i Oracle Linux VirtualBox. Mellan dem delar jag en mapp som alla har åtkomst till. Jag testade fildelningen genom att skapa filer från alla tre maskiner och kontrollerade att det fungerade genom att kolla att filerna syntes på alla maskiner

## Test av fildelning

<img width="2557" height="337" alt="nfs_fildelning png" src="https://github.com/user-attachments/assets/d1746b09-55c4-4261-aaa9-15699fe2df36" />

Bilden visar att NFS-servern och båda klienterna har tillgång till samma filer i den delade mappen.

## Vagrant

Med hjälp av Vagrant skapade jag automatiskt tre virtuella maskiner i VirtualBox. En server och två klienter.

Jag konfigurerade maskinerna i en Vagrantfile och testade sedan att servern kunde kommunicera med båda klienterna.

Konfigurationsfil: [Vagrantfile](Vagrantfile)

<img width="578" height="207" alt="Skärmbild 2026-12-30 153952" src="https://github.com/user-attachments/assets/f0d9ad93-d915-4b36-8476-c021c4bad21f" />

Bilden visar att Vagrant har skapat tre maskiner som alla fungerar. ^

<img width="556" height="516" alt="Skärmbild 2026-12-30 162517" src="https://github.com/user-attachments/assets/8fe0fa2c-ce3d-4634-8294-c9850b0d7962" />

Bilden visar att servern kommunicerar med båda klienterna. ^

## Dokumentation

- [Uppgift 1 - NFS](uppgift1.md)
- [Uppgift 2 - Vagrant](uppgift2.md)
- [Reflektioner](reflektioner.md)
