# Uppgift 1 - NFS-server och Linuxklienter

## 1. Virtuella maskiner
Jag använder VirtualBox för att köra mina virtuella maskiner. Har sen innan en NFS-server och en Linuxklient som jag valt att återanvända, för att få en andra klient har jag klonat min första klient. Dock har jag nedgraderat min andra klient så den inte tar upp lika mycket utrymme på min hostdator.

Alla maskiner kör Oracle Linux och använder bryggade nätverkskort för att kunna kommunicera med varandra på samma lokala nätverk. Jag ansluter till de olika maskinerna via SSH från en separat dator.

## 2. Konfiguration av NFS-server
Då jag redan hade en konfigurerad "NFS_server" sen tidigare behövde jag inte installera NFS på nytt. Jag kontrollerade istället att tjänsten var aktiv och att den delade mappen /mnt/share fungerade.

Kommandon och dess syfte:

- `sudo hostnamectl set-hostname nfs-server` - Ändra serverns hostname
- `sudo systemctl status nfs-server` - Kontrollera NFS-tjänsten.
- `cat /etc/exports` - Kontrollera vilka mappar som delas ut.
- `sudo exportfs -v` - Kontrollera aktiva exporter.
- `ls -la /srv/nfs/share` - Kontrollera den delade mappens innehåll.

- `/srv/nfs/share 192.168.1.0/24(rw,sync,no_subtree_check)`

rw: Tillåter klienterna att läsa och skriva filer.
sync: Säkerställer att ändringar sparas innan servern bekräftar dem.
no_subtree_check: Inaktiverar extra kontroller av underträdet i den delade mappen.

## 3. Konfiguration av klient 1
Min första klient var redan inställd för att kunna ansluta till NFS-servern sen tidigare. Jag behövde därför bara kontrollera inställningarna och ansluta klienten till den delade mappen igen.

Kommandon och dess syfte:

- `findmnt -t nfs,nfs4` – Kontrollera om NFS-mappen är monterad.
- `cat /etc/fstab` – Kontrollera inställningarna för montering.
- `id` – Kontrollera att användaren tillhör gruppen nfsusers.
- `sudo mount /mnt/share` – Montera den delade NFS-mappen.
- `ls -la /mnt/share` – Kontrollera den delade mappens innehåll.

`192.168.1.149:/srv/nfs/share /mnt/share nfs defaults,_netdev 0 0`

- 192.168.1.149:/srv/nfs/share: Serverns IP-adress och delade mapp.
- /mnt/share: Där den delade mappen blir tillgänglig på klienten.
- nfs: Typ av filsystem.
- defaults: Använder standardinställningar.
- _netdev: Monteringen kräver en nätverksanslutning.
- 0 0: Inaktiverar dump-backup och automatisk filsystemskontroll.~

## 4. Kloning och konfiguration av klient 2
För att skapa min andra klient har jag valt att klona min redan existerande klient. Det underlättar då jag inte behöver skapa en ny VM från grunden samt konfigurera NFS från grunden. Jag minskade också mängden RAM och antalet processorer eftersom klient 2 inte behöver lika mycker resurser för denna LAB.

Kommandon som jag körde i PowerShell på hostdatorn:

- `VBoxManage clonevm "oracle_linux_dba26_aisacsson" --name "nfs_client2" --register` – Klona klient 1 och registrera den nya maskinen.
- `VBoxManage modifyvm "nfs_client2" --memory 2048 --cpus 2` – Tilldela 2 GB RAM och 2 virtuella processorer.
- `VBoxManage showvminfo "nfs_client2"` – Kontrollera maskinens inställningar.
- `VBoxManage startvm "nfs_client2"` – Starta klient 2.

Kommandon jag körde i Linux på klient 2:

- `hostname -I` – Kontrollera klientens IP-adress.
- `sudo hostnamectl set-hostname nfs-client2` – Ändra klientens hostname.
- `hostname` – Kontrollera att namnet har ändrats.
- `sudo mount /mnt/share` – Montera den delade NFS-mappen.
- `findmnt /mnt/share` – Kontrollera att monteringen lyckades.
- `ls -la /mnt/share` – Kontrollera innehållet i den delade mappen.

## 5. Test av fildelning
För att kontrollera att fildelningen fungerade mellan mina olika VM skapade jag textfiler från de två klienterna samt NFS-servern. Sedan kontrollerade jag att alla filler som jag skapat var synliga på alla tre VM.

Kommandon och dess syfte:

- `echo "Hello from client 1" > /mnt/share/client1.txt` – Skapa en textfil från klient 1.
- `echo "Testing file sharing from client 2" > /mnt/share/client2_test.txt` – Skapa en textfil från klient 2.
- `echo "Hello from NFS server" > /srv/nfs/share/server.txt` – Skapa en textfil från NFS-servern.
- `ls -l /mnt/share` – Kontrollera filerna på båda klienterna.
- `ls -l /srv/nfs/share` – Kontrollera filerna på NFS-servern.

## 6. Resultat
Allt detta resulterar i att de 3 olika maskinerna har tillgång till samma delade mapp, Maskinerna kan skapa, läsa och ändra filer i mappen.
