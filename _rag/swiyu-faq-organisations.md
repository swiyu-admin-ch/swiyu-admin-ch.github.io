# swiyu FAQ for Organisations (swiyu.admin.ch – Help for organisations)

Last updated: 2026-12-01

This file contains the official FAQ for organisations from the swiyu website
(https://swiyu.admin.ch/en/help-organisations). The answers are reproduced verbatim from
the English version of the website. Each FAQ has a source link that points directly to
the question on the website. Keywords (EN, DE, FR) are added for retrieval and are not
part of the original text.

For further questions not answered here, the FAQ refers to the contact form:
[forms.eid.admin.ch](https://forms.eid.admin.ch/). For technical help channels (GitHub
Discussions, Issues, System Status, support form), see the swiyu support guide. For the
FAQ for individuals (swiyu Wallet, e-ID, other digital credentials, loss, theft and
fraud), see the swiyu FAQ for individuals.

---

# Choosing your path

- Source: [Choosing your path](https://swiyu.admin.ch/en/help-your-path)
- Other languages: [DE](https://swiyu.admin.ch/de/hilfe-passende-option),
  [FR](https://swiyu.admin.ch/fr/aide-bonne-option),
  [IT](https://swiyu.admin.ch/it/aiuto-opzione-adatta),
  [RM](https://swiyu.admin.ch/rm/agid-opziun-adattada)
- Source last modified: 2026-11-10

Note: The e-ID, swiyu Check and the productive environment of the swiyu trust
infrastructure are not yet available. The answers below describe how they will work once
introduced. You can already test your use cases in swiyu Sandbox.

## What is the difference between an issuer and a verifier? Can an organisation be both?

Keywords (EN): issuer, verifier, issuing organisation, verifying organisation, difference,
role, both issuer and verifier, issue credentials, verify credentials, revoke.
Keywords (DE): ausstellende Organisation, prüfende Organisation, Aussteller, Prüfer,
Unterschied, Rolle, beides gleichzeitig, Nachweise ausstellen, Nachweise prüfen, widerrufen.
Keywords (FR): émetteur, vérificateur, organisation émettrice, organisation vérificatrice,
différence, rôle, les deux à la fois, émettre des attestations, vérifier, révoquer.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-your-path#faq-1509-doc-1jqqrv3ja0)

### Issuer

An issuer creates and issues digital credentials. In doing so, it confirms certain
information, such as an identity, an authorisation or a status.

Examples of issuers:

- an authority issuing a digital permit or identity document
- a university issuing a digital proof of enrolment
- a company issuing its staff with a digital access authorisation

Tasks of an issuer:

- issuing digital credentials
- being responsible for the accuracy of the information
- revoking credentials when necessary

### Verifier

A verifier reads digital credentials that an issuer has issued and that users present. It
verifies whether a digital credential is genuine and valid.

Examples of verifiers:

- an employer verifying a training certificate or proof of identity
- an authority verifying a proof of authorisation
- a company verifying credentials for access or when a contract is concluded

Tasks of a verifier:

- verifying authenticity and validity
- processing the verified data in line with the law and storing it if necessary

Tip: If you only want to verify e-IDs, you can use swiyu Check.
[Learn more about swiyu Check](https://swiyu.admin.ch/en/help-swiyu-check)

### Can an organisation be both an issuer and a verifier?

Yes. An organisation can both issue and verify credentials. This makes sense, for example,
if it wants to issue its own credentials and also verify others.

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

## How can an e-ID be verified?

Keywords (EN): verify e-ID, check e-ID, online verification, browser, website, on-site
verification, in person, swiyu Check, verifier app, smartphone, own solution.
Keywords (DE): e-ID prüfen, e-ID verifizieren, online prüfen, im Browser, Website, vor Ort
prüfen, swiyu Check, Prüf-App, Smartphone, eigene Lösung.
Keywords (FR): vérifier l'e-ID, contrôler l'e-ID, vérification en ligne, navigateur, site
web, vérification sur place, swiyu Check, application de vérification, smartphone, propre
solution.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-your-path#faq-1515-doc-1jqqrv1sl0)

An e-ID can be verified in two ways:

### Online in a browser

The verifier integrates the verification into its website. To do so, it needs its own
solution.
[Learn more about developing your own solution](https://swiyu-admin-ch.github.io/cookbooks/onboarding-generic-verifier/)

### On site with swiyu Check

The swiyu Check app lets you verify the e-ID on site, from smartphone to smartphone. The
Confederation provides the app free of charge. Third parties may also offer other
verification apps.

To find out which option suits your organisation, see 'Which option suits my
organisation: using swiyu Check or developing its own solution to issue and verify
credentials?'.

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

## Which option suits my organisation: using swiyu Check or implementing its own solution to issue and verify credentials?

Keywords (EN): which option, swiyu Check vs own solution, decision, implementation effort,
online verification, verify diploma, issue credentials, store verified data, auditable,
business application, base registry, trust registry, vendor, cost, investment.
Keywords (DE): welche Option, swiyu Check oder eigene Lösung, Entscheidung,
Umsetzungsaufwand, online prüfen, Diplom prüfen, Nachweise ausstellen, Daten aufbewahren,
auditierbar, Fachapplikation, Base Registry, Trust Registry, Anbieter, Kosten, Investition.
Keywords (FR): quelle option, swiyu Check ou propre solution, choix, effort de mise en
œuvre, vérification en ligne, vérifier un diplôme, émettre des attestations, conserver les
données, auditable, application métier, registre de base, registre de confiance,
fournisseur, coûts, investissement.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-your-path#faq-1520-doc-1jqoaaah20)

There are two options: swiyu Check, with no implementation effort, or a solution of your
own that is connected to your systems. Which one suits your organisation depends on what
it wants to do with credentials.

**Using swiyu Check** is enough for verifying e-IDs on site. The app is free and ready to
use straight away. It stores no personal data, and the result is not connected to your
systems.

**Implementing your own solution** is needed to:

- verify e-IDs online, for example on your website
- verify other credentials, such as a diploma
- issue your own verifiable credentials
- keep the verified data, for example for auditable checks that your business
  applications must record

An entry in the swiyu registries is also required. To access swiyu Wallet and the e-ID, an
entry in both the swiyu Base Registry and the swiyu Trust Registry is needed.

Whether you develop the solution yourself or obtain it from a provider, for example the
supplier of your business application, both require an investment of your own time and
resources.

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

## Can my organisation obtain an e-ID as a legal entity?

Keywords (EN): legal entity, company, organisation, e-ID for organisation, e-ID for
company, natural person, identity document, residence permit.
Keywords (DE): juristische Person, Firma, Unternehmen, Organisation, e-ID für
Organisation, e-ID für Firma, natürliche Person, Ausweis, Ausländerausweis.
Keywords (FR): personne morale, entreprise, organisation, e-ID pour une organisation,
e-ID pour une entreprise, personne physique, pièce d'identité, titre de séjour.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-your-path#faq-1525-doc-1jqoab4c50)

No. The e-ID is a proof of identity for natural persons only. To order one, a person needs
a valid Swiss identity document or a residence permit.

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

---

# Verifying e-IDs on site with swiyu Check

- Source: [Verifying e-IDs on site with swiyu Check](https://swiyu.admin.ch/en/help-swiyu-check)
- Other languages: [DE](https://swiyu.admin.ch/de/hilfe-swiyu-check),
  [FR](https://swiyu.admin.ch/fr/aide-swiyu-check),
  [IT](https://swiyu.admin.ch/it/aiuto-swiyu-check),
  [RM](https://swiyu.admin.ch/rm/agid-swiyu-check)
- Source last modified: 2026-11-10

swiyu Check is not yet available. It will be available to download at a later date.

## General information

### What is swiyu Check app and what are its benefits?

Keywords (EN): swiyu Check, what is swiyu Check, verifier app, verification app, benefits,
advantages, free, no data stored, accessibility, Swiss Confederation, release date.
Keywords (DE): swiyu Check, was ist swiyu Check, Prüf-App, Vorteile, kostenlos, keine
Datenspeicherung, barrierefrei, Bund, Veröffentlichung.
Keywords (FR): swiyu Check, qu'est-ce que swiyu Check, application de vérification,
avantages, gratuit, aucune donnée enregistrée, accessibilité, Confédération, date de
sortie.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-swiyu-check#faq-672-doc-1jqqrv3ja0)

swiyu Check is an app for smartphones. You can use it to verify whether an e-ID is valid
and, if needed, the person's age or other personal data. swiyu Check is developed and
operated by the Swiss Confederation.

The benefits:

- You don't need your own solution to verify an e-ID.
- swiyu Check does not store any data.
- The app is free.
- The app is designed so that people with disabilities can also use it.

swiyu Check is not yet available. It is not yet known when the app will be released. It
will then be available in the App Store and on Google Play.

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

### Who can use swiyu Check?

Keywords (EN): who can use swiyu Check, users, anyone, smartphone, free of charge, cost.
Keywords (DE): wer kann swiyu Check nutzen, Nutzende, alle, Smartphone, kostenlos, Kosten.
Keywords (FR): qui peut utiliser swiyu Check, utilisateurs, tout le monde, smartphone,
gratuit, coût.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-swiyu-check#faq-682-doc-1jqoaaah20)

Anyone with a smartphone can use swiyu Check. It is free of charge.

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

### In which languages is swiyu Check available?

Keywords (EN): languages, language support, German, French, Italian, Romansh, English.
Keywords (DE): Sprachen, Sprachunterstützung, Deutsch, Französisch, Italienisch,
Rätoromanisch, Englisch.
Keywords (FR): langues, allemand, français, italien, romanche, anglais.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-swiyu-check#faq-677-doc-1jqoab4c50)

swiyu Check is available in German, French, Italian, Romansh and English.

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

### Where can swiyu Check be downloaded?

Keywords (EN): download, install, App Store, Google Play, availability, release date, when
available.
Keywords (DE): herunterladen, installieren, App Store, Google Play, Verfügbarkeit,
Veröffentlichung, wann verfügbar.
Keywords (FR): télécharger, installer, App Store, Google Play, disponibilité, date de
sortie, quand disponible.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-swiyu-check#faq-697-doc-1jqoabrhl0)

swiyu Check is not yet available. It is not yet known when the app will be released. Once
released, it will be available free of charge from the App Store and the Google Play
Store.

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

### On which devices does swiyu Check work?

Keywords (EN): devices, smartphone, tablet, Apple, iPhone, iPad, Android, iOS 17, Android
10, supported operating systems, compatibility.
Keywords (DE): Geräte, Smartphone, Tablet, Apple, iPhone, iPad, Android, iOS 17, Android
10, unterstützte Betriebssysteme, Kompatibilität.
Keywords (FR): appareils, smartphone, tablette, Apple, iPhone, iPad, Android, iOS 17,
Android 10, systèmes d'exploitation pris en charge, compatibilité.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-swiyu-check#faq-702-doc-1k5kaotc60)

swiyu Check works on all common Apple and Android smartphones and tablets.

Supported operating systems:

- **Apple devices:** iOS version 17 or later
- **Android devices:** Android version 10 or later

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

### Are there technical requirements for using swiyu Check?

Keywords (EN): technical requirements, prerequisites, Bluetooth, internet connection,
camera access, camera permission, QR code, iOS 17, Android 10.
Keywords (DE): technische Voraussetzungen, Bluetooth, Internetverbindung, Kamerazugriff,
Kameraberechtigung, QR-Code, iOS 17, Android 10.
Keywords (FR): exigences techniques, prérequis, Bluetooth, connexion internet, accès à la
caméra, autorisation caméra, code QR, iOS 17, Android 10.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-swiyu-check#faq-707-doc-1k5kapbvg0)

To use swiyu Check, you must have Bluetooth enabled and an active internet connection.

To verify an e-ID via QR code, you must allow the app to access your smartphone's or
tablet's camera.

Supported operating systems:

- **Apple devices:** iOS version 17 or higher
- **Android devices:** Android version 10 or higher

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

## Verifying an e-ID

### How can I check whether an e-ID is valid using swiyu Check?

Keywords (EN): check e-ID validity, verify e-ID, how to verify, QR code, scan QR code,
swiyu Wallet, consent, approve, data request, two options, smartphone to smartphone.
Keywords (DE): e-ID Gültigkeit prüfen, e-ID verifizieren, wie prüfen, QR-Code, QR-Code
scannen, swiyu Wallet, Zustimmung, freigeben, Datenanfrage, zwei Möglichkeiten.
Keywords (FR): vérifier la validité de l'e-ID, vérifier l'e-ID, comment vérifier, code
QR, scanner le code QR, swiyu Wallet, consentement, approuver, demande de données, deux
options.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-swiyu-check#faq-712-doc-1jqobi25j0)

The swiyu Check app gives you two ways to verify an e-ID.

**1. The person scans your QR code**

You generate a QR code with swiyu Check and show it to the person whose e-ID you want to
verify. The person scans the QR code with swiyu Wallet and sees which e-ID data you are
requesting. The data is only sent to you if the person approves. swiyu Check then shows
you whether the e-ID is valid.

**2. You scan the person's QR code**

The person generates a QR code in swiyu Wallet on the home screen and shows it to you. You
scan it with swiyu Check. This establishes a connection between the two smartphones. The
person then sees in swiyu Wallet which e-ID data you are requesting. The data is only sent
to you if the person approves. swiyu Check then shows you whether the e-ID is valid.

The same data is exchanged in both cases. You choose the option together with the person.

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

### Which data can I verify with swiyu Check?

Keywords (EN): which data, verifiable attributes, age verification, age check, 16+, 18+,
65+, over 18, facial image, photo, name, date of birth, e-ID number, validity status, AHV
number, social security number, selective disclosure.
Keywords (DE): welche Daten, Altersprüfung, Alterskontrolle, ab 16, ab 18, ab 65,
Gesichtsbild, Foto, Name, Geburtsdatum, e-ID-Nummer, Gültigkeitsstatus, AHV-Nummer.
Keywords (FR): quelles données, vérification de l'âge, contrôle de l'âge, 16 ans, 18 ans,
65 ans, image faciale, photo, nom, date de naissance, numéro e-ID, statut de validité,
numéro AVS.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-swiyu-check#faq-722-doc-1k5ke3e9u0)

With swiyu Check, you can either carry out an age verification only or verify certain
other personal data. However, you cannot verify all the data contained in the e-ID. In
particular, swiyu Check does not give you access to the AHV number.

**Age verification**

swiyu Check offers the following age verifications:

- Is the person 16 or older?
- Is the person 18 or older?
- Is the person 65 or older?

In all cases, you see the facial image and the validity status of the e-ID. No other
personal data is verified.

**Verification of personal data**

With swiyu Check, you can also verify the following personal data:

- facial image
- first name and surname
- date of birth
- e-ID number
- validity status of the e-ID

This data is always verified together. It is not possible to select only some of it.

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

### Can I verify credentials other than the e-ID with swiyu Check?

Keywords (EN): other credentials, other documents, diploma, driving licence, learner
driver permit, Licence Check, only e-ID.
Keywords (DE): andere Nachweise, andere Ausweise, Diplom, Führerausweis, Lernfahrausweis,
Licence Check, nur e-ID.
Keywords (FR): autres attestations, autres documents, diplôme, permis de conduire, permis
d'élève conducteur, Licence Check, uniquement e-ID.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-swiyu-check#faq-717-doc-1k5ke3dce0)

No. With swiyu Check, you can only verify e-IDs. Verifying other credentials is not
possible.

Electronic learner driver permits are verified with the
[Licence Check](https://lc.astra.admin.ch/) web application.

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

### Can foreign e-IDs be checked with swiyu Check?

Keywords (EN): foreign e-ID, international, EU digital identity wallet, EUDI, other
countries, only Swiss e-ID.
Keywords (DE): ausländische e-ID, international, EU-Wallet, EUDI, andere Länder, nur
Schweizer e-ID.
Keywords (FR): e-ID étrangère, international, portefeuille européen, EUDI, autres pays,
uniquement e-ID suisse.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-swiyu-check#faq-728-doc-1jqobi17b0)

No, this is currently not possible. With swiyu Check, you can only verify e-IDs issued by
the Swiss Confederation.

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

### Can swiyu Check be used without an Internet connection?

Keywords (EN): offline, without internet, no connection, offline verification, internet
required.
Keywords (DE): offline, ohne Internet, keine Verbindung, Offline-Prüfung, Internet nötig.
Keywords (FR): hors ligne, sans internet, pas de connexion, vérification hors ligne,
internet requis.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-swiyu-check#faq-738-doc-1jqobhvvg0)

No, swiyu Check only works with a stable Internet connection.

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

### Can the QR code from swiyu Check be printed or put on display, as with some payment apps?

Keywords (EN): print QR code, static QR code, display QR code, reuse QR code, sticker,
one-time QR code, payment app.
Keywords (DE): QR-Code drucken, statischer QR-Code, QR-Code aufstellen, QR-Code
wiederverwenden, Aufkleber, einmaliger QR-Code, Bezahl-App.
Keywords (FR): imprimer le code QR, code QR statique, afficher le code QR, réutiliser le
code QR, autocollant, code QR à usage unique, application de paiement.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-swiyu-check#faq-742-doc-1k5ke4juu0)

No, this is not possible, because the QR code is generated anew for each verification and
is only valid once.

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

## Accessibility and data protection

### What can I do if I experience accessibility or readability issues in the app?

Keywords (EN): accessibility, readability, screen reader, zoom, font size, screen scaling,
landscape mode, mobility impairment, disability.
Keywords (DE): Barrierefreiheit, Lesbarkeit, Screenreader, Zoom, Schriftgrösse,
Bildschirmskalierung, Querformat, Mobilitätseinschränkung, Behinderung.
Keywords (FR): accessibilité, lisibilité, lecteur d'écran, zoom, taille de police, mise à
l'échelle, mode paysage, mobilité réduite, handicap.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-swiyu-check#faq-409-doc-1jpfhiv7v2)

Accessibility is a priority for us, and we aim to implement it from the very beginning. We
strive to make the app as accessible as possible, while recognising that there is always
room for improvement.

To improve readability, make sure that your device's accessibility features—such as the
screen reader—are activated. You can also adjust the screen scaling or zoom settings in
your smartphone's settings. There is also a landscape mode designed specifically for users
with mobility impairments to make interacting with the app easier in a more comfortable
orientation.

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

### Are data from verified e-IDs stored in swiyu Check?

Keywords (EN): data storage, stored data, personal data, metadata, privacy, data
protection, no data stored.
Keywords (DE): Datenspeicherung, gespeicherte Daten, Personendaten, Metadaten,
Datenschutz, keine Daten gespeichert.
Keywords (FR): stockage des données, données enregistrées, données personnelles,
métadonnées, protection des données, aucune donnée enregistrée.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-swiyu-check#faq-747-doc-1k5kfj9jn0)

No, swiyu Check does not store any personal data or technical metadata.

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

### What legal conditions apply when using swiyu Check?

Keywords (EN): legal conditions, terms of use, privacy policy, legal documents, terms and
conditions.
Keywords (DE): rechtliche Bedingungen, Nutzungsbedingungen, Datenschutzerklärung,
Rechtsdokumente.
Keywords (FR): conditions juridiques, conditions d'utilisation, politique de
confidentialité, documents juridiques.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-swiyu-check#faq-753-doc-1jqojheua0)

By using swiyu Check, you agree to the terms of use and the privacy policy. You can view
these legal documents at any time on the
[swiyu website](https://swiyu.admin.ch/en/legal-documents).

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

---

# Developing your own solution

- Source: [Developing your own solution](https://swiyu.admin.ch/en/help-your-own-solution)
- Other languages: [DE](https://swiyu.admin.ch/de/hilfe-eigene-loesung),
  [FR](https://swiyu.admin.ch/fr/aide-votre-propre-solution),
  [IT](https://swiyu.admin.ch/it/aiuto-soluzione-propria),
  [RM](https://swiyu.admin.ch/rm/agid-atgna-soluziun)
- Source last modified: 2026-11-10

Note: The e-ID, swiyu Check and the productive environment of the swiyu trust
infrastructure are not yet available. The answers below describe how they will work once
introduced. You can already test your use cases in swiyu Sandbox.

## Getting started

### swiyu Check does not meet my needs. Can I build my own verification app?

Keywords (EN): own verification app, custom verifier app, build verifier, open source,
swiyu Check source code, fork, GitHub, swiyu Check not sufficient.
Keywords (DE): eigene Prüf-App, eigene App bauen, Verifier entwickeln, Open Source,
Quellcode swiyu Check, GitHub, swiyu Check reicht nicht.
Keywords (FR): propre application de vérification, développer un vérificateur, open
source, code source swiyu Check, GitHub, swiyu Check ne suffit pas.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-your-own-solution#faq-1490-doc-1jqqrv1sl0)

Yes. Since swiyu Check is open source, you can develop your own verification app based on
it. You can find more information on [swiyu GitHub](https://github.com/swiyu-admin-ch).

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

### What should my organisation consider if it wants to issue and verify credentials?

Keywords (EN): issue and verify credentials, getting started, swiyu Sandbox, test
environment, productive environment, go-live, launch date, free of charge, test
credentials, Demo label, swiyu Sandbox Wallet, onboarding process.
Keywords (DE): Nachweise ausstellen und prüfen, erste Schritte, swiyu Sandbox,
Testumgebung, Produktivumgebung, Go-live, Starttermin, kostenlos, Testnachweise,
Demo-Kennzeichnung, swiyu Sandbox Wallet, Onboarding-Prozess.
Keywords (FR): émettre et vérifier des attestations, premiers pas, swiyu Sandbox,
environnement de test, environnement productif, mise en service, date de lancement,
gratuit, attestations de test, mention Demo, swiyu Sandbox Wallet, processus d'onboarding.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-your-own-solution#faq-1495-doc-1jqoaaah20)

Currently, only the test environment of the swiyu trust infrastructure is available:
swiyu Sandbox.

There, you can issue and verify test credentials. That way, you can create the technical
requirements and prepare your systems before the productive environment goes live.

Using swiyu Sandbox is free of charge. To store test credentials, the Confederation
provides swiyu Sandbox Wallet. In this app, test credentials are labelled 'Demo'.

The launch date of the productive environment is not yet known. swiyu Sandbox remains
available afterwards.

Step-by-step guide and further information:

- [swiyu GitHub](https://github.com/swiyu-admin-ch)
- [Technical documentation](https://swiyu-admin-ch.github.io/)

Overview of the onboarding process for the test environment: shown on the website as an
image without text alternative
([image](https://prod-swiyuadminch-hcms-sdweb.imgix.net/2026/10/22/287256dc-d1d1-4d1a-b0a0-e7fe9fb58ec9.png)).
For a textual description of the onboarding, see the
[Cookbook Onboarding the swiyu Trust Infrastructure](https://swiyu-admin-ch.github.io/cookbooks/onboarding-base-and-trust-registry/).

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

### What is swiyu Sandbox Wallet, and where can I download it?

Keywords (EN): swiyu Sandbox Wallet, test wallet app, download, install, Android, APK,
GitHub releases, iOS, App Store, not on Google Play, not findable in App Store search,
sandbox vs productive, separate environments, transfer credentials.
Keywords (DE): swiyu Sandbox Wallet, Test-Wallet-App, herunterladen, installieren,
Android, APK, GitHub Releases, iOS, App Store, nicht auf Google Play, nicht über Suche
auffindbar, Sandbox vs. Produktiv, getrennte Umgebungen, Nachweise übertragen.
Keywords (FR): swiyu Sandbox Wallet, application wallet de test, télécharger, installer,
Android, APK, GitHub, iOS, App Store, pas sur Google Play, introuvable via la recherche,
sandbox ou productif, environnements séparés, transférer des attestations.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-your-own-solution#faq-1500-doc-1jqoab4c50)

swiyu Sandbox Wallet is the app the Confederation provides for testing in swiyu Sandbox.
You can use it to store test credentials such as the Beta-ID from the Confederation. It
also shows how your credentials will appear in swiyu Wallet. Using it is optional: you
can also test with your own wallet app.

The test environment swiyu Sandbox and the productive environment are separate: swiyu
Sandbox Wallet works only with swiyu Sandbox, and swiyu Wallet only with the productive
environment. Registrations and credentials cannot be transferred from one to the other.

swiyu Sandbox Wallet is available for Android and iOS:

- **Android:** [Download swiyu Sandbox Wallet from GitHub](https://github.com/swiyu-admin-ch/eidch-android-wallet/releases).
  The app is not available on Google Play.
- **iOS:** [Download swiyu Sandbox Wallet from the App Store](https://apps.apple.com/us/app/swiyu-sandbox-wallet/id6771296857).
  The app cannot be found by searching the App Store.

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

## Testing with Beta-ID

### What is a Beta-ID?

Keywords (EN): Beta-ID, Beta ID, test e-ID, test version of the e-ID, legal validity,
feedback, Beta Credential Service.
Keywords (DE): Beta-ID, Test-e-ID, Testversion der e-ID, rechtliche Gültigkeit,
Rückmeldung, Beta Credential Service.
Keywords (FR): Beta-ID, e-ID de test, version de test de l'e-ID, validité juridique,
retour, Beta Credential Service.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-your-own-solution#faq-563-doc-1k5hc57m12)

The Beta ID is a test version of the e-ID. It allows you to test the verification of an
e-ID. The Beta ID has the technical characteristics of the future e-ID but has no legal
validity.

Those who use a Beta ID can provide feedback and help improve the e-ID.

[More information about the Beta ID](https://www.bcs.admin.ch/bcs-web/#/)

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

### How can a Beta-ID be created and added to a wallet?

Keywords (EN): create Beta-ID, request Beta-ID, get Beta-ID, add to wallet, Beta
Credential Service, BCS, QR code, swiyu Sandbox Wallet, own wallet, attributes.
Keywords (DE): Beta-ID erstellen, Beta-ID beantragen, Beta-ID erhalten, zur Wallet
hinzufügen, Beta Credential Service, BCS, QR-Code, swiyu Sandbox Wallet, eigene Wallet,
Attribute.
Keywords (FR): créer une Beta-ID, demander une Beta-ID, obtenir une Beta-ID, ajouter au
wallet, Beta Credential Service, BCS, code QR, swiyu Sandbox Wallet, propre wallet,
attributs.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-your-own-solution#faq-568-doc-1k5hc57m13)

In swiyu Sandbox, you can create a Beta-ID for testing in the Confederation's
[Beta Credential Service](https://www.bcs.admin.ch/bcs-web/). Select 'Request a Beta-ID',
then scan the QR code with a wallet that works with swiyu Sandbox, for example swiyu
Sandbox Wallet or your own wallet app.

The Beta-ID contains the same attributes as the e-ID, but it is not a legally valid proof
of identity.

[What is swiyu Sandbox Wallet, and where can I download it?](https://swiyu.admin.ch/en/help-your-own-solution#faq-1500-doc-1jqoab4c50)

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

### How can a Beta-ID be verified or revoked?

Keywords (EN): verify Beta-ID, check Beta-ID, revoke Beta-ID, revocation, invalidate,
Beta Credential Service, Beta-ID number, detail view, cannot be undone.
Keywords (DE): Beta-ID prüfen, Beta-ID verifizieren, Beta-ID widerrufen, Widerruf,
ungültig machen, Beta Credential Service, Beta-ID-Nummer, Detailansicht, endgültig.
Keywords (FR): vérifier une Beta-ID, révoquer une Beta-ID, révocation, invalider, Beta
Credential Service, numéro de Beta-ID, vue détaillée, irréversible.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-your-own-solution#faq-572-doc-1k5hc57m14)

**Verifying a Beta-ID**

You can verify a Beta-ID in the [Beta Credential Service](https://www.bcs.admin.ch/bcs-web/#/)
or with your own solution.

**Revoking a Beta-ID**

You can revoke a Beta-ID in the Beta Credential Service. Revoking makes it invalid.

Important:

- Revocation is final and cannot be undone.
- To revoke a Beta-ID, you need its Beta-ID number. You can find it in the Beta-ID's
  detail view.

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

---

# Registering in the Trust Infrastructure

- Source: [Registering in the Trust Infrastructure](https://swiyu.admin.ch/en/help-registration-trust-infrastructure)
- Other languages: [DE](https://swiyu.admin.ch/de/hilfe-registrierung-vertrauensinfrastruktur),
  [FR](https://swiyu.admin.ch/fr/aide-enregistrer-infrastructure-confiance),
  [IT](https://swiyu.admin.ch/it/aiuto-registrarsi-infrastruttura-fiducia),
  [RM](https://swiyu.admin.ch/rm/agid-registraziun-infrastructura-confidenza)
- Source last modified: 2026-11-10

Note: The e-ID, swiyu Check and the productive environment of the swiyu trust
infrastructure are not yet available. The answers below describe how they will work once
introduced. You can already test your use cases in swiyu Sandbox.

## Registration

### What are the swiyu Base Registry and the swiyu Trust Registry?

Keywords (EN): Base Registry, Trust Registry, difference, registries, DID, decentralised
identifier, cryptographic keys, identity check, Federal Office of Justice, FOJ, green
tick, verified issuer, verified verifier, trust infrastructure.
Keywords (DE): Basisregister, Vertrauensregister, Base Registry, Trust Registry,
Unterschied, Register, DID, dezentraler Identifikator, kryptografische Schlüssel,
Identitätsprüfung, Bundesamt für Justiz, BJ, grünes Häkchen, Vertrauensinfrastruktur.
Keywords (FR): registre de base, registre de confiance, Base Registry, Trust Registry,
différence, DID, identifiant décentralisé, clés cryptographiques, contrôle d'identité,
Office fédéral de la justice, OFJ, coche verte, infrastructure de confiance.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-registration-trust-infrastructure#faq-1555-doc-1jqqrv3ja0)

The swiyu Base Registry and the swiyu Trust Registry are part of the swiyu trust
infrastructure. This infrastructure provides the technical and organisational basis that
makes digital interactions secure, verifiable and trustworthy.

The swiyu Trust Registry builds on the swiyu Base Registry and adds an official identity
check.

**swiyu Base Registry: stores identifiers and keys**

The swiyu Base Registry is a technical directory within the trust infrastructure. It
stores the decentralised identifiers (DIDs) of issuers and verifiers, together with the
associated cryptographic keys. It provides the technical basis for issuing and verifying
digital credentials securely.

The swiyu Base Registry makes sure that:

- the validity of credentials can be verified
- the authenticity of credentials can be verified
- issuers and verifiers can be identified technically

The swiyu Base Registry does not confirm who is behind an identifier.

**swiyu Trust Registry: links identifiers to real organisations and people**

The swiyu Trust Registry is an official register. It confirms that an identifier belongs
to a real organisation or person, and which tasks they are authorised to carry out, for
example issuing or verifying specific credentials or data. The Federal Office of Justice
checks their identity before making the entry.

Only issuers and verifiers listed in the swiyu Trust Registry can interact with users in
swiyu Wallet. They are all marked with a green tick in swiyu Wallet, so users always know
who they are dealing with.

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

### Which registry does my organisation need, and who can register?

Keywords (EN): which registry, Base Registry only, Trust Registry required, who can
register, requirements, registered office in Switzerland, UID number, private
individuals, qualified electronic signature, QES, swiyu Wallet access, verify e-ID, other
wallet.
Keywords (DE): welches Register, nur Basisregister, Vertrauensregister nötig, wer kann
sich registrieren, Voraussetzungen, Sitz in der Schweiz, UID-Nummer, Privatpersonen,
qualifizierte elektronische Signatur, QES, Zugang swiyu Wallet, e-ID prüfen, andere
Wallet.
Keywords (FR): quel registre, uniquement registre de base, registre de confiance requis,
qui peut s'enregistrer, conditions, siège en Suisse, numéro IDE, particuliers, signature
électronique qualifiée, accès swiyu Wallet, vérifier l'e-ID, autre wallet.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-registration-trust-infrastructure#faq-1560-doc-1jqqrv1sl0)

This depends on how your organisation uses the trust infrastructure.

**swiyu Base Registry only**

This is enough if your organisation issues or verifies credentials without swiyu Wallet,
for example with another wallet. It cannot verify the e-ID this way.

All organisations and private individuals can register.

**swiyu Trust Registry as well**

With this entry, your organisation's identity is officially verified, so users can see
who they are sharing data with. swiyu Wallet requires this entry: only with it can your
organisation interact with users in swiyu Wallet, that is, issue credentials to them and
verify their credentials, including the e-ID.

Requirements:

- Organisations need a registered office in Switzerland and a valid UID number.
- Private individuals need a valid e-ID or a qualified electronic signature.

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

## Costs and payment

### What costs are associated with using the trust infrastructure?

Keywords (EN): costs, fees, price, how much, CHF, Base Registry fee 150 CHF per DID, Trust
Registry fee 350 CHF, change of organisation name, change of UID, one-off fee, ordinance,
sandbox free, productive environment, fee exemption, authorities, public institutions.
Keywords (DE): Kosten, Gebühren, Preis, wie viel kostet, CHF, Basisregister 150 CHF pro
DID, Vertrauensregister 350 CHF, Änderung Organisationsname, Änderung UID, einmalige
Gebühr, Verordnung, Sandbox kostenlos, Produktivumgebung, Gebührenbefreiung, Behörden,
öffentliche Institutionen.
Keywords (FR): coûts, émoluments, frais, prix, combien, CHF, registre de base 150 CHF par
DID, registre de confiance 350 CHF, changement de nom, changement IDE, frais uniques,
ordonnance, sandbox gratuite, environnement productif, exonération, autorités,
institutions publiques.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-registration-trust-infrastructure#faq-1575-doc-1k5kh8gvt0)

**Test environment**

Using swiyu Sandbox and registering in the test registries are free of charge.

**Productive environment**

Using the swiyu trust infrastructure is generally free of charge. The following one-off
fees apply for entries in the swiyu registries:

- entry in the swiyu Base Registry: 150 CHF per identifier (DID)
- entry in the swiyu Trust Registry: 350 CHF
- change of the organisation name or UID in the swiyu Trust Registry: 350 CHF

The fees reflect the current version of the ordinance.

Your organisation covers the costs of developing or procuring, operating and supporting
its own solution.

**Note for governmental organisations and public institutions**

Governmental organisations, in particular authorities and public educational
institutions at federal, cantonal and municipal level, are exempt from all fees. You can
request the exemption using an email form that will be made available at a later date.
The request goes to the Federal Office of Justice, which decides on it.

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

### What fees apply for authorities registering in the swiyu registries?

Keywords (EN): authorities fees, fee exemption, public administration, canton,
municipality, federal, public educational institution, university, school, exemption
request, Federal Office of Justice.
Keywords (DE): Gebühren Behörden, Gebührenbefreiung, öffentliche Verwaltung, Kanton,
Gemeinde, Bund, öffentliche Bildungseinrichtung, Hochschule, Schule, Antrag auf
Befreiung, Bundesamt für Justiz.
Keywords (FR): émoluments autorités, exonération, administration publique, canton,
commune, Confédération, établissement d'enseignement public, haute école, école, demande
d'exonération, Office fédéral de la justice.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-registration-trust-infrastructure#faq-1580-doc-1k5kh8gvt1)

Governmental organisations, in particular authorities and public educational
institutions at federal, cantonal and municipal level, are exempt from all fees. You can
request the exemption using an email form that will be made available at a later date.
The request goes to the Federal Office of Justice, which decides on it.

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).

### Which payment methods are available?

Keywords (EN): payment methods, how to pay, TWINT, Visa, Mastercard, credit card,
invoice, bill, pay by invoice not possible.
Keywords (DE): Zahlungsmittel, Zahlungsarten, wie bezahlen, TWINT, Visa, Mastercard,
Kreditkarte, Rechnung, Zahlung per Rechnung nicht möglich.
Keywords (FR): moyens de paiement, comment payer, TWINT, Visa, Mastercard, carte de
crédit, facture, paiement sur facture impossible.

Source: [FAQ on swiyu.admin.ch](https://swiyu.admin.ch/en/help-registration-trust-infrastructure#faq-1585-doc-1k5kh8gvt2)

The following payment methods are available:

- TWINT
- Visa / Mastercard

Payment by invoice is not possible.

Do you have any further questions about this? [Submit your question](https://forms.eid.admin.ch/).
