=== ilGhera Carta della Cultura for WooCommerce ===
Contributors: ghera74
Tags: woocommerce, carta della cultura, payment gateway, bonus cultura, checkout
Version: 1.0.13
Stable tag: 1.0.13
Requires at least: 5.0
Tested up to: 7.2
WC tested up to: 11.3.2
License: GPLv3
License URI: https://www.gnu.org/licenses/gpl-3.0.html

Abilita in WooCommerce il pagamento con Carta della Cultura.

== Description ==

Il plugin consente di abilitare sul proprio store il pagamento con Carta della Cultura.
In fase di checkout, il buono inserito dall'utente verrà verificato per validità, credito disponibile e pertinenza in termini di tipologia di prodotto.


= Nore importanti =
Il plugin prevede l'invio di contenuti ad un servizio esterno, in particolare i dati relativi ai prodotti acquistati dall'utente come categoria d'appartenenza e prezzo.

= Indirizzo di destinazione =
[https://ws.cartadellacultura.it/WSUtilizzoVoucherCDCWEB/VerificaVoucher](https://ws.cartadellacultura.it/WSUtilizzoVoucherCDCWEB/VerificaVoucher)

= Maggiori informazioni sul servizio Carta della Cultura: =
[https://www.cartadellacultura.it/cartaculturaEsercente/#/login](https://www.cartadellacultura.it/cartaculturaEsercente/#/login)

= Informativa privacy del servizio: =
[https://www.cartadellacultura.it/cartaculturaEsercente/assets/docs/Infoprivacy_CDC_Esercenti.pdf](https://www.cartadellacultura.it/cartaculturaEsercente/assets/docs/Infoprivacy_CDC_Esercenti.pdf)


= Important notes =
This plugin sends data to an external service, like the categories and the prices of the products bought by the user.

= Service endpoint: =
[https://ws.cartadellacultura.it/WSUtilizzoVoucherCDCWEB/VerificaVoucher](https://ws.cartadellacultura.it/WSUtilizzoVoucherCDCWEB/VerificaVoucher)

= Service informations: =
[https://www.cartadellacultura.it/cartaculturaEsercente/#/login](https://www.cartadellacultura.it/cartaculturaEsercente/#/login)

= Service privacy policy: =
[https://www.cartadellacultura.it/cartaculturaEsercente/assets/docs/Infoprivacy_CDC_Esercenti.pdf](https://www.cartadellacultura.it/cartaculturaEsercente/assets/docs/Infoprivacy_CDC_Esercenti.pdf)


= Funzionalità =

* Caricamento certificato (.pem)
* Impostazione categorie prodotti WooCommerce acquistabili
* Generazione richiesta certificato (.der) (Premium)
* Generazione certificato (.pem) (Premium)


== Installation ==

= Dalla Bacheca di Wordpress =

* Vai in  Plugin > Aggiungi nuovo.
* Cerca ilGhera Carta della Cultura for WooCommerce e scaricalo.
* Attiva ilGhera Carta della Cultura for Woocommerce dalla pagina dei Plugin.
* Una volta attivato, vai in <strong>WooCommerce/ Carta della Cultura for WC</strong> e imposta le tue preferenze.

= Da WordPress.org =

* Scarica ilGhera Carta della Cultura for WooCommerce
* Carica la cartella wc-carta-della-cultura su /wp-content/plugins/ utilizzando il tuo metodo preferito (ftp, sftp, scp, ecc...)
* Attiva ilGhera Carta della Cultura for WooCommerce dalla pagina dei Plugin.
* Una volta attivato, vai in <strong>WooCommerce/ Carta della Cultura for WC</strong> e imposta le tue preferenze.


== Changelog ==

= 1.0.13 =
Data di rilascio: 17 Dicembre, 2026

* Compatibilità: WooCommerce 11.3.2

= 1.0.12 =
Data di rilascio: 10 Dicembre, 2026

* Compatibilità: WordPress 7.2

= 1.0.11 =
Data di rilascio: 26 Novembre, 2026

* Compatibilità: WooCommerce 11.3.1

= 1.0.10 =
Data di rilascio: 19 Novembre, 2026

* Correzione bug: barra laterale dedicata alla versione free
* Correzione bug: link al premium nella lingua dell'utente, con tracciamento

= 1.0.9 =
Data di rilascio: 12 Novembre, 2026

* Compatibilità: WooCommerce 11.3.0

= 1.0.8 =
Data di rilascio: 5 Novembre, 2026

* Compatibilità: WooCommerce 11.2.2

= 1.0.7 =
Data di rilascio: 29 Ottobre, 2026

* Correzione bug: rimossa dal free la generazione della richiesta e del certificato (funzionalità premium)
* Correzione bug: il file .der scaricato si chiama come il codice fiscale dell'esercente

= 1.0.6 =
Data di rilascio: 15 Ottobre, 2026

* Compatibilità: WooCommerce 11.2.1
* Correzione bug: niente fatal se manca l'estensione PHP SOAP

= 1.0.5 =
Data di rilascio: 8 Ottobre, 2026

* Compatibilità: WooCommerce 11.2.0

= 1.0.4 =
Data di rilascio: 24 Settembre, 2026

* Compatibilità: WooCommerce 11.1.2

= 1.0.3 =
Data di rilascio: 10 Settembre, 2026

* Compatibilità: WooCommerce 11.1.0

= 1.0.2 =
Data di rilascio: 20 Agosto, 2026

* Compatibilità: WordPress 7.1

= 1.0.1 =
Data di rilascio: 14 Agosto, 2026

* Correzione bug: correggi format publiccode.yml (CdC) per validazione standard
* Correzione bug: aggiungi organisation field al publiccode.yml (CdC)

= 1.0.0 =
Data di rilascio: 28 Gennaio, 2026

* Corretto: Allineamento recupero ISBN tra validazione carrello e elaborazione ordine
* Corretto: Controllo ISBN ora sempre attivo per conformità CdC
* Corretto: Email area test aggiornata (cartadellacultura@sogei.it)
* Migliorato: Anteprima controlli ISBN personalizzati per mostrare funzionalità premium
* Rimosso: Log di debug non necessari

= 0.9.1 =
Data di rilascio: 22 Gennaio, 2026

* Corretto: Errori rilevati da wp.org plugin check
* Corretto: Gestione esclusione categorie duplicate
* Migliorato: Testi e traduzioni per coerenza con il servizio Carta della Cultura
* Aggiornato: Certificato demo

= 0.9.0 =
Data di rilascio: 14 Ottobre, 2025

* Prima release.
