Codeberg: 
Utredning. Relevans: arketyper og templater som inngår i eksportskjema. 
https://codeberg.org/openEHR-no/strukturert-journal-kreft-sjk-arbeidsomraade/src/branch/main/Kreftjournal%20templater%20kreftformer/Brystkreft

Dokumentasjon av filer i arbeidsområdet på Codeberg.
https://codeberg.org/openEHR-no/strukturert-journal-kreft-sjk-dokumentasjon

KNASK 
https://knask-test.kreftregistrering.no/skjema=KliniskMammaUtredning%204.0?theme=kneip
https://knask-test.kreftregistrering.no/

Sharepoint QA 
https://hsorhf.sharepoint.com/sites/OUSHF-X-Strukturertkreftjournal/_layouts/15/Doc.aspx?sourcedoc={132a2f9a-9e68-43bf-8aaa-a92cd064a47f}&action=edit&wd=target%28Aksjonspunkter%20-%20hentet%20fra%20referat%20og%20div.one%7C7198f3bd-e784-465c-9de3-9c159531e33b%2FBrystkreft%20Eli%20Larsen%20%E2%80%93%20Gjenbruk%20av%20variabler%7Cba0d134c-658b-4f8c-b18f-2463a6ce2701%2F%29&wdorigin=NavigationUrl

Teamskanaler
https://teams.microsoft.com/l/channel/19%3AbmStvLRsUtntLFcDP09cbSN9c-EKrtui5xHSx1bnzHE1%40thread.tacv2/SJK%20Bryst?groupId=0e18e4b0-c178-4d4b-972e-a8c2d4fd7440&tenantId=bdcbe535-f3cf-49f5-8a6a-fb6d98dc7837&ngc=true&allowXTenantAccess=true


Archetype Designer 
https://no.openehr.app.better.care/adl-designer/?session_state=895aef6f-7d1a-456e-941f-3610be76e82b&iss=https%3A%2F%2Fno.openehr.app.better.care%2Fauth%2Frealms%2FnorwayAdl&code=4e67750a-247d-4ea0-a375-509269c0ebc0.895aef6f-7d1a-456e-941f-3610be76e82b.64af9a53-271d-463a-bf7b-6c08c2d08bea#/designer/repos/bryst_samleskjema-7rf

Tiltak 20261007
-Sammenligne KNASK og kravspek: dokumentet for viderearbeid med det er lastet opp (KliniskMammaUtredning_v4_0_excel_form_mapping.html)
-Finne et ferdig eksportskjema for andre typer kreft for inspirasjon
-Åpne eksisterende templat i Dips Form Designer
-Gjennomgå eksisterende utkast av templat mot kravspek


Arbeidsmøte 20261014
-Fjern i templatet: Annet fra verdisett Funn i utredning
-Sjekke verdisett side: høyre, venstre SNOMED-koder. Dette ligger i Problem/diagnose utredning - Problem/diagnose (inkl TNM) høyre og tilsvarende for venstre
-Sjekke verdi multifokalitet få det inn i templat
-Fiks i skjema: Alle kartleggingsformål-felter skal skjules og være forhåndsutfylt. 
-Spørsmål: Kartleggingsspørmål i Kartlegging om sykdomshåndtering, hva skal være verdien på dette feltet?
-Endret i templat: Lagt til de ulike typene UL, skal gjøre det samme for ulike typer MR. Dette har jeg endret tilbake etter å ha snakket med Liv Laugen, se v0.0.8. Vi må se på utredningsdokumentet, for disse feltene skal hente verdier fra utredningsdokumentet, så derfor må vi ikke endre her. Kreftreg. må mappe.
Fjernet i v0.0.8 de ulike typene mammografi fordi dette dekkes under type. HAr derfor tilbakestilt de endringene jeg gjorde under møtet i v0.0.8.
Setter opp sak til møte på mandag slik at vi får sett på dette sammen med Liv og John Tore, og ev. Kanika. 

Arbeidsmøte 20261126
-Få tak i form- og opt-fil for bryst utredningsskjema. Sjekke i Dips Test og zip-fil på Livs github.
-Spør Liv: Er det forskjell på COMPOSITION.sjk_bryst_utredning.v2.3.21 og COMPOSITION.sjk_bryst_utredning.v2.3.22? Den siste ligger i Dips test. Den første er det vi har brukt i jobben med eksportskjema.
-Lage spørsmålsliste om avklaringer til kreftregisteret.





