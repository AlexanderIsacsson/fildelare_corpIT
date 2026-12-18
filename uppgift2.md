# Uppgift 2 - Vagrant

## 1. Installation av Vagrant
Jag installerade Vagrant på min hostdator där jag också har VirtualBox installerat. Med hjälp av Vagrant kan jag automatiskt skapa och konfigurera virtuella maskiner istället för att göra det manuellt i Virtualbox

### Kommandon och dess syfte

- `winget install --id Hashicorp.Vagrant -e` - Installera Vagrant.
- `vagrant --version` - Kontrollera att installationen lyckades.

## 2. Konfiguration av Vagrantfile
Jag skapade en separat mapp på min hostdator där jag sedan skapade en Vargrantfile. I filen bestämde jag vilket operativsystem maskinerna skulle använda, hur mycket RAM och CPU de skulle få samt deras hostname samt IP-adresser.

Jag valde Rocky Linux 9 som operativsystem eftersom det liknar Oracle Linux som jag redan jobbat i mycket.

### Kommandon och dess syfte

- `mkdir fildelare_vagrant` - Skapa en mapp för Vagrant.
- `cd fildelare_vagrant` - Gå in i mappen.
- `vagrant init` - Skapa en Vagrantfile.
- `notepad Vagrantfile` - Öppna och redigera filen.
- `vagrant validate` - Kontrollera att konfigurationen är korrekt.

Konfigurationsfilen finns här: [Vagrantfile](Vagrantfile).

## 3. Skapande av virtuella maskiner
När min Vargantfile var färdig använde jag Vagrant för att automatiskt skapa och starta mina tre vitruella maskiner. Vagrand laddade ner operativsystemet och konfigurerade maskinerna enligt inställningarna i min Vagrantfile.

### Kommandon och dess syfte

- `vagrant up --provider=virtualbox` - Skapa och starta samtliga virtuella maskiner i VirtualBox.
- `vagrant status` - Kontrollera att alla tre maskiner är igång.

## 4. Test av nätverkskommunikation
För att kontrollera att närverket fungerade anslöt jag till servern via SSH. Därefter använde jag ping för att testa om servern kunde kommunicera med båda klienterna.

### Kommandon och dess syfte

- `vagrant ssh server` - Ansluta till servern via SSH.
- `hostname` - Kontrollera serverns hostname.
- `hostname -I` - Kontrollera serverns IP-adress.
- `ping -c 4 192.168.56.11` - Testa anslutningen till klient 1.
- `ping -c 4 192.168.56.12` - Testa anslutningen till klient 2.
- `exit` - Avsluta SSH-anslutningen.

Båda klienterna svarade utan paketförlust, vilket visade att nätverkskommunikationen fungerade.

## 5. Resultat
Jag lyckades skapa och starta tre virtuella maskiner med hjälp av Vagrant. Alla maskiner fungerade och servern kunde kommunicera med båda klienterna.

Jag har lärt mig hur man använder Vagrant för att skapa virtuella maskiner automatiskt istället för att behöva göra det manuellt.
