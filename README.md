# Fildelaren - CorpIT

## Bakgrund och syfte

Syftet med denna labb är att hjälpa företaget CorpIT att ersätta OneDrive med en intern fildelningslösning i Linux.

Jag har skapat en NFS-server och två klienter samt använt Vagrant för att automatiskt skapa virtuella maskiner.

## NFS-server och Linuxklienter

Jag satte upp en NFS-server och två klienter i Oracle Linux VirtualBox. Mellan dem delar jag en mapp som alla har åtkomst till. Jag testade fildelningen genom att skapa filer från alla tre maskiner och kontrollerade att det fungerade genom att kolla att filerna syntes på alla maskiner

## Screenshots

### Test av fildelning

Bilden visar att NFS-servern och båda klienterna har tillgång till samma filer i den delade mappen.


