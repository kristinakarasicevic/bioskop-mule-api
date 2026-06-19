# Bioskop REST API (MuleSoft / Mule 4)

REST API za domen bioskopa, implementiran u **MuleSoft Anypoint Studio 7.x (Mule 4)** sa **SQL Server** bazom `bioskop`.

## Tehnologije

- MuleSoft Anypoint Studio 7.x (Mule 4), APIkit + RAML
- SQL Server Express
- JDBC drajver: `mssql-jdbc 12.6.1.jre11`

## Resursi

**Glavni** (pun CRUD + napredne funkcije):

- **Film** — filtriranje po headeru `aktivan`, obrada duplikata (409), upis u JSON fajl, upsert sa auto `updatedAt`, DELETE sa zaštitom stranih ključeva
- **Projekcija** — POST (status `new`, upis u ERP fajlove), PUT (status `updated`), GET/DELETE sa 404 obradom

**Sekundarni** (osnovni CRUD): Sala, Žanr, Reditelj

## Napredne funkcionalnosti (Projekcija)

- Svaka projekcija → **internalERP** XML fajl (originalna cena)
- Velike projekcije (`status = "new"` i `cena > 500`) → **chineseERP** JSON fajl i baza, sa cenom × 2
