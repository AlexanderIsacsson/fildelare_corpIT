# Uppgift 2 - Vagrant

## 1. Installation av Vagrant
Jag installerade Vagrant på min hostdator där jag också har VirtualBox installerat. Med hjälp av Vagrant kan jag automatiskt skapa och konfigurera virtuella maskiner istället för att göra det manuellt i VirtualBox.

### Kommandon och dess syfte

- `winget install --id Hashicorp.Vagrant -e` - Installera Vagrant.
- `vagrant --version` - Kontrollera att installationen lyckades.

## 2. Konfiguration av Vagrantfile
Jag skapade en separat mapp på min hostdator där jag sedan skapade en Vagrantfile. I filen bestämde jag vilket operativsystem maskinerna skulle använda, hur mycket RAM och CPU de skulle få samt deras hostnames och IP-adresser.

Jag valde till slut Oracle Linux 9 som operativsystem eftersom det är den Linuxdistribution vi tidigare har arbetat med under utbildningen. Jag använde en färdig Vagrant-box från Oracles officiella hemsida.

### Kommandon och dess syfte

- `mkdir fildelare_vagrant` - Skapa en mapp för Vagrant.
- `cd fildelare_vagrant` - Gå in i mappen.
- `vagrant init` - Skapa en Vagrantfile.
- `notepad Vagrantfile` - Öppna och redigera filen.
- `vagrant validate` - Kontrollera att konfigurationen är korrekt.

Konfigurationsfilen finns här: [Vagrantfile](Vagrantfile).

## 3. Skapande av virtuella maskiner
När min Vagrantfile var färdig använde jag Vagrant för att automatiskt skapa och starta mina tre virtuella maskiner. Vagrant laddade ner en färdig grundmall med Oracle Linux 9 och konfigurerade maskinerna enligt inställningarna i min Vagrantfile.

### Kommandon och dess syfte

- `vagrant up --provider=virtualbox` - Skapa och starta samtliga virtuella maskiner i VirtualBox.
- `vagrant status` - Kontrollera att alla tre maskiner är igång.

## 4. Test av nätverkskommunikation
För att kontrollera att nätverket fungerade på vagrant klienterna anslöt jag till vagrant servern via SSH. Jag kontrollerade även att rätt operativsystem var installerat. Därefter använde jag ping för att testa om servern kunde kommunicera med båda klienterna.

### Kommandon och dess syfte

- `vagrant ssh server` - Ansluta till servern via SSH.
- `cat /etc/os-release` - Kontrollera operativsystem och version.
- `hostname` - Kontrollera serverns hostname.
- `hostname -I` - Kontrollera serverns IP-adresser.
- `ping -c 4 192.168.56.11` - Testa anslutningen till klient 1.
- `ping -c 4 192.168.56.12` - Testa anslutningen till klient 2.
- `exit` - Avsluta SSH-anslutningen.

Båda klienterna svarade med 0% packet loss, vilket visade att nätverkskommunikationen fungerade.

## 5. Resultat
Jag lyckades skapa och starta tre virtuella maskiner med Oracle Linux 9.8 med hjälp av Vagrant. Alla maskiner fungerade och servern kunde kommunicera med båda klienterna.

Jag har lärt mig hur man använder Vagrant för att skapa virtuella maskiner automatiskt istället för att behöva göra det manuellt.
