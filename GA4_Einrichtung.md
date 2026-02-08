GA4-Einrichtung

1) Zielbild und Begriffe (kurz, damit die Schritte klar sind)

GA4 Property: Container für deine Messdaten (Zeitzone, Währung, Einstellungen).

Web Data Stream: Verbindung „Website → GA4“, liefert die Measurement ID (G-...).

Google tag / gtag.js: Direkt in HTML eingebauter Mess-Tag.

Tag Manager: Tag-Verwaltungsschicht (meist Best-Practice, weil flexibler, Consent & Events sauberer).

Die offizielle High-Level-Abfolge ist: Property → Data Stream → Tag einbauen → prüfen.

2) GA4 korrekt einrichten (UI, Schritt für Schritt)
Schritt 0 – Voraussetzungen

Zugriff auf die Google-Account(s), die später Besitzer/Editor sein sollen.

Zugriff auf den Website-Code (Repo/Hosting), um Tags in <head> einzubauen.

Schritt 1 – GA4 Account + Property anlegen

In Google Analytics 4 anmelden.

Admin → Create → Property.

Property-Name, Zeitzone (für dich typisch: Europe/Vienna), Währung (EUR) setzen.

Schritt 2 – Web Data Stream erstellen

Admin → Data collection and modification → Data streams.

Web auswählen.

Website-URL (mit https://www.xy.com) und Stream-Name setzen.

Enhanced measurement aktiv lassen (Startpunkt; später feinjustieren).

Ergebnis: Du bekommst eine Measurement ID (Format G-...). (In den API-Docs ist die Measurement ID ausdrücklich als „output only“ Feld dokumentiert.)

3) Tagging: Best Practice-Weg vs. Direkt-Einbau
Option A (Best Practice): über Google Tag Manager

Warum meist besser:

Consent-Handling, Events, spätere Änderungen ohne Deploy der Website.

Debug/Preview workflow.

Schritte:

GTM-Container (Web) erstellen.

In GTM einen Google tag konfigurieren (Tag ID = G-...) und auf All Pages / Initialization feuern lassen.

GTM-Snippet in deine Website einbauen (GTM liefert dir die beiden Snippets).

Hinweis: Die Tag-Templates/Bezeichnungen in GTM haben sich über die Zeit verändert („Google tag“ vs. ältere „GA4 Configuration“). Die offizielle GTM-Hilfe beschreibt den Ansatz über den Google tag.

Option B: Direkt via Google tag (gtag.js)

Wenn du möglichst wenig Abhängigkeiten willst, ist Direkt-Einbau ok.

Minimal-Snippet (in <head> jeder Seite):

<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>


Offizielle gtag.js-Doku:

4) Prüfung: „Misst GA4 wirklich?“ (ohne Rätselraten)
Realtime + DebugView (empfohlen)

Seite im Browser öffnen.

In GA4 → Reports → Realtime prüfen.

In Admin → DebugView prüfen (zeigt Events „live“, wenn Debug-Modus aktiv ist).

Debug-Modus aktivierst du z. B. über GTM Preview oder Tag Assistant; DebugView verlangt explizit Debug-Mode.

5) EU/DSGVO-Praxis: Consent Mode sauber aufsetzen (wichtig in AT/EU)

Google beschreibt für Consent Mode ausdrücklich:

Du brauchst vorher einen Consent-Mechanismus (Banner/CMP).

Es gibt Basic vs. Advanced Consent Mode.

Und in der Tag-Platform-Doku: du kannst Default-Consent regional steuern (ISO-Regionen).

Beispiel (gtag.js): Default „denied“, nach Einwilligung „granted“
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}

  // Default: keine Speicherung, bis Consent erteilt ist
  gtag('consent', 'default', {
    'ad_storage': 'denied',
    'analytics_storage': 'denied'
  });

  // ... wenn User zustimmt:
  // gtag('consent', 'update', {'ad_storage':'granted','analytics_storage':'granted'});
</script>


Wenn du GTM nutzt, ist Consent-Steuerung typischerweise noch sauberer (Consent Initialization etc.). Google beschreibt Consent Mode generell und die Voraussetzungen.

6) „Wo möglich automatisieren“: Was geht wirklich per API?
Automatisierbar (realistisch)

GA4-Property erstellen

Web Data Stream erstellen

(Später) Einstellungen/Assets über Admin API pflegen

Das ist genau der Scope der Google Analytics Admin API.

Nicht vollständig automatisierbar (typisch)

OAuth Consent Screen Publishing & manche Security-Freigaben: meist UI-Schritte.

Website-Code-Änderungen „in der echten Welt“: das kannst du automatisieren, wenn du dein Repo per Script änderst – aber Google erzeugt dir nicht automatisch den PR.

Wenn du noch gar keinen Analytics-Account hast: es gibt zwar Account-Provisioning via Ticket, aber ein Mensch muss die ToS akzeptieren.

7) Automatisierung konkret: Python-Script zum Erstellen von Property + Web Data Stream
7.1 Voraussetzungen (einmalig)

Google Cloud Projekt anlegen.

Admin API aktivieren (Service heißt analyticsadmin.googleapis.com).

OAuth Client Credentials für „Desktop App“ erstellen und client_secret.json downloaden.

Der User, der OAuth macht, muss in Analytics die Berechtigung haben, Properties anzulegen.

Google hat für den Admin API-Zugang auch einen offiziellen Quickstart (Auth-Varianten User vs Service Account).

7.2 requirements.txt
google-api-python-client==2.*
google-auth==2.*
google-auth-oauthlib==1.*

7.3 Script ga4_create_property_and_stream.py
import argparse
from google_auth_oauthlib.flow import InstalledAppFlow
from googleapiclient.discovery import build

# Minimal scopes for Admin API write actions
SCOPES = ["https://www.googleapis.com/auth/analytics.edit"]

def main():
    parser = argparse.ArgumentParser(description="Create GA4 property + web data stream via Analytics Admin API.")
    parser.add_argument("--account_id", required=True, help="Numeric GA Account ID (e.g., 123456789)")
    parser.add_argument("--property_name", required=True, help="GA4 property display name")
    parser.add_argument("--time_zone", default="Europe/Vienna", help="IANA timezone, e.g. Europe/Vienna")
    parser.add_argument("--currency", default="EUR", help="ISO 4217 currency code, e.g. EUR")
    parser.add_argument("--stream_name", required=True, help="Web data stream display name")
    parser.add_argument("--default_uri", required=True, help="Default URI, e.g. https://www.xy.com")
    parser.add_argument("--client_secret", default="client_secret.json", help="OAuth client secret json")
    args = parser.parse_args()

    flow = InstalledAppFlow.from_client_secrets_file(args.client_secret, SCOPES)
    creds = flow.run_local_server(port=0)

    admin = build("analyticsadmin", "v1beta", credentials=creds)

    # Create GA4 Property
    prop_body = {
        "displayName": args.property_name,
        "timeZone": args.time_zone,
        "currencyCode": args.currency,
        "account": f"accounts/{args.account_id}",
    }
    prop = admin.properties().create(body=prop_body).execute()
    property_resource = prop["name"]  # e.g. "properties/1234"

    # Create Web Data Stream
    stream_body = {
        "type": "WEB_DATA_STREAM",
        "displayName": args.stream_name,
        "webStreamData": {
            "defaultUri": args.default_uri
        }
    }
    stream = admin.properties().dataStreams().create(parent=property_resource, body=stream_body).execute()

    measurement_id = stream.get("webStreamData", {}).get("measurementId")

    print("Created property:", property_resource)
    print("Created web data stream:", stream["name"])
    print("Measurement ID:", measurement_id)

if __name__ == "__main__":
    main()


Warum das so aufgebaut ist:

Property-Felder (DisplayName/TimeZone/Currency/Account) sind im Properties-Resource-Schema definiert.

Web Data Stream braucht type=WEB_DATA_STREAM + webStreamData.defaultUri; Measurement ID kommt als Output.

8) Bonus: Account-Provisioning (nur wenn du noch gar keinen Analytics-Account hast)

Die Admin API hat accounts.provisionAccountTicket; der Flow ist ticket-basiert, und danach ist ToS-Akzeptanz nötig.
Praktisch: Ich würde das nur nutzen, wenn du wirklich „GA4 komplett neu“ automatisieren willst – sonst ist UI schneller.

9) Empfehlung für deine spätere Endausbaustufe (für dein Gesamtprojekt)

Für deinen späteren „SEO/AI-Crawler Optimizer“ ist diese Reihenfolge sinnvoll:

GA4 sauber messen (dieser Guide)

Search Console anbinden (API später fürs Reporting)

Erst dann Prompt-/Agent-Loop für Content/Meta/Tech-SEO (sonst optimierst du blind)
