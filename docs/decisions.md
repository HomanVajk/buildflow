# Döntési napló

## ADR-001: Hitelesítés

**Döntés:** Laravel Sanctum, cookie-alapú SPA-hitelesítés.

**Indoklás:** A frontend és az API egy domainről fut, a session cookie
HttpOnly, ezért az XSS nem tudja ellopni. CSRF-védelem beépítve.

**Következmény:** Fejlesztés közben a frontend és az API azonos
top-level domainen fusson (pl. localhost).

## ADR-002: Szerepkörök

**Döntés:** A jogosultság a csapatszerepből öröklődik
(Owner / Admin / Member). Külön projektszerepek v1-ben nincsenek.

**Indoklás:** Egyszerűbb modell, kevesebb hibalehetőség.

**Következmény:** A `project_members` tábla v1-ben nem kell.

## ADR-003: Törlés és archiválás

**Döntés:** A projekt archiválása külön állapot (`archived_at`).
A törlés soft delete (`deleted_at`) a projekteken és taskokon.

**Indoklás:** Véletlen törlés ellen védelem, az adatok visszaállíthatók.