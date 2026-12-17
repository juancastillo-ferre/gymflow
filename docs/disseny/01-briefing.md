# Briefing de GymFlow

## Client
Club Esportiu Turó, gimnàs de barri amb 1.200 socis, 3 sales i 40 classes dirigides setmanals.

## Problema actual
Les reserves es fan per telèfon i en un full de càlcul. Hi ha classes plenes amb gent que no es presenta.

## Objectius del producte
- Reduir un 30% les places buides per absències injustificades (*no-shows*) mitjançant cancel·lació ràpida i gestió automatitzada de places.
- Disminuir un 70% les trucades i gestions manuals de reserves a recepció durant els primers tres mesos d'implantació.
- Aconseguir que almenys el 80% dels socis actius gestionin les seves reserves des del mòbil en menys d'un minut.

## Públic objectiu
- **Interfície de Soci (web responsive per a mòbil i escriptori):** Els 1.200 socis del gimnàs, amb perfils diversos (des d'usuaris joves amb altes habilitats digitals fins a socis adults amb competències digitals mitjanes o necessitats d'accessibilitat visual que reserven en hores punta).
- **Interfície de Recepció (ordinador d'escriptori i tauleta):** El personal d'atenció al públic i administració del Club Esportiu Turó encarregat de coordinar les 3 sales, els horaris i el control d'assistència.

## Requisits funcionals

### Recepció
- Crear, editar i cancel·lar el calendari setmanal de les 40 classes dirigides i definir l'aforament màxim de cadascuna de les 3 sales.
- Consultar en temps real el llistat d'inscrits per sessió i registrar l'assistència o absència (*no-show*) dels socis.
- Gestionar altes, baixes o canvis de reserva de manera manual per atendre socis presencialment o per telèfon.
- Aplicar restriccions temporals automàtiques de reserva als socis que acumulin absències sense cancel·lació prèvia.

### Soci
- Consultar l'horari setmanal de classes amb filtres per activitat, sala o franja horària i veure les places lliures en temps real.
- Reservar plaça i cancel·lar una reserva activa en un sol pas fins al temps límit establert abans de la classe.
- Apuntar-se a una llista d'espera automàtica en sessions completes i rebre un avís quan s'alliberi una plaça.
- Visualitzar les reserves properes i l'historial d'assistència des del seu perfil personal.

## Restriccions
Accessibilitat WCAG 2.2 AA, funcionament en mòbil, idioma català (amb previsió per al castellà i l'anglès).

## Funcionalitats futures
- Recordatoris automàtics abans de cada classe via notificacions *push*, correu electrònic o WhatsApp.
- Integració amb els torns d'accés del gimnàs per confirmar l'assistència automàticament.
- Sistema de valoració de classes i recomanacions personalitzades segons l'historial del soci.
- Quadre de comandament estadístic per analitzar l'ocupació per sala i franja horària.
