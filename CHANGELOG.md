# Changelog

Tutte le modifiche rilevanti a questo modulo sono documentate in questo file.

Il formato è basato su [Keep a Changelog](https://keepachangelog.com/it/1.1.0/)
e questo progetto aderisce al [Semantic Versioning](https://semver.org/lang/it/).

## [2.5.0] - 2026-12-23

### Added
- Supporto **Mage-OS Blog** (`mage-os/module-blog`) per hreflang e cambio lingua: home del blog, post e categorie (`blog_index_index`, `blog_post_view`, `blog_category_view`), con le stesse regole di Mageplaza (chiave hreflang, altrimenti url_key). URL dal Permalink del modulo, path riconosciuti da `url_rewrite`.
- `seo:hreflang:link` accetta `mageos_post` e `mageos_category`.

### Changed
- Il blog si legge tramite `Model\Blog\ActiveBlog`: il primo installato tra Mage-OS Blog e Mageplaza Blog. Mageplaza resta supportato.

## [2.4.2] - 2026-12-14

### Fixed
- Sitemap XML: l'apostrofo negli URL di prodotti, categorie e pagine CMS viene scritto come `%27`. Prima il doppio escape del core (`escapeUrl`) produceva `&amp;apos;` e Google scansionava URL con `&apos;` nel percorso, che rispondono 404.

## [2.4.1] - 2026-12-04

### Security
- Canonical delle pagine elenco del blog: i segmenti del percorso richiesto vengono ricodificati (`rawurlencode`), così caratteri come `"` e `<` digitati nell'URL non finiscono nel tag `<link rel="canonical">`.
- Caricamento immagine Open Graph (admin): la risposta JSON non contiene più l'ID di sessione admin (chiave `cookie`, non usata dal caricatore).

## [2.4.0] - 2026-12-03

### Added
- Dati strutturati prodotto (JSON-LD), per le *schede commercianti* di Google (Search Console):
  - **Codice attributo marca** (es. `manufacturer`): `brand` del prodotto con l'etichetta dell'opzione; senza valore resta il nome organizzazione.
  - **Codice attributo GTIN/EAN**: `gtin` se il valore ha 8, 12, 13 o 14 cifre.
  - `offers.shippingDetails` (OfferShippingDetails) con **Costo di spedizione** (valuta base, convertito nella valuta corrente), **Spedizione gratuita da** (prezzo prodotto), **Giorni di preparazione** e **Giorni di trasporto** (`deliveryTime`, se entrambi indicati) e **Paese di spedizione e reso** (vuoto: paese di default dello store). Senza costo non viene generato.
  - `offers.hasMerchantReturnPolicy` (MerchantReturnPolicy) con **Giorni per il reso** (0 = resi non accettati) e **Costi del reso** (a carico del cliente / gratuito), reso per posta. Senza giorni non viene generato.
  - `offers.itemCondition` = NewCondition.

### Changed
- `name` troncato a 150 caratteri (oltre Google segnala *Lunghezza stringa non valida nel campo "name"*).
- `description`: se il prodotto non ha meta description, descrizione breve né descrizione, il nome del prodotto.
- Con i dati strutturati attivi il `<body>` della pagina prodotto non ha più `itemscope itemtype="schema.org/Product"` (messo da Luma/Hyvä): Google vedeva un secondo Product microdata incompleto (senza name, description, brand, spedizione, reso) e lo segnalava in Search Console.

## [2.3.2] - 2026-11-17

### Fixed
- Prodotto: gli attributi SEO **Meta Robots**, **Canonical URL**, **Hreflang URL** e **Is in Sitemap** erano creati con *Visibile nelle pagine del catalogo* = Sì e comparivano nella scheda *Maggiori informazioni* (More Information) e nel confronto prodotti. La data patch `HideProductSeoAttributesOnFront` li nasconde dal frontend (`is_visible_on_front` e `is_comparable` = 0) sulle installazioni esistenti; le nuove installazioni li creano già nascosti. Nessun effetto su meta robots, canonical, hreflang e sitemap.

## [2.3.1] - 2026-11-16

### Changed
- Configurazione (*Seo Config*): etichette e commenti in inglese nel codice e traduzione italiana in `i18n/it_IT.csv`. Con l'admin in inglese le voci (prima scritte in italiano) sono in inglese; con l'admin in italiano restano in italiano.

## [2.3.0] - 2026-11-16

### Added
- Pagine CMS: campo **Hreflang Key** (colonna `cms_page.hreflang_key`) nella sezione SEO. Le pagine di store view diverse con la stessa chiave sono alternative hreflang l'una dell'altra anche con identifier diversi (es. `chi-siamo` ↔ `about-us`); vuoto = identifier della pagina. Per ogni store vince la pagina assegnata allo store rispetto a quella su *All Store Views*; rispettato *Enable Hreflang* di ogni pagina. Home page invariata.
- Blog Mageplaza (solo se `Mageplaza_Blog` è attivo): `<link rel="alternate" hreflang>` su home del blog, post e categorie. Home: la home del blog di ogni store con il blog attivo; post/categorie: quelli abilitati, pubblicati e visibili nello store con la stessa chiave hreflang. URL costruiti come Mageplaza (URL base dello store + prefisso + url_key + suffisso dello store). Configurazione *Seo Config › Blog Mageplaza › Mostra Hreflang*.
- Tabella `threecommerce_seo_hreflang` (entity_type, entity_id, hreflang_key) per le chiavi di post (`mageplaza_post`) e categorie (`mageplaza_category`); senza riga la chiave è l'`url_key`. Nessuna dipendenza dalle tabelle Mageplaza.
- Comando `bin/magento seo:hreflang:link <entity_type> <entity_id> <key>` (e `--unset`) per collegare post/categorie tradotti; invalida la full page cache delle pagine coinvolte.
- `etc/db_schema_whitelist.json`.
- Cambio lingua sulla pagina tradotta: store switcher `Model/StoreSwitcher/HreflangAlternate` (prima di `rewriteUrl` del core) che, cambiando store view dal selettore lingua o dal redirect geoip, porta sulla versione tradotta di pagina CMS, post, categoria o home del blog Mageplaza invece che sulla home o su un 404. Stesse regole dell'hreflang; query string mantenuta (tranne `___store`/`___from_store`); post/categoria del blog senza traduzione → home del blog dello store di destinazione (niente 404); altre pagine senza traduzione: l'URL resta quello del core. Configurazione *Seo Config › Cms Page › Cambio lingua sulla pagina tradotta* (default Sì, indipendente da *Mostra Hreflang*).

### Changed
- Regole di corrispondenza delle alternative (pagine CMS e blog Mageplaza) spostate in `Model/Alternates`, usato sia dai blocchi hreflang sia dal cambio lingua.

### Note
- Sitemap del blog Mageplaza verificata con una store view su `/en/`: URL per store (`/en/blog/post/...`) e solo i post/categorie visibili nello store; nessuna modifica necessaria.

## [2.2.0] - 2026-11-10

### Added
- Blog Mageplaza: canonical sulle pagine elenco (indice, categoria, tag, argomento, mese, autore), che prima non lo avevano (Mageplaza lo stampa solo sugli articoli). Punta all'URL richiesto senza query string; la paginazione `?p=N` (N > 1) resta canonical di se stessa.

## [2.1.1] - 2026-10-27

### Fixed
- Sitemap: la home (URL dello store) e la home del blog uscivano senza `<lastmod>`. La home usa la data di aggiornamento della pagina CMS impostata come home (`web/default/cms_home_page`); la home del blog usa la data dell'ultimo post pubblicato.

## [2.1.0] - 2026-10-14

### Fixed
- Pagine CMS: hreflang e canonical non venivano mai stampati. I tre blocchi in `head.additional` avevano lo stesso `name="hreflang"` (restava solo l'og:image) e il layout non era valido (`referenceContainer` fuori da `<body>`); i blocchi chiamavano metodi inesistenti dell'helper (`getCmsPageEnableHreflang`, `getLocaleByStoreId`) e flag CMS inesistenti.
- Hreflang di prodotto e categoria mai attivi: leggevano l'attributo inesistente `enable_hreflang_url` invece di `enable_hreflang`, e `getLocaleByStoreId()` non esisteva.
- Hreflang: URL costruiti come `URL store corrente + codice store + url_key.html` (sbagliati con store su domini diversi, codice store nell'URL o suffisso diverso). Ora URL base di ogni store + URL rewrite di quello store; lingua da `general/locale/code`; niente duplicati per la stessa lingua; `x-default` sullo store di default; nessun tag se c'è una sola lingua.
- Meta robots: se il campo era vuoto veniva forzato `INDEX,FOLLOW` su tutti i prodotti, categorie e pagine CMS, ignorando *Design › Search Engine Robots* (es. NOINDEX su staging). Ora si applica solo il valore impostato sull'entità, non tradotto (prima veniva passata l'etichetta tradotta).
- Categoria: errore fatale se `current_category` mancava (controllo dopo l'uso); H1 stampato senza escape.
- Pagina CMS: og:image e tag in `<head>` senza escape; i blocchi ricaricavano la pagina CMS condivisa cambiandone lo store.
- Form pagina CMS: campo `meta_robots` duplicato e XSD errato.
- Configurazione: gruppo Category etichettato "Cms Page"; mancava `acl.xml` per `Threecommerce_Seo::seo_config` (sezione non assegnabile ai ruoli admin limitati).
- `module.xml` non valido (attributo `active`); namespace `ThreeCommerce` nelle classi Setup.
- Upload og:image: usato solo il nome file del POST.
- og:image: il valore `0` salvato dalle versioni precedenti del form era trattato come un file (`/media/0`).

### Changed
- Meta robots, canonical e H1 categoria spostati in un observer (`layout_render_before_*`): rimosse le preference su `Magento\Catalog\Block\Product\View`, `Magento\Catalog\Block\Category\View` e `Magento\Cms\Block\Page` (conflitti con altri moduli/temi).
- Canonical pagine CMS aggiunto come asset della pagina (`addRemotePageAsset`) invece che da template.
- Template `category/title.phtml`: usa il template titolo del tema attivo (Luma/Breeze/Hyvä); resta come punto di override per i temi.
- Nomi blocchi univoci (`threecommerce.seo.*`); unico template `hreflang.phtml`.
- Rimosso il campo `version` da `composer.json`.

### Added
- Flag **Is In Sitemap** funzionante su prodotti, categorie e pagine CMS: con No l'entità è esclusa dalla sitemap XML (prima i filtri erano in `_getSelect()`, mai chiamato dal core).
- Flag **Enable Canonical** di prodotto e categoria funzionante: con No il canonical del core viene rimosso.
- Canonical delle pagine CMS attivo di default (*Mostra Canonical* = Sì).
- og:image di default per le pagine CMS senza immagine: argomento di layout `default_image` sul blocco `threecommerce.seo.cms.og_image` (URL assoluto o file statico del tema).

### Removed
- Codice morto: `Block/{CategoryHreflang,CmsCanonical,CmsHreflang,ProductHreflang,Seo}.php`, `Block/Category/Robots.php`, `Block/{Category,Product}/View.php`, `Block/Cms/{Page,Canonical}.php`, `Ui/DataProvider/Cms/Modifier/OgImage.php` (non registrato), template `*/robots.phtml` e `*/hreflang.phtml`, metodi helper `getBaseUrl()` e `convertIdentifierToUrl()`.

## [2.0.8] - 2026-10-08

### Added
- Sitemap: home del blog, post pubblicati e categorie di **Mageplaza Blog** (la versione gratuita non ha integrazione sitemap). Item provider `Model/Sitemap/ItemProvider/MageplazaBlog.php` registrato nel `Composite` della sitemap del core; stessi filtri del frontend Mageplaza (enabled, store, publish_date passata), esclusi i NOINDEX; URL con prefisso/suffisso configurati in Mageplaza; priorità e frequenza come le pagine CMS. Legge le tabelle direttamente (nessuna dipendenza dalle classi Mageplaza) ed è attivo solo se `Mageplaza_Blog` è abilitato.
- Configurazione Threecommerce Plugins › Seo Config › Sitemap › Includi il blog Mageplaza (default **sì**).

## [2.0.7] - 2026-10-08

### Fixed
- Sitemap: niente più URL interni `catalog/category/view/id/N` / `catalog/product/view/id/N`. Il core cerca solo i rewrite con `is_autogenerated = 1`; se l'URL è stato creato o modificato da Marketing › URL Rewrites ripiegava sull'URL interno (bloccato da robots.txt). Ora `getCollection()` di Category e Product usa il rewrite personalizzato senza redirect della stessa entità e, se manca, esclude la voce (`Model/Sitemap/InternalUrlGuard.php`).

### Note
- I filtri `is_in_sitemap` in `_getSelect()` di `Model/Sitemap/{Category,Product,Page}.php` non sono attivi: il core della sitemap non chiama `_getSelect()`. Lasciati invariati.

## [2.0.6] - 2026-10-08

### Added
- Dati strutturati JSON-LD nella pagina prodotto (`Block/Product/StructuredData.php`):
  - `SoftwareApplication` (softwareVersion, applicationCategory, operatingSystem, publisher) se il prodotto ha un valore nell'attributo versione configurato, altrimenti `Product` (sku, brand);
  - `offers` (prezzo finale, valuta, disponibilità) e `aggregateRating` se ci sono recensioni approvate;
  - `FAQPage` ricavato dall'attributo FAQ configurato (HTML `<dl><dt><dd>` o `<details><summary>`, `Model/FaqParser.php`).
- Configurazione in Threecommerce Plugins › Seo Config › Dati strutturati prodotto (JSON-LD): abilitazione (default **disattivato**), codici attributo versione/FAQ, applicationCategory (default `DeveloperApplication`), operatingSystem, nome organizzazione.

## [2.0.5] - 2026-07-08

### Fixed
- Compatibilità PHP 8.4: parametro `$catalogData` del costruttore di `Block/Category/View.php` reso nullable esplicito (`?Data`). Assorbe la patch composer PHP 8.4 che il progetto store applicava su questo modulo.

## [2.0.4]

## [2.0.3]

## [2.0.2]

## [2.0.1]

## [2.0.0]

## [1.0.0]
