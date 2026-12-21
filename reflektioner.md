# Reflektioner

## Lärdomar
Jag har fått en bättre förståelse om hur NFS fungerar och hur jag kan dela filer mellan olika virtuella maskiner.

Jag har också lärt mig om hur man ta hjälp av Vagrant för att automatisera skapandet av virtuella maskiner.

## Svårigheter
Hade en del svårigheter så som att klona min virtuella maskin. Det var en ganska enkel fix då jag glömt att stänga ner maskinen innan jag försökte klona den.

Jag hade även problem att ansluta via SSH till min klonade maskin, löste det genom att byta lösenord.

Det tog även lite tid att förstå hur nätverket och IP-adresserna fungerade och hur de var kopplade mellan de olika maskinerna.

## Överväganden och beslut
Jag valde att använda mina tidigarre virtuella maskiner och klona min första klient för att spara lite tid.

Jag minskade även mängden RAM och antal processer på den nya klienten och NFS-servern då maskinerna inte behövde så mycket resurser.

## AI-användning
Har användt LLM för stöd vid felsökning, förklarning av vissa kommandon samt rekomendation av Linuxdistributionen Rocky Linux 9

När jag skulle skapa mina VM's med Vagrant.
