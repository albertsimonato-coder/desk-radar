# Desk Radar employer backlog

The queue the evening routine works through: every evening it takes the first 20 rows that are
still in the tier tables below (after any rows you left in `wishlist.md`), finds each employer's
careers portal, adds it to `companies.yaml`, scans it once, and moves the row to the "Processed"
table at the bottom. Tiers are ordered by closeness to the career path (valuation, private
equity, corporate finance, sales and trading, commodities trading, then the rest), so the queue
is worked top to bottom.

You can edit this file freely: add rows, delete rows you do not want, reorder, or move a row to
the top to get it added tonight. `wishlist.md` still works and is always processed first.

Columns: **Company** as you would say it; **Group** one of `bank`, `boutique`, `asset_manager`,
`commodities`, `exchange`, `prop_trading`, `advisory`, `corporate`; **Priority** `1` = scanned
daily, `2` = Mondays; **Hint** an optional careers URL or note. Leave a row's Hint empty to let
the routine find the portal.

When fewer than 60 rows remain in the tier tables, the routine appends new candidates of its own
(following the same tier order) so the queue never runs dry.

## Tier 1: valuation, transaction services, M&A advisory

| Company | Group | Priority | Hint |
|---|---|---|---|

## Tier 2: private equity, private credit, infrastructure

| Company | Group | Priority | Hint |
|---|---|---|---|
| Quilvest | asset_manager | 2 | |

## Tier 3: corporate finance and treasury inside corporates

| Company | Group | Priority | Hint |
|---|---|---|---|

_Dropped on 2026-11-08: the user wants M&A and investment banking, not finance roles inside corporates. Do not refill this tier._

## Tier 4: sales and trading, brokers, exchanges, market infrastructure

| Company | Group | Priority | Hint |
|---|---|---|---|
| Currenex | exchange | 2 | |
| Mischler Financial | bank | 2 | |
| EPEX Spot | exchange | 2 | |
| Powernext | exchange | 2 | |
| GME Gestore Mercati Energetici | exchange | 2 | |
| Kraken | exchange | 2 | |
| Coinbase | exchange | 2 | |
| Bitpanda | exchange | 2 | |
| Zodia Custody | exchange | 2 | |
| Copper | exchange | 2 | |
| Talos | exchange | 2 | |
| OakNorth | bank | 2 | |
| ClearBank | bank | 2 | |
| Funding Circle | bank | 2 | |
| Satispay | bank | 2 | |
| Monzo | bank | 2 | |
| Starling | bank | 2 | |
| Zopa | bank | 2 | |
| Bitstamp | exchange | 2 | |

## Tier 5: commodities trading, energy, metals, agri, shipping

| Company | Group | Priority | Hint |
|---|---|---|---|
| Gearbulk | commodities | 2 | |
| Ardmore Shipping | commodities | 2 | |
| Triland Metals | commodities | 2 | |
| Amalgamated Metal Trading | commodities | 2 | |
| Diana Shipping | commodities | 2 | |
| Coeclerici | commodities | 2 | |
| Fratelli Cosulich | commodities | 2 | |
| Premuda | commodities | 2 | |
| Tradium | commodities | 2 | |
| Gazprom Marketing & Trading | commodities | 2 | |

## Tier 6: market risk, treasury, central banks, ratings, insurance markets

| Company | Group | Priority | Hint |
|---|---|---|---|

## Tier 7: asset managers, hedge funds, quant and market makers

| Company | Group | Priority | Hint |
|---|---|---|---|

## Tier 8: consulting and other finance

| Company | Group | Priority | Hint |
|---|---|---|---|
| RBC Investor Services | advisory | 2 | |
| Cluttons | advisory | 2 | |
| Lockton | advisory | 2 | |
| Kneip | advisory | 2 | |
| Lemanik | advisory | 2 | |
| MJ Hudson | advisory | 2 | |
| Mount Street Group | advisory | 2 | |
| Crestbridge | advisory | 2 | |
| Link Fund Solutions | advisory | 2 | |
| Maples Group | advisory | 2 | |
| Elvaston Capital | advisory | 2 | |
| Business Integration Partners | advisory | 2 | |
| PA Consulting | advisory | 2 | |
| Loyens & Loeff | advisory | 2 | |
| Arendt & Medernach | advisory | 2 | |
| Elvinger Hoss | advisory | 2 | |
| Ogier | advisory | 2 | |
| Mourant | advisory | 2 | |
| Appleby | advisory | 2 | |
| Matheson | advisory | 2 | |
| Chiomenti | advisory | 2 | |
| Legance | advisory | 2 | |
| Clifford Chance | advisory | 2 | |

## Processed

Rows the routine has handled. "live" means the source is scanned; "manual" means the entry
exists in `companies.yaml` but no feed could be read (with the reason), and "already in
registry" means it was there before.

| Company | Added on | Result |
|---|---|---|
| Deloitte UK | 2026-11-03 | live (Avature listing, ~594 roles, 3 in scope) |
| PwC UK | 2026-11-03 | manual (403 to non-browser clients) |
| KPMG UK | 2026-11-03 | live (SuccessFactors sitemap, London pages only; 61 pages still to open) |
| Deloitte Italia | 2026-11-03 | manual (Avature portal shared with Greece etc., no location in listing) |
| PwC Italia | 2026-11-03 | manual (403 to non-browser clients) |
| KPMG Italia | 2026-11-03 | live (SuccessFactors sitemap, 27 in scope so far) |
| PwC Luxembourg | 2026-11-03 | manual (403 to non-browser clients) |
| KPMG Luxembourg | 2026-11-03 | live (SuccessFactors sitemap, 18 in scope) |
| Deloitte Luxembourg | 2026-11-03 | live (SuccessFactors sitemap, 19 in scope) |
| FTI Consulting | 2026-11-03 | manual (Coveo JavaScript search, no feed) |
| AlixPartners | 2026-11-03 | manual (client-rendered job search, no feed) |
| Accuracy | 2026-11-03 | manual (JavaScript app on bc.direct, no feed) |
| Eight Advisory | 2026-11-03 | manual (site fails TLS handshake from plain clients) |
| Teneo | 2026-11-03 | manual (403 to non-browser clients) |
| Interpath Advisory | 2026-11-03 | manual (Workable account found but rate-limited with 429; retry later) |
| Evelyn Partners | 2026-11-03 | live (SmartRecruiters, 17 postings, 9 in scope) |
| Stout | 2026-11-03 | live (Workday, 41 postings, 2 in scope) |
| Alantra | 2026-11-03 | live (Workday, 51 postings, 3 in scope) |
| Oaklins | 2026-11-03 | manual (network of local firms, no vacancy list) |
| Clearwater International | 2026-11-03 | manual (403 to non-browser clients) |
| DC Advisory | 2026-11-04 | manual (403 to non-browser clients) |
| Baird | 2026-11-04 | manual (403 to non-browser clients) |
| Stifel | 2026-11-04 | live (iCIMS sitemap, ~143 jobs mostly US, 0 in scope so far; 83 pages still to open) |
| William Blair | 2026-11-04 | live (Greenhouse, 48 postings, 3 in scope) |
| Raymond James | 2026-11-04 | manual (403 to non-browser clients) |
| Piper Sandler | 2026-11-04 | live (Workday wd501, 51 postings, 9 in scope) |
| Harris Williams | 2026-11-04 | live (Workday on PNC's tenant, 13 postings, 7 in scope) |
| Cavendish | 2026-11-04 | manual (static vacancy page, no feed) |
| Arma Partners | 2026-11-04 | manual (no open vacancies, no feed) |
| Fenchurch Advisory | 2026-11-04 | manual (no vacancy list, email applications) |
| Equita | 2026-11-04 | manual (empty open-positions block, email applications) |
| Vitale & Co | 2026-11-04 | manual (no vacancy list, email applications) |
| Fineurop Soditic | 2026-11-04 | manual (site unreachable (TLS error / 502)) |
| Klecha & Co | 2026-11-04 | manual (site unreachable (502)) |
| Ethica Group | 2026-11-04 | manual (no careers page) |
| Intermonte | 2026-11-04 | manual (no careers page) |
| Banca Akros | 2026-11-04 | manual (Banco BPM Intervieweb form only, no feed) |
| Banca Profilo | 2026-11-04 | manual (single teaser card, no feed) |
| Deutsche Numis | 2026-11-04 | already in registry (hires on the Deutsche Bank portal, entry Deutsche Bank) |
| Berenberg | 2026-11-04 | live (search-our-jobs listing, 48 postings, 10 in scope) |
| Greenhill (Mizuho) | 2026-11-04 | already in registry (greenhill.com now redirects to Mizuho; entry Mizuho EMEA) |
| Natixis Partners | 2026-11-04 | already in registry (hires via the Natixis portal, entry Natixis) |
| KKR | 2026-11-04 | manual (Greenhouse embed with hidden board token) |
| TPG | 2026-11-05 | live (Greenhouse, 19 roles, none in scope) |
| Bain Capital | 2026-11-05 | live (Workday, 31 roles) |
| CVC Capital Partners | 2026-11-05 | manual (no careers page or feed; CVC Credit Workable 429) |
| EQT | 2026-11-05 | live (Greenhouse) |
| Permira | 2026-11-05 | live (Greenhouse, slug permiraexternalprivate) |
| Cinven | 2026-11-05 | manual (no vacancy list or feed) |
| Advent International | 2026-11-05 | manual (403 to plain clients) |
| Warburg Pincus | 2026-11-05 | manual (ClearCompany JavaScript portal, 403 on main site) |
| Hg | 2026-11-05 | manual (no vacancy list) |
| Bridgepoint | 2026-11-05 | manual (SmartRecruiters board empty, site behind bot challenge) |
| PAI Partners | 2026-11-05 | live (Recruitee sitemap) |
| Eurazeo | 2026-11-05 | manual (JobTeaser / Cornerstone, no feed) |
| Investindustrial | 2026-11-05 | manual (no careers page) |
| Clessidra | 2026-11-05 | manual (no job list or feed) |
| Ambienta | 2026-11-05 | manual (application form only) |
| Alpha Private Equity | 2026-11-05 | manual (no careers page) |
| Charterhouse Capital Partners | 2026-11-05 | manual (no careers page) |
| Partners Group | 2026-11-05 | live (SuccessFactors sitemap, target-city pages) |
| Intermediate Capital Group (ICG) | 2026-11-05 | live (Workday) |
| Triton Partners | 2026-11-05 | live (Workday, 5 roles, none in scope) |
| Nordic Capital | 2026-11-06 | live (Teamtailor jobs.rss, 4 roles, 0 in scope) |
| General Atlantic | 2026-11-06 | live (Greenhouse, 14 roles, 0 in scope) |
| Silver Lake | 2026-11-06 | manual (site 403; Greenhouse page is a talent-database form) |
| Thoma Bravo | 2026-11-06 | manual (no ATS or job list on careers page) |
| Oaktree Capital Management | 2026-11-06 | manual (Workday, 52 roles, but adapter collapses ids: country is first bullet field) |
| Ares Management | 2026-11-06 | manual (site 403, Workday site not public) |
| Brookfield | 2026-11-06 | live (Workday, 142 roles, 7 in scope) |
| Antin Infrastructure Partners | 2026-11-06 | live (Teamtailor jobs.rss, 1 role, 0 in scope) |
| 3i Group | 2026-11-06 | manual (site 403) |
| Inflexion | 2026-11-06 | manual (no careers page) |
| Livingbridge | 2026-11-06 | manual (no careers page) |
| LDC | 2026-11-06 | manual (email applications, no job list) |
| ECI Partners | 2026-11-06 | manual (no careers page) |
| Montagu | 2026-11-06 | manual (no careers page) |
| Astorg | 2026-11-06 | manual (no careers page, proxy error on astorg-partners.com) |
| Tikehau Capital | 2026-11-06 | live (SmartRecruiters, 1 role, 1 in scope) |
| Arcmont Asset Management | 2026-11-06 | manual (site unreachable through proxy) |
| Hayfin Capital Management | 2026-11-06 | manual (Workable account exists but answered 429 tonight; retry) |
| Blue Owl | 2026-11-06 | manual (site 403, no public ATS found) |
| HPS Investment Partners | 2026-11-06 | live (Greenhouse, 1 role, 0 in scope) |
| Sixth Street | 2026-11-07 | live (Workday, 18 roles, 0 in scope) |
| Golub Capital | 2026-11-07 | manual (site 403, Workday site name not public) |
| Fondo Italiano d'Investimento | 2026-11-07 | manual (no careers page or job list) |
| Quadrivio Group | 2026-11-07 | manual (no careers page or job list) |
| Wise Equity | 2026-11-07 | manual (no careers page) |
| NB Renaissance | 2026-11-07 | manual (no vacancy list; only Neuberger Berman Workday tenant link) |
| F2i | 2026-11-07 | manual (no careers page found; f2i.it unreachable) |
| Mandarin Capital Partners | 2026-11-07 | manual (site unreachable through proxy) |
| Green Arrow Capital | 2026-11-07 | manual (site unreachable through proxy) |
| Xenon Private Equity | 2026-11-07 | manual (no careers page) |
| Tamburi Investment Partners | 2026-11-07 | manual (editorial work-with-us page, no job list) |
| Apax Partners | 2026-11-07 | live (Lever board exists, 0 roles today) |
| Coller Capital | 2026-11-07 | manual (Teamtailor RSS answers but is empty today; switch to sitemap when roles appear) |
| Pantheon | 2026-11-07 | live (Greenhouse `pantheonpublic`, 7 roles, 1 in scope) |
| HarbourVest | 2026-11-07 | live (Workday, 77 roles, 6 in scope) |
| LGT Capital Partners | 2026-11-07 | live (Workday, 8 in scope) |
| Capital Dynamics | 2026-11-07 | live (Greenhouse, 10 roles, 1 in scope) |
| Unigestion | 2026-11-07 | manual (application form only, no job list) |
| Hamilton Lane | 2026-11-07 | live (Workday, 50 roles, 5 in scope) |
| StepStone Group | 2026-11-07 | live (Greenhouse, 62 roles, 1 in scope) |
| Vista Equity Partners | 2026-11-08 | manual (site 403, bot protection) |
| Francisco Partners | 2026-11-08 | manual (careers link is a Getro portfolio job board, JavaScript, no feed) |
| Searchlight Capital | 2026-11-08 | manual (site 403, bot protection) |
| Stirling Square | 2026-11-08 | manual (no careers page or job list) |
| Exponent Private Equity | 2026-11-08 | manual (no careers page or job list) |
| Epiris | 2026-11-08 | manual (site 403, bot protection) |
| Pollen Street | 2026-11-08 | manual (no careers page found) |
| AnaCap | 2026-11-08 | manual (no careers page or job list) |
| CDP Equity | 2026-11-08 | manual (Radware bot challenge on cdp.it) |
| Eni | 2026-11-08 | removed 2026-11-08 (corporate finance out of scope; was: manual (Oracle HCM on jobs.eni.com, TLS chain fails verification through the proxy; retry later)) |
| Leonardo | 2026-11-08 | removed 2026-11-08 (corporate finance out of scope; was: live (Workday, 849 roles, 253 in scope)) |
| Stellantis | 2026-11-08 | removed 2026-11-08 (corporate finance out of scope; was: manual (site 403; WordPress careers site with JavaScript search, no job feed)) |
| Ferrari | 2026-11-08 | removed 2026-11-08 (corporate finance out of scope; was: live (SuccessFactors sitemap, Italian and target-city pages only, 1 role, 1 in scope)) |
| Prada Group | 2026-11-08 | removed 2026-11-08 (corporate finance out of scope; was: live (SuccessFactors sitemap, target-city pages only, 26 roles, 26 in scope)) |
| EssilorLuxottica | 2026-11-08 | removed 2026-11-08 (corporate finance out of scope; was: manual (JavaScript job search, no feed found)) |
| Pirelli | 2026-11-08 | removed 2026-11-08 (corporate finance out of scope; was: manual (JavaScript job search, no feed found)) |
| TIM (Telecom Italia) | 2026-11-08 | removed 2026-11-08 (corporate finance out of scope; was: manual (JavaScript job search, no feed found)) |
| A2A | 2026-11-08 | removed 2026-11-08 (corporate finance out of scope; was: manual (Oracle HCM API blocked by WAF, 403)) |
| Snam | 2026-11-08 | removed 2026-11-08 (corporate finance out of scope; was: manual (no careers page reachable)) |
| Terna | 2026-11-08 | removed 2026-11-08 (corporate finance out of scope; was: manual (no ATS link or feed found)) |
| BNY | 2026-11-09 | live (21 in scope) |
| State Street | 2026-11-09 | live (14 in scope) |
| Northern Trust | 2026-11-09 | live (34 in scope) |
| Scotiabank | 2026-11-09 | live (13 in scope) |
| CIBC | 2026-11-09 | live (0 in scope) |
| BMO Capital Markets | 2026-11-09 | live (0 in scope) |
| ANZ | 2026-11-09 | live (1 in scope) |
| Commerzbank | 2026-11-09 | live (5 in scope) |
| Danske Bank | 2026-11-09 | live (0 in scope) |
| SEB | 2026-11-09 | manual (careers page only) |
| DNB | 2026-11-09 | live (0 in scope) |
| KBC | 2026-11-09 | manual (local per-country portals (kbc.be/jobs, jobs.cbc.be), belgian roles, no feed) |
| ABN AMRO | 2026-11-09 | live (11 in scope) |
| Erste Group | 2026-11-09 | manual (vacancies are a javascript sap job-board app) |
| Raiffeisen Bank International | 2026-11-09 | live (0 in scope) |
| Bank of China (UK) | 2026-11-09 | manual (uk site redirects to boc.cn, bankofchina.co.uk fails tls) |
| ICBC Standard Bank | 2026-11-09 | manual (both domains answer 403 to plain clients) |
| SMBC Group EMEA | 2026-11-09 | live (14 in scope) |
| Daiwa Capital Markets Europe | 2026-11-09 | manual (careers page lists no vacancies and links to no ats) |
| Investec | 2026-11-09 | manual (403 to plain clients) |
| Close Brothers | 2026-11-10 | manual (SuccessFactors portal behind the careers page, no public feed) |
| Cantor Fitzgerald | 2026-11-10 | manual (403 to non-browser clients) |
| BGC Group | 2026-11-10 | manual (403 to non-browser clients) |
| Tradition (Compagnie Financière Tradition) | 2026-11-10 | manual (no vacancy list or ATS link) |
| ODDO BHF | 2026-11-10 | manual (client-rendered job list, no feed) |
| Kepler Cheuvreux | 2026-11-10 | live (Teamtailor RSS feed, 4 roles, 2 in scope) |
| Banco BPM | 2026-11-10 | manual (careers section without reachable ATS or feed) |
| BPER Banca | 2026-11-10 | manual (no careers page reachable) |
| Credem | 2026-11-10 | live (Oracle HCM REST API) |
| Banca Mediolanum | 2026-11-10 | manual (403 to non-browser clients) |
| FinecoBank | 2026-11-10 | manual (careers URL moved, no vacancy portal found) |
| Banca Generali | 2026-11-10 | manual (careers section not reachable, no ATS found) |
| Banca Ifis | 2026-11-10 | live (own job board, 3 listing pages, title from job page) |
| illimity | 2026-11-10 | live (Workday, 1 posting tonight) |
| Vontobel | 2026-11-10 | live (Workday, 58 roles, 13 in scope) |
| EFG International | 2026-11-10 | manual (403 to non-browser clients) |
| Mirabaud | 2026-11-10 | live (server-rendered listing, 10 roles, 2 in scope) |
| Bank Syz | 2026-11-10 | manual (site unreachable through the proxy, 502) |
| Zürcher Kantonalbank | 2026-11-10 | manual (jobs.zkb.ch unreachable through the proxy, 502) |
| Raiffeisen Switzerland | 2026-11-10 | manual (JavaScript career-center app, no feed) |
| Banque Internationale à Luxembourg | 2026-11-11 | manual (portal not identified, careers URLs 404 / 502) |
| Spuerkeess | 2026-11-11 | manual (Cornerstone JavaScript portal, no feed) |
| Quintet Private Bank | 2026-11-11 | live (server-rendered vacancies listing, 6 roles in scope) |
| CACEIS | 2026-11-11 | manual (412 to plain clients) |
| Bpifrance | 2026-11-11 | manual (no careers page or ATS link found) |
| La Banque Postale | 2026-11-11 | manual (403 to non-browser clients) |
| CIC Market Solutions | 2026-11-11 | manual (static join-us page, no vacancy list) |
| Swissquote | 2026-11-11 | live (SmartRecruiters, 7 roles in scope) |
| IG Group | 2026-11-11 | live (Workday, 6 in scope) |
| CMC Markets | 2026-11-11 | live (Workday, 5 in scope) |
| Saxo Bank | 2026-11-11 | live (Workday, 5 in scope) |
| Interactive Brokers | 2026-11-11 | manual (Dayforce JavaScript portal, no feed) |
| XTB | 2026-11-11 | manual (403 to non-browser clients) |
| eToro | 2026-11-11 | live (server-rendered listing, 17 roles, 0 in scope (Israel/US)) |
| Plus500 | 2026-11-11 | manual (no vacancy list or ATS link found) |
| Tradeweb | 2026-11-11 | manual (403 to non-browser clients) |
| MarketAxess | 2026-11-11 | manual (JavaScript job list, no feed) |
| Bloomberg | 2026-11-11 | manual (403 to non-browser clients) |
| CME Group | 2026-11-11 | live (Workday, 2 in scope) |
| Cboe | 2026-11-11 | live (Phenom People, ~114 roles, 0 in scope (US only today)) |
| Nasdaq | 2026-11-12 | live (Workday, 6 in scope) |
| SIX Group | 2026-11-12 | live (SuccessFactors sitemap, 10 in scope) |
| London Metal Exchange | 2026-11-12 | manual (403 to non-browser clients) |
| EEX (European Energy Exchange) | 2026-11-12 | live (SuccessFactors sitemap on Deutsche Börse site, 9 in scope) |
| Liquidnet | 2026-11-12 | manual (JavaScript job list, Workday report needs credentials) |
| Instinet | 2026-11-12 | manual (403 to non-browser clients) |
| Freepoint Commodities | 2026-11-12 | live (Workday, 1 role, 0 in scope) |
| Hartree Partners | 2026-11-12 | manual (403 to non-browser clients) |
| Mabanaft | 2026-11-12 | manual (no job feed, HubSpot form site) |
| Petroineos | 2026-11-12 | manual (403 to non-browser clients) |
| Equinor | 2026-11-12 | live (Workday, 1 in scope) |
| Eni Trading & Shipping | 2026-11-12 | manual (Taleo JavaScript portal) |
| Uniper | 2026-11-12 | live (SuccessFactors sitemap, 7 in scope) |
| RWE Supply & Trading | 2026-11-12 | live (SuccessFactors sitemap, 26 in scope) |
| EDF Trading | 2026-11-12 | live (Workday, 6 in scope) |
| ENGIE Global Energy Management & Sales | 2026-11-12 | manual (portal not identified, 404/502) |
| Axpo | 2026-11-12 | live (Teamtailor RSS, 29 in scope) |
| Alpiq | 2026-11-12 | live (server-rendered listing, 4 in scope) |
| BKW | 2026-11-12 | manual (JavaScript career centre, no feed) |
| Statkraft | 2026-11-12 | live (SmartRecruiters, 31 in scope) |
| Ørsted | 2026-11-13 | manual (JavaScript vacancy list, no feed) |
| Vattenfall | 2026-11-13 | live (SmartRecruiters, 81 kept; Sweden/Germany/NL/Denmark roles) |
| Centrica | 2026-11-13 | live (Workday, 10 in scope) |
| SEFE | 2026-11-13 | live (SuccessFactors sitemap, 5 in scope) |
| Bunge | 2026-11-13 | manual (SuccessFactors without sitemap or feed; bunge.com 403) |
| COFCO International | 2026-11-13 | live (SuccessFactors sitemap, 21 in scope) |
| Olam Agri | 2026-11-13 | live (SuccessFactors sitemap, 30 in scope) |
| ED&F Man | 2026-11-13 | live (job pages harvested from the opportunities listing, 13 in scope) |
| Sucden | 2026-11-13 | manual (no openings listed, spontaneous application only) |
| Czarnikow | 2026-11-13 | manual (Occupop Next.js app, no feed) |
| Wilmar | 2026-11-13 | manual (regional portals only) |
| Amaggi | 2026-11-13 | manual (no careers page found) |
| Concord Resources | 2026-11-13 | manual (no job listings or ATS link) |
| IXM | 2026-11-13 | manual (site refuses plain HTTP clients) |
| Traxys | 2026-11-13 | manual (static careers page, no listings) |
| Ocean Partners | 2026-11-13 | manual (403 to non-browser clients) |
| Transamine | 2026-11-13 | manual (no careers page) |
| Anglo American | 2026-11-13 | live (SmartRecruiters, 52 in scope) |
| Rio Tinto | 2026-11-13 | live (Workday, 70 in scope) |
| BHP | 2026-11-13 | live (SuccessFactors sitemap, 29 in scope, 59 more pages queued) |
| Vale | 2026-11-14 | manual (Eightfold portal, JSON API answers but no adapter yet) |
| Aurubis | 2026-11-14 | live (job-shop sitemap, 54 roles, 0 in scope) |
| Boliden | 2026-11-14 | live (Workday, 37 in scope) |
| Litasco | 2026-11-14 | manual (no listings or ATS link on careers page) |
| SOCAR Trading | 2026-11-14 | manual (no careers page) |
| Aramco Trading | 2026-11-14 | manual (SuccessFactors search rendered by JavaScript, no feed) |
| ADNOC Global Trading | 2026-11-14 | manual (site resets plain clients) |
| PetroChina International (London) | 2026-11-14 | manual (site resets plain clients) |
| Unipec UK | 2026-11-14 | manual (site unreachable) |
| Alvean | 2026-11-14 | manual (no careers page) |
| Ameropa | 2026-11-14 | manual (careers page only links to LinkedIn) |
| Engelhart Commodities Trading Partners | 2026-11-14 | live (Greenhouse, 3 roles, 0 in scope) |
| BB Energy | 2026-11-14 | live (BambooHR, 8 roles, 0 in scope) |
| Varo Energy | 2026-11-14 | manual (no careers page on varopreem.com) |
| Trailstone | 2026-11-14 | manual (no careers page) |
| Danske Commodities | 2026-11-14 | live (own vacancies page, 5 in scope) |
| InCommodities | 2026-11-14 | live (Hr-On listing page, 6 in scope) |
| MET Group | 2026-11-14 | live (SmartRecruiters, 13 in scope of 64) |
| EnBW | 2026-11-14 | live (Phenom API, 139 roles, 0 in scope) |
| E.ON | 2026-11-14 | live (Oracle HCM REST API, 145 roles, 1 in scope) |
| Iberdrola | 2026-11-15 | manual (iberdrola.com answers 403) |
| Octopus Energy | 2026-11-15 | live (Lever, 156 roles, 30 in scope) |
| Drax | 2026-11-15 | manual (drax.com answers 403) |
| SSE | 2026-11-15 | live (own site sitemap with JSON-LD, 80 roles, 27 in scope) |
| ScottishPower | 2026-11-15 | manual (site answers 403) |
| National Grid | 2026-11-15 | manual (site answers 403) |
| Eni Plenitude | 2026-11-15 | manual (Eni Taleo portal, JavaScript search, no feed) |
| Duferco | 2026-11-15 | manual (no careers page) |
| Gerald Group | 2026-11-15 | manual (empty careers stub, no listings) |
| Puma Energy | 2026-11-15 | live (Workday on Trafigura tenant, 44 roles, 7 in scope) |
| Repsol Trading | 2026-11-15 | live (Workday whole-of-Repsol board, 59 roles, 18 in scope) |
| OMV Trading | 2026-11-15 | live (SuccessFactors sitemap, 8 target-city pages opened, 0 in scope) |
| Galp Trading | 2026-11-15 | live (SuccessFactors sitemap, 20 roles, 20 in scope) |
| Moeve (Cepsa) Trading | 2026-11-15 | live (SuccessFactors sitemap, 38 roles, 31 in scope) |
| Phillips 66 (UK) | 2026-11-15 | live (SuccessFactors sitemap, 37 pages opened, 3 in scope) |
| Clarksons | 2026-11-15 | live (SuccessFactors sitemap, 37 roles, 18 in scope) |
| Braemar | 2026-11-15 | manual (roles page only links to LinkedIn) |
| Simpson Spence Young | 2026-11-15 | manual (ssy.co unreachable, no careers page found) |
| Howe Robinson Partners | 2026-11-15 | live (WordPress directory listing, 3 roles, 2 in scope) |
| Affinity Shipping | 2026-11-15 | manual (careers page states no open positions) |
| CSC Commodities | 2026-11-16 | already in registry (CSC is part of Marex and hires on the Marex portal, entry Marex) |
| Maersk | 2026-11-16 | manual (JavaScript vacancies search, Workday site name not public) |
| MSC | 2026-11-16 | manual (403 to non-browser clients) |
| Oldendorff | 2026-11-16 | manual (static careers page, no feed) |
| Klaveness | 2026-11-16 | manual (Squarespace vacancies page, no feed) |
| Hafnia | 2026-11-16 | manual (recruiterpal.com JavaScript portal, no feed) |
| Frontline | 2026-11-16 | manual (no careers page or vacancy list) |
| Scorpio Tankers | 2026-11-16 | manual (no careers page or vacancy list) |
| d'Amico | 2026-11-16 | manual (join-us.it portal refuses connections through the proxy) |
| Grimaldi | 2026-11-16 | manual (site resets connections from plain clients) |
| Amerex | 2026-11-16 | manual (403 to non-browser clients) |
| Bank of England | 2026-11-16 | live (Oracle HCM REST API, 3 in scope) |
| European Central Bank | 2026-11-16 | live (Avature listing, Frankfurt only, 2 in scope) |
| Banca d'Italia | 2026-11-16 | manual (competitions on a static page, no feed) |
| Swiss National Bank | 2026-11-16 | live (SuccessFactors sitemap, 10 in scope) |
| Banque de France | 2026-11-16 | manual (403 to non-browser clients) |
| Central Bank of Ireland | 2026-11-16 | manual (Candidate Manager list has no location, so scope drops it) |
| Bank for International Settlements | 2026-11-16 | manual (Workday tenant behind a Cloudflare challenge, 429 to the adapter) |
| European Banking Authority | 2026-11-16 | live (own recruitment site, 1 in scope) |
| ESMA | 2026-11-16 | manual (adequasys.com login portal, no feed) |
| EBRD | 2026-11-16 | live (SuccessFactors RSS feed, 6 in scope, London) |
| Fitch Ratings | 2026-11-17 | manual (Fitch Group careers sites unreachable from plain clients) |
| Moody's | 2026-11-17 | live (sitemap, careers.moodys.com JSON-LD pages, ~340 roles worldwide) |
| Morningstar DBRS | 2026-11-17 | live (Workday, 54 roles) |
| Scope Ratings | 2026-11-17 | manual (client-rendered single-page app, no feed) |
| MSCI | 2026-11-17 | live (sitemap, careers.msci.com JSON-LD pages, ~130 roles worldwide) |
| FactSet | 2026-11-17 | manual (client-rendered careers page, no ATS or feed found) |
| Lloyd's of London | 2026-11-17 | live (Workday, 8 roles) |
| Aon | 2026-11-17 | live (iCIMS/Jibe API on jobs.aon.com, ~1000 roles worldwide) |
| Marsh McLennan | 2026-11-17 | live (Phenom People site) |
| WTW | 2026-11-17 | live (sitemap of careers.wtwco.com, ~640 job pages worldwide) |
| Nationwide Building Society | 2026-11-17 | manual (Angular single-page app, no sitemap or feed) |
| Legal & General | 2026-11-17 | live (careers.legalandgeneral.com /jobs listing with sitemap adapter; first page only) |
| Prudential plc | 2026-11-17 | live (Workday, ~470 roles, almost all Asia/Africa) |
| Phoenix Group | 2026-11-17 | live (Oracle HCM REST API) |
| Schroders | 2026-11-17 | live (Oracle HCM REST API) |
| abrdn | 2026-11-17 | live (Workday, 21 roles) |
| Legal & General Investment Management | 2026-11-17 | manual (hires on the Legal & General group site; no separate feed) |
| M&G | 2026-11-17 | live (Workday, ~143 roles) |
| Jupiter Asset Management | 2026-11-17 | manual (no careers page or ATS reachable from plain clients) |
| Fidelity International | 2026-11-17 | live (Workday site 001, ~79 roles) |
| Baillie Gifford | 2026-11-18 | live (Workday, 11 roles by curl; adapter run got 429) |
| Aviva Investors | 2026-11-18 | live (Workday, adapter run got 429) |
| Amundi | 2026-11-18 | live (RSS feed read with the sitemap adapter, 6 postings kept) |
| Natixis Investment Managers | 2026-11-18 | manual (no careers page, JavaScript group portal) |
| Eurizon Capital | 2026-11-18 | already in registry (hires on the Intesa Sanpaolo portal, entry Intesa Sanpaolo) |
| Anima SGR | 2026-11-18 | manual (static page, email applications) |
| Generali Investments | 2026-11-18 | manual (JavaScript group portal) |
| Azimut | 2026-11-18 | manual (no vacancy list) |
| Kairos Partners | 2026-11-18 | manual (no careers page) |
| Algebris Investments | 2026-11-18 | manual (403 to non-browser clients) |
| GAM | 2026-11-18 | live (Workday, adapter run got 429) |
| LGT | 2026-11-18 | live (server-rendered job list, 18 postings) |
| Capital Group | 2026-11-18 | live (Workday, adapter run got 429) |
| Vanguard | 2026-11-18 | manual (JavaScript search, US-only postings) |
| Wellington Management | 2026-11-18 | live (Workday, adapter run got 429) |
| T. Rowe Price | 2026-11-18 | live (Workday international site, adapter run got 429) |
| Franklin Templeton | 2026-11-18 | live (Phenom People, 8 postings) |
| Invesco | 2026-11-18 | live (Workday, adapter run got 429) |
| Janus Henderson | 2026-11-18 | live (SuccessFactors sitemap, 7 postings, 76 pages still to open) |
| Neuberger Berman | 2026-11-18 | manual (429 / unreachable) |
| Nuveen | 2026-11-18 | manual (TIAA Phenom site, widgets API 404) |
| Allianz Global Investors | 2026-11-19 | live (Phenom People on the Allianz group site, six-country filter, 335 postings kept) |
| DWS | 2026-11-19 | live (Workday db/DWSWebsite, 83 roles by curl, adapter run got 429) |
| Robeco | 2026-11-19 | live (Workday, 10 roles, none in scope) |
| Carmignac | 2026-11-19 | manual (JavaScript-only careers page) |
| Comgest | 2026-11-19 | manual (static job-offers page, no feed) |
| Marshall Wace | 2026-11-19 | manual (static join-us pages, no feed) |
| Caxton Associates | 2026-11-19 | live (Workable, 30 roles by curl, adapter run got 429) |
| Rokos Capital Management | 2026-11-19 | manual (static page, email only) |
| BlueCrest Capital | 2026-11-19 | manual (no careers page) |
| Eisler Capital | 2026-11-19 | manual (site unreachable, no feed) |
| ExodusPoint | 2026-11-19 | live (Greenhouse, 2 postings kept) |
| Balyasny Asset Management | 2026-11-19 | manual (Salesforce site needs JavaScript) |
| Verition | 2026-11-19 | live (Greenhouse veritiongroupllc, 1 posting kept) |
| Walleye Capital | 2026-11-19 | live (two Greenhouse boards, full-time and students; US roles only, 0 in scope) |
| Winton | 2026-11-19 | live (Greenhouse, 3 postings kept) |
| Aspect Capital | 2026-11-19 | manual (HiBob widget, JavaScript) |
| Lansdowne Partners | 2026-11-19 | manual (page says no open positions) |
| Egerton Capital | 2026-11-19 | manual (no careers page) |
| TCI Fund Management | 2026-11-19 | manual (no careers page) |
| Elliott Management | 2026-11-19 | manual (no careers page) |
| Raine Group | 2026-11-20 | live (Lever, 1 role, Singapore only, 0 in scope) |
| Qatalyst Partners | 2026-11-20 | manual (mailto addresses only) |
| Livingstone Partners | 2026-11-20 | manual (403 to non-browser clients) |
| GP Bullhound | 2026-11-20 | manual (no vacancy list, Sesame HR / email) |
| Bryan Garnier & Co | 2026-11-20 | manual (site unreachable (502)) |
| Oakley Capital | 2026-11-20 | live (Greenhouse board exists, 0 roles today) |
| IK Partners | 2026-11-20 | manual (403 to non-browser clients) |
| Park Square Capital | 2026-11-20 | manual (403 to non-browser clients) |
| Cerberus Capital Management | 2026-11-20 | manual (403 to non-browser clients) |
| Clayton Dubilier & Rice | 2026-11-20 | manual (no careers page) |
| Eight Roads Ventures | 2026-11-20 | manual (no careers page) |
| Argos Wityu | 2026-11-20 | manual (site unreachable (502)) |
| Vitruvian Partners | 2026-11-20 | manual (no careers page) |
| Cairn Capital | 2026-11-20 | manual (TLS handshake fails) |
| Adams Street Partners | 2026-11-20 | live (Greenhouse, 13 roles, 2 in scope) |
| Investcorp | 2026-11-20 | manual (no vacancy list or ATS link) |
| Cambridge Associates | 2026-11-20 | manual (403 to non-browser clients) |
| Euroclear | 2026-11-20 | manual (403 to non-browser clients, no public ATS) |
| LCH | 2026-11-20 | manual (hires via the LSEG portal, see LSEG entry) |
| Davy | 2026-11-20 | manual (editorial careers pages, no feed) |
| Centerview Partners | 2026-11-20 | already in registry (entry Centerview) |
| BGC Group | 2026-11-20 | already in registry (manual, 403 to non-browser clients) |
| Goodbody | 2026-11-21 | live (SuccessFactors via AIB group RSS, 3 roles, 1 in scope) |
| Sucden Financial | 2026-11-21 | already in registry (entry Sucden, manual) |
| Old Mission Capital | 2026-11-21 | live (Ashby, 39 roles, 4 in scope) |
| Sucafina | 2026-11-21 | manual (no careers page or feed) |
| Viterra | 2026-11-21 | already in registry (merged into Bunge, entry Bunge, manual) |
| Tereos | 2026-11-21 | manual (careers site redirects to WordPress sign-up, no feed) |
| Argus Media | 2026-11-21 | live (Teamtailor jobs.rss, 58 roles, 15 in scope) |
| Kpler | 2026-11-21 | live (Lever, 110 roles, 12 in scope) |
| CMA CGM | 2026-11-21 | manual (403 / 404, no feed) |
| Hapag-Lloyd | 2026-11-21 | manual (403 to non-browser clients) |
| Torm | 2026-11-21 | manual (403 to non-browser clients) |
| Munich Re | 2026-11-21 | live (sitemap, target-city job pages only, 17 in scope) |
| Swiss Re | 2026-11-21 | manual (403 to non-browser clients) |
| Zurich Insurance Group | 2026-11-21 | manual (Incapsula bot challenge) |
| Hannover Re | 2026-11-21 | manual (no careers page found, 404) |
| Willis Towers Watson | 2026-11-21 | manual (JavaScript job search, 429 on main site) |
| Lombard International | 2026-11-21 | manual (site fails TLS verification, expired certificate) |
| KBRA | 2026-11-21 | live (Greenhouse krollbondratingagency, 62 roles, 0 in scope) |
| Davidson Kempner | 2026-11-21 | live (Greenhouse, single evergreen posting) |
| King Street | 2026-11-21 | manual (no careers page) |
| Sculptor Capital | 2026-11-21 | live (Workday wd12, 1 role; adapter run rate-limited 429 tonight) |
| Pharo Management | 2026-11-21 | manual (no careers page) |
| Moelis & Company | 2026-11-22 | already in registry (entry Moelis, Workday) |
| Perella Weinberg Partners | 2026-11-22 | already in registry (entry Perella Weinberg) |
| Hawkpoint Partners | 2026-11-22 | manual (TLS certificate fails) |
| Hoche Partners | 2026-11-22 | manual (no careers page; hoche.com is an unrelated accounting group) |
| Messier Maris & Associés | 2026-11-22 | manual (TLS certificate fails) |
| Degroof Petercam | 2026-11-22 | manual (JavaScript careers page, no feed) |
| Zeus Capital | 2026-11-22 | manual (static careers page, no vacancy list) |
| MCF Corporate Finance | 2026-11-22 | manual (TLS handshake fails) |
| Aream | 2026-11-22 | manual (connection reset) |
| Kartesia | 2026-11-22 | manual (client-rendered open positions, no feed) |
| Muzinich & Co | 2026-11-22 | manual (Workday site answers 429 to every request; retry later) |
| Apera Asset Management | 2026-11-22 | manual (parked domain, no careers page) |
| HarbourVest Partners | 2026-11-22 | already in registry (entry HarbourVest) |
| Wendel | 2026-11-22 | manual (403 to plain clients) |
| Mutares | 2026-11-22 | live (Teamtailor jobs.rss, 24 roles, 4 in scope) |
| Arle Capital | 2026-11-22 | manual (site unreachable through proxy) |
| Phoenix Equity Partners | 2026-11-22 | manual (parked domain, no careers page) |
| Duke Street | 2026-11-22 | manual (no careers page) |
| Hellman & Friedman | 2026-11-22 | manual (403 to plain clients) |
| Stonepeak | 2026-11-22 | manual (no vacancy list or feed) |
| InfraVia Capital Partners | 2026-11-22 | manual (no careers page) |
| Meridiam | 2026-11-22 | live (Recruitee sitemap, 5 pages, 1 in scope) |
| Cboe Global Markets | 2026-11-22 | already in registry (entry Cboe) |
| Winterflood Securities | 2026-11-22 | manual (403, now part of Marex) |
| Hilco Valuation Services | 2026-11-23 | manual (403 to non-browser clients) |
| Ardea Partners | 2026-11-23 | live (Ashby, 3 roles, all New York) |
| Cenkos Securities | 2026-11-23 | already in registry (now part of Cavendish) |
| Singer Capital Markets | 2026-11-23 | manual (403 to non-browser clients) |
| Shore Capital | 2026-11-23 | manual (403 to non-browser clients) |
| finnCap | 2026-11-23 | already in registry (now part of Cavendish) |
| Compass Lexecon | 2026-11-23 | live (Workday on the FTI Consulting tenant, 26 roles, 7 in scope) |
| Brattle Group | 2026-11-23 | manual (403 to non-browser clients) |
| Lexington Partners | 2026-11-23 | manual (no vacancy list) |
| Oak Hill Advisors | 2026-11-23 | manual (403 to non-browser clients) |
| Ontario Teachers' Pension Plan | 2026-11-23 | live (Workday, 34 roles, 0 in scope today) |
| OMERS | 2026-11-23 | live (Phenom People, 49 roles, 0 in scope today) |
| CPP Investments | 2026-11-23 | manual (bot challenge, empty 202 answer) |
| Kester Capital | 2026-11-23 | manual (no careers page) |
| Alcentra | 2026-11-23 | manual (now BSP, no careers page) |
| Clayton Dubilier & Rice | 2026-11-23 | already in registry (manual) |
| Canaccord Genuity | 2026-11-23 | manual (Incapsula bot challenge) |
| SMBC Nikko | 2026-11-23 | already in registry (SMBC Group EMEA, live) |
| Luxembourg Stock Exchange | 2026-11-23 | manual (job cards with no per-job URL) |
| Aquis Exchange | 2026-11-23 | manual (429 to every request) |
| Trayport | 2026-11-23 | live (Workday on the TMX tenant, 7 roles, 1 in scope) |
| Société Générale | 2026-11-23 | already in registry (live) |
| TD Cowen | 2026-11-23 | already in registry (TD Securities, live) |
| Oppenheimer | 2026-11-23 | manual (403 to non-browser clients) |
| Helaba | 2026-11-23 | live (sitemap with JSON-LD, 46 roles, none in target cities) |
| LBBW | 2026-11-23 | live (SuccessFactors sitemap, ~83 roles mostly Stuttgart, 36 kept by scope) |
| DZ Bank | 2026-11-24 | manual (Careers page redirects to dzbank.de, no vacancy list or ATS link) |
| Louis Dreyfus Company | 2026-11-24 | already in registry (entry Louis Dreyfus) |
| Engie Global Markets | 2026-11-24 | already in registry (entry ENGIE Global Energy Management & Sales, manual) |
| Edison | 2026-11-24 | manual (Site fails TLS verification; no careers page reachable) |
| Odfjell | 2026-11-24 | manual (Careers page 404; vacancies on odfjell.easycruit.com, which answers an empty 202) |
| Pacific Basin | 2026-11-24 | manual (Static vacancies page, no ATS link or feed) |
| Aquila Capital | 2026-11-24 | manual (Editorial careers pages, no vacancy list or ATS link) |
| Noble Resources | 2026-11-24 | manual (Site unreachable through the proxy (502)) |
| Mitsui & Co | 2026-11-24 | manual (career.mitsui.com is the Japan new-graduate WordPress site, no EMEA vacancy list) |
| Mitsubishi Corporation International | 2026-11-24 | manual (Site answers 403) |
| Sumitomo Corporation Europe | 2026-11-24 | manual (SuccessFactors XML listing (5 roles) has no job link or location) |
| CSSF | 2026-11-24 | manual (careers.cssf.lu answers errors or drops the connection; vacancies also on Moovijob) |
| FINMA | 2026-11-24 | live (own career centre jobs.finma.ch, 8 roles, 5 in scope) |
| Tudor Investment | 2026-11-24 | manual (Site answers 403) |
| Moore Capital | 2026-11-24 | manual (Domain redirects to a lander page) |
| Graham Capital | 2026-11-24 | manual (Site answers 403) |
| Systematica | 2026-11-24 | live (Pinpoint sitemap, 3 roles, 0 in scope) |
| Cheyne Capital | 2026-11-24 | manual (No careers page found (/careers 404)) |
| CQS | 2026-11-24 | manual (Site answers 403) |
| LMR Partners | 2026-11-24 | manual (Static careers page, no vacancy list) |
| Garda Capital | 2026-11-24 | manual (Domain redirects to a lander page) |
| Symmetry Investments | 2026-11-24 | manual (No careers page or vacancy list found) |
| EY-Parthenon | 2026-11-25 | already in registry (EY, one global careers.ey.com entry, currently inactive) |
| Hawthorn Advisors | 2026-11-25 | manual (PR firm; vacancies on Breathe HR pages with no parseable data) |
| Ankura | 2026-11-25 | manual (Workday board found, API answered 429 to every run; config in notes) |
| Berkeley Research Group | 2026-11-25 | live (Workday, 131 roles, 18 in scope) |
| EY Luxembourg | 2026-11-25 | already in registry (EY, one global careers.ey.com entry, currently inactive) |
| EY Italia | 2026-11-25 | already in registry (EY, one global careers.ey.com entry, currently inactive) |
| EY Switzerland | 2026-11-25 | already in registry (EY, one global careers.ey.com entry, currently inactive) |
| Deloitte Switzerland | 2026-11-25 | manual (global Avature portal, no Swiss feed) |
| Deloitte France | 2026-11-25 | manual (global Avature portal, no French feed) |
| KPMG Switzerland | 2026-11-25 | manual (JavaScript app jobs.kpmg.ch, no sitemap) |
| KPMG France | 2026-11-25 | manual (recruitment site not reachable) |
| Foresight Group | 2026-11-25 | manual (careers page is an email address only) |
| Gresham House | 2026-11-25 | manual (site answers 403) |
| Beechbrook Capital | 2026-11-25 | manual (no careers page) |
| Barings | 2026-11-25 | manual (Workday board found, API answered 429 to every run; config in notes) |
| Benefit Street Partners | 2026-11-25 | manual (no careers page) |
| Eiffel Investment Group | 2026-11-25 | manual (JavaScript single-page app) |
| Siparex | 2026-11-25 | manual (vacancies on Welcome to the Jungle, JavaScript) |
| Andera Partners | 2026-11-25 | manual (no careers page) |
| Qualium Investissement | 2026-11-25 | manual (REST API blocked, no vacancy list) |
| Capzanine | 2026-11-25 | manual (site unreachable) |
| Naxicap Partners | 2026-11-25 | manual (no careers page, REST API restricted) |
| DeA Capital Alternative Funds | 2026-11-25 | manual (site unreachable) |
| Capvis Equity Partners | 2026-11-25 | manual (careers by email only) |
| Luxempart | 2026-11-26 | manual (no vacancy list, spontaneous applications only) |
| Arbuthnot Latham | 2026-11-26 | manual (vacancy list filled by script, no feed) |
| Borsa Italiana | 2026-11-26 | already in registry (Euronext group; hires via the Euronext entry) |
| Norden | 2026-11-26 | manual (open-positions page without ATS link or feed) |
| BW Group | 2026-11-26 | manual (site answers 522 tonight; retry) |
| Stena Bulk | 2026-11-26 | live (Teamtailor jobs.rss, group-wide talent pools only) |
| Teekay | 2026-11-26 | live (Oracle HCM REST API, 4 roles, 0 in scope) |
| Naturgy | 2026-11-26 | manual (bot-challenge redirect) |
| Fortum | 2026-11-26 | manual (406 to plain clients, careers subdomain 502) |
| Single Resolution Board | 2026-11-26 | manual (Ajax vacancy view, no feed) |
| EIOPA | 2026-11-26 | manual (no vacancy list or feed) |
| Financial Conduct Authority | 2026-11-26 | manual (Workday found, API 429 tonight; retry) |
| Autorité des marchés financiers | 2026-11-26 | manual (careers pages 404) |
| Consob | 2026-11-26 | manual (bot-challenge redirect) |
| IVASS | 2026-11-26 | manual (careers pages 404) |
| Banque centrale du Luxembourg | 2026-11-26 | manual (no careers page reachable) |
| Hudson River Trading | 2026-11-26 | manual (site 403, Greenhouse token not public) |
| XTX Markets | 2026-11-26 | live (Greenhouse, 7 roles, 0 in scope) |
| Five Rings | 2026-11-26 | live (Greenhouse, 22 roles, 2 in scope) |
| Headlands Technologies | 2026-11-26 | live (Greenhouse, 8 roles, 0 in scope) |
| Da Vinci Derivatives | 2026-11-26 | manual (Greenhouse form plugin, no public board token) |
| Gimv | 2026-11-27 | manual (spontaneous applications only, no vacancy list) |
| Mid Europa Partners | 2026-11-27 | manual (recruitment page without vacancy list) |
| Tages Group | 2026-11-27 | manual (no careers page; site moved to 21tages.eu) |
| Azulis Capital | 2026-11-27 | manual (site 502; retry later) |
| Mérieux Equity Partners | 2026-11-27 | manual (site 502; retry later) |
| Bregal Sagemount | 2026-11-27 | manual (TLS hostname mismatch) |
| Graphite Capital | 2026-11-27 | manual (no vacancy list) |
| Fortress Investment Group | 2026-11-27 | live (Workday wd503, 11 postings, 0 in scope) |
| Wintermute | 2026-11-27 | manual (Next.js careers page, no ATS link or feed) |
| Flowdesk | 2026-11-27 | live (Greenhouse, 10 postings, 0 in scope) |
| B2C2 | 2026-11-27 | live (Greenhouse, 5 postings, 1 in scope) |
| Cumberland DRW | 2026-11-27 | manual (listings rendered by script on drw.com, no feed) |
| Mako Trading | 2026-11-27 | already in registry (entry Mako, Greenhouse) |
| MTS | 2026-11-27 | already in registry (part of Euronext, entry Euronext) |
| Monte Titoli | 2026-11-27 | already in registry (Euronext Securities Milan, entry Euronext) |
| Pareto Securities | 2026-11-27 | live (Teamtailor RSS, 6 postings, 5 in scope; mostly open applications) |
| Redburn | 2026-11-27 | manual (Rothschild & Co site answers 403) |
| KBL | 2026-11-27 | manual (TLS hostname mismatch) |
| Cassa Depositi e Prestiti | 2026-11-27 | manual (Radware bot challenge, same as CDP Equity) |
| Concord Energy | 2026-11-27 | manual (careers page says no postings, no feed) |
| Bunker Holding | 2026-11-27 | manual (HR contact only, no vacancy list) |
| Monjasa | 2026-11-27 | manual (403 to plain clients) |
| Nyrstar | 2026-11-27 | live (SuccessFactors sitemap, 15 postings, 11 in scope) |
| Umicore | 2026-11-28 | live (SuccessFactors sitemap, ~215 pages, Brussels and target cities opened, 20 in scope) |
| Neste | 2026-11-28 | live (SuccessFactors sitemap, ~30 pages, 5 in scope) |
| Orsted | 2026-11-28 | already in registry (entry Ørsted, manual) |
| Sorgenia | 2026-11-28 | manual (careers path 404, no job feed) |
| Ebury | 2026-11-28 | live (Greenhouse, 16 in scope) |
| Equiniti | 2026-11-28 | manual (careers pages 404, careers host resets connection) |
| Arrow Global | 2026-11-28 | live (Pinpoint sitemap, 2 in scope) |
| Maven Securities | 2026-11-28 | manual (site answers 502 through the proxy) |
| G-Research | 2026-11-28 | live (WordPress vacancies sitemap with JSON-LD, 80 roles, 6 in scope) |
| Two Sigma | 2026-11-28 | manual (403 to non-browser clients) |
| D. E. Shaw | 2026-11-28 | live (own careers listing, ~110 job pages, 21 in scope, 49 pages still to open) |
| Arrowstreet Capital | 2026-11-28 | manual (403 to non-browser clients) |
| Ruffer | 2026-11-28 | manual (no careers page or ATS found) |
| Rathbones | 2026-11-28 | manual (static careers page, no feed) |
| Liontrust | 2026-11-28 | manual (no careers page found) |
| Polar Capital | 2026-11-28 | manual (no vacancy list or ATS found) |
| Ninety One | 2026-11-28 | manual (403 to non-browser clients) |
| Federated Hermes | 2026-11-28 | manual (bare legacy careers page, no feed) |
| Columbia Threadneedle | 2026-11-28 | manual (Ameriprise Workday found, API 429 tonight; config in notes) |
| Candriam | 2026-11-28 | live (own recruitment site list, 10 roles, 0 in scope) |
| Swiss Life Asset Managers | 2026-11-28 | manual (403 to non-browser clients) |
| Huron | 2026-11-29 | manual (Workday found (huron / wd1 / huroncareers), API 429 on every attempt) |
| Bain Capital Credit | 2026-11-29 | already in registry (Bain Capital) |
| Blackstone Credit | 2026-11-29 | already in registry (Blackstone) |
| Crescent Capital | 2026-11-29 | manual (Dayforce candidate portal, JavaScript only) |
| Kennedy Lewis | 2026-11-29 | manual (no careers page found (404)) |
| Copenhagen Infrastructure Partners | 2026-11-29 | manual (Workday found (cip / wd103 / CIP_Careers), API 429) |
| Global Infrastructure Partners | 2026-11-29 | manual (403 to non-browser clients) |
| DIF Capital Partners | 2026-11-29 | manual (empty JavaScript shell, no careers page) |
| Macquarie Asset Management | 2026-11-29 | already in registry (Macquarie Group) |
| Schroders Capital | 2026-11-29 | already in registry (Schroders) |
| Crédit Agricole CIB | 2026-11-29 | already in registry (entry Crédit Agricole CIB) |
| Deutsche Börse | 2026-11-29 | already in registry (entry Eurex / Deutsche Börse) |
| Baltic Exchange | 2026-11-29 | manual (Cloudflare challenge page) |
| AJ Bell | 2026-11-29 | live (smartrecruiters AJBell1, 29 roles, 4 in scope) |
| Freetrade | 2026-11-29 | live (Ashby, 6 roles, 0 in scope) |
| Bayerische Landesbank | 2026-11-29 | manual (careers paths 404, no ATS link) |
| NIBC | 2026-11-29 | manual (Workday found (nibcatwork / wd3 / External), API 429) |
| Wood Mackenzie | 2026-11-29 | manual (Workday found (woodmac / wd3 / woodmaccareers), API 429) |
| Fastmarkets | 2026-11-29 | live (SmartRecruiters, 31 roles, 1 in scope) |
| Energy Aspects | 2026-11-29 | manual (403 to non-browser clients) |
| Rystad Energy | 2026-11-29 | live (Workable, 7 roles, 0 in scope) |
| Orlen | 2026-11-29 | manual (static careers pages, no ATS or feed) |
| MOL Group | 2026-11-29 | manual (careers host resets the connection) |
| Stolt-Nielsen | 2026-11-29 | manual (Cloudflare 403) |
| Navig8 | 2026-11-29 | live (Workable, 3 roles, 0 in scope) |
| Coface | 2026-11-29 | live (SmartRecruiters, 225 roles, 40 in scope) |
| Clairfield International | 2026-11-30 | manual (join.com JavaScript app, no feed) |
| Carnegie Investment Bank | 2026-11-30 | manual (SuccessFactors portal, sitemap empty today; switch to sitemap when it lists jobs) |
| Cambridge Corporate Finance | 2026-11-30 | manual (site unreachable, 502) |
| Mubadala Capital | 2026-11-30 | manual (no careers page) |
| Verdane | 2026-11-30 | manual (403 to non-browser clients) |
| Alvarium | 2026-11-30 | manual (site fails TLS handshake from plain clients) |
| Abénex | 2026-11-30 | manual (no careers page) |
| Palamon Capital Partners | 2026-11-30 | manual (no careers page) |
| Union Bancaire Privée | 2026-11-30 | live (Oracle HCM REST API, 22 in scope) |
| Bank J. Safra Sarasin | 2026-11-30 | manual (no careers link, paths answer 404) |
| Syz Group | 2026-11-30 | already in registry (Bank Syz, manual) |
| Reyl & Cie | 2026-11-30 | manual (now Intesa Sanpaolo Wealth Management, no careers page) |
| Cornèr Banca | 2026-11-30 | live (Recruitee sitemap, 12 in scope) |
| Banque Heritage | 2026-11-30 | manual (self-signed TLS certificate) |
| Aurora Energy Research | 2026-11-30 | manual (SuccessFactors application page, no public feed) |
| MKS PAMP | 2026-11-30 | manual (site unreachable, 502) |
| Metalor | 2026-11-30 | manual (jobs only on jobup.ch, no feed) |
| Antofagasta | 2026-11-30 | manual (static careers pages, no feed) |
| Poten & Partners | 2026-11-30 | manual (no careers page) |
| Eramet | 2026-11-30 | live (SuccessFactors sitemap, Paris pages only; 1 in scope) |
| Atradius | 2026-11-30 | manual (JavaScript vacancies app, no feed) |
| Allianz Trade | 2026-12-01 | manual (jobs sit on the Allianz group Phenom site already scanned via Allianz Global Investors) |
| QBE | 2026-12-01 | manual (403 to non-browser clients) |
| Markel | 2026-12-01 | live (Workday markelcorp/GlobalCareers; ~120 roles worldwide) |
| Canopius | 2026-12-01 | live (Oracle HCM REST API) |
| Chaucer | 2026-12-01 | manual (no careers page, jobs host fails TLS) |
| PartnerRe | 2026-12-01 | live (SuccessFactors sitemap, target-city pages only; 7 in scope) |
| RenaissanceRe | 2026-12-01 | manual (403 to non-browser clients) |
| Chubb | 2026-12-01 | live (Oracle HCM REST API CX_2001; 26 in scope) |
| AXA XL | 2026-12-01 | manual (shared AXA group Jibe site, axaxl.com careers 404) |
| Baloise | 2026-12-01 | manual (Avature portal, baloise.com answers 406) |
| Poste Italiane | 2026-12-01 | manual (Oracle HCM portal with broken TLS certificate) |
| Nexi | 2026-12-01 | manual (careers page 404 / portal 502) |
| Odey | 2026-12-01 | manual (no careers page) |
| Third Point | 2026-12-01 | manual (no vacancies list, email only) |
| Magnetar Capital | 2026-12-01 | live (Greenhouse; 2 in scope) |
| Anchorage Capital | 2026-12-01 | manual (no careers page) |
| Hudson Bay Capital | 2026-12-01 | manual (no vacancies list, email only) |
| Sona Asset Management | 2026-12-01 | manual (site answers 502) |
| Quilter | 2026-12-01 | manual (403 to non-browser clients) |
| Hargreaves Lansdown | 2026-12-01 | live (Workday HargreavesLansdown; board empty today) |
| Millennium Management | 2026-12-01 | already in registry (as Millennium, manual: Eightfold) |
| Greenhill | 2026-12-02 | already in registry (greenhill.com redirects to Mizuho; entry Mizuho EMEA) |
| Vermilion Partners | 2026-12-02 | manual (parked JavaScript redirect page, no careers page) |
| Arcano | 2026-12-02 | manual (site resets plain HTTP clients) |
| Leonardo & Co | 2026-12-02 | manual (absorbed by Houlihan Lokey, no careers site of its own) |
| Sofina | 2026-12-02 | manual (editorial careers page, no vacancy list) |
| Napier Park | 2026-12-02 | manual (site 502 through the proxy) |
| CDPQ | 2026-12-02 | live (Workday cdpq wd10, 26 roles, 0 in scope) |
| GIC | 2026-12-02 | live (SuccessFactors RSS feed, 4 in scope) |
| BGC Partners | 2026-12-02 | already in registry (entry BGC Group) |
| Cenkos Securities | 2026-12-02 | already in registry (merged into Cavendish; entry Cavendish) |
| Numis | 2026-12-02 | already in registry (hires on the Deutsche Bank portal, entry Deutsche Numis / Deutsche Bank) |
| Eurex | 2026-12-02 | already in registry (entry Eurex / Deutsche Börse) |
| Baader Bank | 2026-12-02 | live (server-rendered career links, 3 in scope) |
| Virtu Financial | 2026-12-02 | already in registry |
| Hong Kong Exchanges and Clearing | 2026-12-02 | manual (editorial careers section, vacancy portal 502) |
| Engelhart CTP | 2026-12-02 | already in registry (entry Engelhart Commodities Trading Partners) |
| Olam | 2026-12-02 | already in registry (entry Olam Agri) |
| ECOM Agroindustrial | 2026-12-02 | live (Teamtailor RSS, 33 in scope) |
| Vopak | 2026-12-02 | live (Teamtailor RSS, 15 in scope) |
| Engie | 2026-12-02 | already in registry (entry ENGIE Global Energy Management & Sales) |
| OMV | 2026-12-02 | already in registry (entry OMV Trading) |
| Harbour Energy | 2026-12-02 | live (SuccessFactors sitemap, target-city pages, 2 in scope) |
| Ineos | 2026-12-02 | live (own sitemap, 4 in scope) |
| Fitch Ratings | 2026-12-02 | already in registry |
| Scope Ratings | 2026-12-02 | already in registry |
| European Stability Mechanism | 2026-12-02 | live (Oracle HCM REST API, 2 in scope) |
| SCOR | 2026-12-02 | live (Oracle HCM REST API, 174 roles, 19 in scope) |
| Aviva | 2026-12-02 | manual (careers site 403 to plain clients) |
| NN Group | 2026-12-02 | manual (JavaScript vacancy search, no feed) |
| Ageas | 2026-12-02 | manual (403 to non-browser clients) |
| Lancashire | 2026-12-02 | manual (JavaScript shell careers page, no vacancy list) |
| Aspen Insurance | 2026-12-02 | manual (acquired by Sompo; site 403 / 502) |
| Altium Capital | 2026-12-03 | manual (site resets plain HTTP connections) |
| Quayle Munro | 2026-12-03 | manual (absorbed by Houlihan Lokey, no careers page) |
| IMAP | 2026-12-03 | manual (careers page 404, no vacancy list) |
| Hanover Partners | 2026-12-03 | manual (no careers page) |
| Ricerca Finanziaria | 2026-12-03 | manual (site resets plain HTTP connections) |
| Sodali & Co | 2026-12-03 | manual (roles only as LinkedIn links) |
| Keensight Capital | 2026-12-03 | manual (no careers page) |
| Chenavari Investment Managers | 2026-12-03 | manual (application form only, no vacancy list) |
| M&G Investments | 2026-12-03 | already in registry (as M&G) |
| MetLife Investment Management | 2026-12-03 | manual (403 / 502 to plain clients) |
| AllianceBernstein | 2026-12-03 | manual (Workday behind a Cloudflare 429 challenge; retry later) |
| Allfunds | 2026-12-03 | manual (Workday behind a Cloudflare 429 challenge; retry later) |
| Oanda | 2026-12-03 | live (Workday, 32 roles, 5 in scope) |
| Admiral Markets | 2026-12-03 | manual (403 to plain clients) |
| ADM Investor Services | 2026-12-03 | manual (no careers page reachable) |
| Mako Group | 2026-12-03 | already in registry (as Mako) |
| Gibson Shipbrokers | 2026-12-03 | manual (site does not answer plain clients) |
| CMB.TECH | 2026-12-03 | manual (server-rendered vacancies but 520 to the adapter's User-Agent; Recruitee has ~3 roles) |
| Enel Trade | 2026-12-03 | already in registry (as ENEL) |
| Tamoil | 2026-12-03 | manual (no careers page) |
| Oiltanking | 2026-12-03 | manual (one-page site, no careers section) |
| Marubeni | 2026-12-03 | manual (403 to plain clients) |
| Itochu | 2026-12-03 | manual (Japanese new-graduate pages only, no vacancy feed) |
| Toyota Tsusho | 2026-12-04 | manual (no careers or vacancy page on the English site (/english/careers and /english/recruit answer 404)) |
| Touton | 2026-12-04 | manual (careers page is a text block with an application button) |
| Barry Callebaut | 2026-12-04 | manual (barry-callebaut.com answers 403 to plain clients) |
| Arch Capital | 2026-12-04 | manual (workday site archgroup.wd1.myworkdayjobs.com/careers found on the careers page, but the CXS API answers 429 (Cloudflare challenge) to plain clients) |
| Convex | 2026-12-04 | manual (pinpoint board (convexin.pinpointhq.com, /postings.json answers) but no Pinpoint adapter and no second employer on it) |
| Fidelis | 2026-12-04 | live (WordPress careers page, 3 roles, 3 in scope) |
| FTSE Russell | 2026-12-04 | already in registry (hires via the LSEG careers portal, entry LSEG) |
| CreditSights | 2026-12-04 | manual (creditsights.com has no careers page (404)) |
| Edmond de Rothschild | 2026-12-04 | manual (careers page links to a JobTeaser company page (JavaScript, no feed)) |
| Bordier | 2026-12-04 | manual (no careers link on the homepage or /en/careers (404)) |
| Marathon Asset Management | 2026-12-04 | live (iCIMS behind a server-rendered listing, 14 roles, 0 in scope) |
| Lazard Asset Management | 2026-12-04 | already in registry (hires via the Lazard portal, entry Lazard) |
| Royal London Asset Management | 2026-12-04 | live (SuccessFactors sitemap of Royal London Group, 36 roles, 9 in scope) |
| Insight Investment | 2026-12-04 | manual (no careers page on insightinvestment.com (/careers answers 404)) |
| Newton Investment Management | 2026-12-04 | already in registry (hires via the BNY portal, entry BNY) |
| Mondrian Investment Partners | 2026-12-04 | manual (careers and graduate programme pages are static text with no vacancy list or ATS link) |
| Brooks Macdonald | 2026-12-04 | manual (brooksmacdonald.com answers 403 to plain clients) |
| Kempen | 2026-12-04 | manual (next.js careers site) |
| Pictet Asset Management | 2026-12-04 | already in registry (hires via the Pictet portal, entry Pictet) |
| Fundsmith | 2026-12-04 | manual (no careers page or vacancy list on the site) |
| Bridgewater Associates | 2026-12-04 | manual (job openings list is client rendered) |
| Dimensional Fund Advisors | 2026-12-04 | live (Ashby, 13 roles, 0 in scope) |
| Impax Asset Management | 2026-12-04 | manual (hiBob careers site) |
| Artemis Investment Management | 2026-12-04 | manual (careers page is text only, no vacancy list or ATS link found) |
| Cairn Corporate Finance | 2026-12-05 | manual (no careers page, /careers answers 404) |
| Carlsquare | 2026-12-05 | manual (Personio XML feed works but no adapter, German offices only) |
| Marlin & Associates | 2026-12-05 | manual (site resets the connection) |
| Gleacher Shacklock | 2026-12-05 | manual (site fails TLS verification) |
| HIG Capital | 2026-12-05 | manual (no careers page) |
| Lone Star Funds | 2026-12-05 | manual (no careers page) |
| Castlelake | 2026-12-05 | manual (spontaneous-CV form only) |
| Carlyle AlpInvest | 2026-12-05 | already in registry (hires on The Carlyle Group Workday portal) |
| MV Credit | 2026-12-05 | manual (redirects to clearlake.com/credit, 403) |
| Equistone Partners Europe | 2026-12-05 | manual (no careers link) |
| Partners Capital | 2026-12-05 | manual (site 502 through the proxy; retry later) |
| Palatine Private Equity | 2026-12-05 | manual (site 502 through the proxy; retry later) |
| Sumitomo Mitsui Trust Bank | 2026-12-05 | manual (Japanese graduate recruiting pages only) |
| Rothschild & Co Wealth Management | 2026-12-05 | already in registry (entry Rothschild & Co) |
| AlphaValue | 2026-12-05 | manual (no careers section) |
| Oriel Securities | 2026-12-05 | manual (site 502 through the proxy; retry later) |
| Phibro | 2026-12-05 | manual (no careers page) |
| Orion Commodities | 2026-12-05 | manual (no careers page) |
| Pavilion Energy | 2026-12-05 | manual (acquired by Shell, no careers page of its own) |
| Aegean Marine Petroleum | 2026-12-05 | manual (403 to non-browser clients) |
| Neumann Kaffee Gruppe | 2026-12-05 | live (Workday nkg / wd103 / nkg, 10 postings, 10 kept) |
| Volcafe | 2026-12-05 | already in registry (careers page links to ED&F Man job pages, entry ED&F Man) |
| ArcelorMittal | 2026-12-05 | live (Oracle HCM REST API, ~790 postings worldwide, 161 kept, mostly industrial roles) |
| Tata Steel Europe | 2026-12-06 | manual (tatasteeleurope.com fails TLS, tatasteelnederland.com 403) |
| Axioma | 2026-12-06 | manual (site 502 through the proxy; retry later) |
| Clearwater Analytics | 2026-12-06 | manual (careers page has no job list or ATS link) |
| Murex | 2026-12-06 | live (Workday murex / wd3 / MurexCareerPage1, 22 kept) |
| Numerix | 2026-12-06 | live (Greenhouse, 10 postings, 1 kept) |
| Aegon Asset Management | 2026-12-06 | manual (careers page 404, no ATS link) |
| Troy Asset Management | 2026-12-06 | manual (no careers section) |
| Mirova | 2026-12-06 | manual (careers page 404, no ATS link) |
| Sand Grove Capital | 2026-12-06 | manual (Wix site, no careers page) |
| Lindsell Train | 2026-12-06 | manual (no careers page) |
| JO Hambro Capital Management | 2026-12-06 | manual (connection reset for plain clients) |
| Waverton Investment Management | 2026-12-06 | manual (part of W1M; careers page has no job list) |
| Coutts | 2026-12-06 | manual (jobs.coutts.com answers 403) |
| Capital Fund Management | 2026-12-06 | live (SuccessFactors sitemap jobs.cfm.com, 24 job pages, 5 kept) |
| AXA Investment Managers | 2026-11-18 | already in registry (now BNP Paribas Asset Management, entry BNP Paribas) |
| Arrowgrass Capital | 2026-12-06 | manual (expired TLS certificate) |
| Quoniam | 2026-12-06 | manual (Umantis portal, Frankfurt only, no public feed) |
| GAM Investments | 2026-12-06 | already in registry (entry GAM) |
| Eurizon | 2026-12-06 | manual (careers page has no ATS or feed) |
| Anima Holding | 2026-12-06 | already in registry (entry Anima SGR) |
| Ashmore Group | 2026-12-06 | manual (static careers page, no job list) |
| Premier Miton | 2026-12-06 | manual (careers page 404, no job list) |
| Nomura Asset Management | 2026-12-06 | manual (Japan-based site, no careers link or feed) |
| Clearsight Advisers | 2026-12-07 | manual (site answers 502 through the proxy) |
| Eastdil Secured | 2026-12-07 | manual (static careers page, no job list) |
| Savills | 2026-12-07 | live (Teamtailor RSS, 25 postings) |
| Knight Frank | 2026-12-07 | live (Workday, 29 postings) |
| Cushman & Wakefield | 2026-12-07 | manual (own site, ~6,600 sitemap URLs without location) |
| CBRE | 2026-12-07 | manual (Avature portal, empty 202 bot challenge) |
| JLL | 2026-12-07 | live (Workday, 236 postings) |
| Infracapital | 2026-12-07 | already in registry (hires on the M&G Workday portal, entry M&G) |
| Dalmore Capital | 2026-12-07 | manual (no careers page) |
| Arjun Infrastructure Partners | 2026-12-07 | manual (403 to non-browser clients) |
| Synova Capital | 2026-12-07 | manual (empty shell, no careers page) |
| Penta Capital | 2026-12-07 | manual (no careers page) |
| Handelsbanken | 2026-12-07 | manual (client-rendered vacancies page, no feed) |
| Landesbank Baden-Württemberg | 2026-12-07 | already in registry (entry LBBW) |
| Belfius | 2026-12-07 | manual (SuccessFactors portal, Belgium only) |
| Portzamparc | 2026-12-07 | already in registry (BNP Paribas Portzamparc, entry BNP Paribas) |
| Aurel BGC | 2026-12-07 | manual (403 to non-browser clients) |
| Louis Capital Markets | 2026-12-07 | manual (site answers 502 through the proxy) |
| Gerald Metals | 2026-12-07 | already in registry (now Gerald Group, entry Gerald Group) |
| Klesch Group | 2026-12-07 | manual (no careers page) |
| Petrogas | 2026-12-07 | manual (expired TLS certificate) |
| Euronav | 2026-12-07 | manual (now CMB.TECH, spontaneous-application form only) |
| Verbund | 2026-12-07 | manual (careers URLs 404 / 502) |
| Kuwait Petroleum International | 2026-12-07 | manual (no job list or ATS link) |
| Noble Group | 2026-12-08 | manual (wound down, no careers page) |
| Sustainalytics | 2026-12-08 | live (Workday on the Morningstar site, 150 postings, 2 in scope) |
| Prudential Regulation Authority | 2026-12-08 | live (Oracle HCM on the Bank of England site, 18 postings, 0 in scope) |
| SWIFT | 2026-12-08 | manual (403 / 502, no feed) |
| Visa Europe | 2026-12-08 | manual (403 and connection reset, Workday guesses 404) |
| Mastercard | 2026-12-08 | live (Workday, 479 postings, 3 in scope) |
| Gallagher | 2026-12-08 | live (iCIMS/Jibe API, ~1,160 postings, 217 in scope) |
| UBS Asset Management | 2026-12-08 | already in registry (hires on the UBS portal, entry UBS) |
| DNCA Finance | 2026-12-08 | manual (static careers page, no feed) |
| La Française | 2026-12-08 | manual (TLS hostname mismatch) |
| Moneta Asset Management | 2026-12-08 | manual (connection reset, no careers page) |
| Fideuram Asset Management | 2026-12-08 | manual (502, no vacancy list) |
| Stenham | 2026-12-08 | manual (no careers section) |
| Rahn+Bodmer | 2026-12-08 | manual (rexx portal filled by JavaScript, no feed) |
| Winton Group | 2026-12-08 | already in registry (entry Winton, Greenhouse) |
| Gonet | 2026-12-08 | manual (TLS verification fails) |
| Union Investment | 2026-12-08 | manual (careers 404 / 502, Frankfurt anyway) |
| Brewin Dolphin | 2026-12-08 | already in registry (now RBC Wealth Management UK, hires on jobs.rbc.com, entry RBC) |
| Sarasin & Partners | 2026-12-08 | manual (static join-us page, no feed) |
| Sycomore Asset Management | 2026-12-08 | live (SmartRecruiters, 2 postings, 1 in scope) |
| Epsilon SGR | 2026-12-08 | manual (redirects to Eurizon, no job list) |
| Alken Asset Management | 2026-12-08 | manual (no careers page) |
| Banor SIM | 2026-12-08 | manual (site 502) |
| Quantuma | 2026-12-09 | live (Teamtailor RSS feed via sitemap adapter, 11 postings kept) |
| Cerved Rating Agency | 2026-12-09 | live (Workday cerved/Cerved, 4 in scope; Workday rate-limits with 429) |
| Trinity Corporate Finance | 2026-12-09 | manual (parked domain / site 502) |
| Sabre Capital | 2026-12-09 | manual (site 502, no careers page found) |
| Hampleton Partners | 2026-12-09 | manual (static careers page, Frankfurt internship by email) |
| Gambit Corporate Finance | 2026-12-09 | manual (site 502) |
| Harwood Capital | 2026-12-09 | manual (static site, no careers page) |
| BC Partners | 2026-12-09 | manual (no careers page, redirects to homepage) |
| Lyceum Capital | 2026-12-09 | manual (JavaScript shell site) |
| Centerbridge Partners | 2026-12-09 | manual (Open Roles block rendered by JavaScript) |
| Sagard | 2026-12-09 | manual (static careers pages; Portage Greenhouse board 404) |
| Equiduct | 2026-12-09 | manual (single plain vacancy page, no feed; reader returned 0 postings) |
| Taurus Petroleum | 2026-12-09 | manual (site 502) |
| Sinochem | 2026-12-09 | manual (403 to non-browser clients) |
| Cosco Shipping Trading | 2026-12-09 | manual (site 502) |
| Egan-Jones | 2026-12-09 | manual (JavaScript single-page app, no feed) |
| Creditreform Rating | 2026-12-09 | manual (401 to non-browser clients) |
| Banco de España | 2026-12-09 | manual (static convocatorias pages, Spain only) |
| AMF | 2026-12-09 | manual (recruitment page down for maintenance, no ATS) |
| Arca Fondi SGR | 2026-12-09 | manual (Salesforce community shell, no careers link) |
| Close Brothers Corporate Finance | 2026-12-09 | already in registry (entry Close Brothers, manual) |
| Montagu Private Equity | 2026-12-09 | already in registry (entry Montagu, manual) |
| Pollen Street Capital | 2026-12-09 | already in registry (entry Pollen Street, manual) |
| Brookfield Asset Management | 2026-12-09 | already in registry (entry Brookfield, live on Workday) |
| Blue Owl Capital | 2026-12-09 | already in registry (entry Blue Owl, manual) |
| Pantheon Ventures | 2026-12-09 | already in registry (entry Pantheon, live on Greenhouse) |
| IMC Trading | 2026-12-09 | already in registry (entry IMC, live on Greenhouse) |
| Cantor Fitzgerald Europe | 2026-12-09 | already in registry (entry Cantor Fitzgerald, manual) |
| Investec Capital | 2026-12-09 | already in registry (entry Investec, manual) |
| SIX Digital Exchange | 2026-12-09 | already in registry (hires on the SIX Group portal, entry SIX Group) |
| Tradeweb Markets | 2026-12-09 | already in registry (entry Tradeweb, manual) |
| Centrica Energy | 2026-12-09 | already in registry (entry Centrica, live on Workday) |
| Moody's Investors Service | 2026-12-09 | already in registry (entry Moody's, live) |
| European Securities and Markets Authority | 2026-12-09 | already in registry (entry ESMA, manual) |
| Dowgate Capital | 2026-12-10 | manual (Five-page WordPress site, no careers or vacancies page) |
| Allenby Capital | 2026-12-10 | manual (Three-page site, no careers page) |
| Rothschild Martin Maurel | 2026-12-10 | manual (Hires on the Rothschild & Co careers site, which answers 403 (Cloudflare challenge) to plain HTTP) |
| Ambrosetti | 2026-12-10 | manual (Static job-opportunities page with no vacancy list or ATS; login-only application flow) |
| Churchill Asset Management | 2026-12-10 | manual (Five-page WordPress site, no careers page (roles sit on the Nuveen portal)) |
| Chequers Capital | 2026-12-10 | manual (Static site, no careers page) |
| Vision Capital | 2026-12-10 | manual (visioncapital.com answers 410 Gone) |
| Gilde Buy Out Partners | 2026-12-10 | manual (Rebranded Rivean Capital; five-page site with no careers page) |
| Omnes Capital | 2026-12-10 | manual (Careers page only links to the firm's LinkedIn jobs page (not scraped)) |
| Weinberg Capital Partners | 2026-12-10 | manual (Static site, no careers page) |
| Montefiore Investment | 2026-12-10 | manual (Static Talents page with an application form, no vacancy list) |
| Seven2 | 2026-12-10 | manual (Static Talents section, no vacancy list or ATS) |
| Latour Capital | 2026-12-10 | manual (Site did not answer; search found no careers page) |
| Turquoise Global Holdings | 2026-12-10 | manual (Part of LSEG (LSEG Workday entry already live); turquoise.plus did not answer) |
| Baymarkets | 2026-12-10 | manual (Four-page press-release site, no careers page) |
| Spectron | 2026-12-10 | manual (Small static site, no careers page or ATS link) |
| Leonteq | 2026-12-10 | manual (Open-positions page is a 4 KB JavaScript shell with no feed) |
| Banca Finnat | 2026-12-10 | manual (Recruitment desk is a CV upload form, no vacancy list) |
| Petraco | 2026-12-10 | manual (114-byte JavaScript shell, no careers page reachable) |
| Aurelius | 2026-12-10 | live (Workday, 18 postings, 1 in scope) |
| Ocean Network Express | 2026-12-11 | manual (careers page has no ATS link or job list; careers subdomain 502) |
| Sucres et Denrées | 2026-12-11 | already in registry (Sucden, entry Sucden) |
| Argor-Heraeus | 2026-12-11 | manual (site resets plain HTTP clients) |
| Valcambi | 2026-12-11 | manual (careers page answers 403 to plain clients) |
| Metinvest | 2026-12-11 | manual (editorial careers page, no vacancy list; main site resets connection) |
| ARC Ratings | 2026-12-11 | manual (generic join-us page, no vacancy list) |
| Prometeia | 2026-12-11 | manual (Angular single-page app, no feed) |
| Autorité de contrôle prudentiel et de résolution | 2026-12-11 | already in registry (part of Banque de France, entry Banque de France) |
| Ostrum Asset Management | 2026-12-11 | manual (BPCE group JavaScript portal, no feed) |
| Tobam | 2026-12-11 | manual (static careers page, no job list) |
| Ofi Invest | 2026-12-11 | live (own server-rendered job board, 14 roles, 2 in scope) |
| Groupama Asset Management | 2026-12-11 | manual (static offers linking to JavaScript Groupama Gan Recrute portal) |
| Montpensier Finance | 2026-12-11 | manual (site fails TLS, no careers page on Montpensier Arbevel) |
| Ellipsis Asset Management | 2026-12-11 | manual (one-page site, no careers page) |
| Sloane Robinson | 2026-12-11 | manual (one-page site, no careers page) |
| Crabel Capital | 2026-12-11 | manual (talent-community form only, no open positions) |
| Cubist Systematic Strategies | 2026-12-11 | already in registry (hires via Point72, entry Point72) |
| Mediolanum | 2026-12-11 | already in registry (entry Banca Mediolanum) |
| Nordea Asset Management | 2026-12-11 | already in registry (hires on the Nordea portal, entry Nordea) |
| Lyxor | 2026-12-11 | already in registry (merged into Amundi, entry Amundi) |
| GAM Systematic | 2026-12-11 | already in registry (entry GAM) |
| Quaestio Capital | 2026-12-11 | manual (no careers page found) |
| Oxford Asset Management | 2026-12-11 | manual (vacancies by email, no feed) |
| Kleinwort Hambros | 2026-12-11 | already in registry (now part of Union Bancaire Privée, entry Union Bancaire Privée) |
| Man FRM | 2026-12-11 | already in registry (part of Man Group, entry Man Group) |
| Bellevue Group | 2026-12-11 | manual (career page lists no vacancies, email applications) |
| McKinsey & Company | 2026-12-11 | manual (site times out for plain clients, JavaScript search) |
| Boston Consulting Group | 2026-12-11 | manual (403 to non-browser clients) |
| Bain & Company | 2026-12-11 | manual (JavaScript find-a-role search, no feed) |
| Hannam & Partners | 2026-12-12 | manual (careers page has no vacancy list) |
| Catalyst Corporate Finance | 2026-12-12 | manual (site unreachable, proxy 502) |
| Banca Leonardo | 2026-12-12 | manual (site unreachable, proxy 502) |
| Sanderson Capital Partners | 2026-12-12 | manual (site disconnects plain clients) |
| Alpha Associates | 2026-12-12 | manual (no vacancy list in the HTML) |
| Oquendo Capital | 2026-12-12 | manual (connection reset) |
| Jacobs Holding | 2026-12-12 | manual (server disconnects plain clients) |
| Cabot Square Capital | 2026-12-12 | manual (no careers page) |
| Bridges Fund Management | 2026-12-12 | manual (editorial careers page, no feed) |
| Generali Real Estate | 2026-12-12 | already in registry (Generali Investments) |
| Spreadex | 2026-12-12 | live (Teamtailor jobs.rss, 1 posting) |
| GFI Group | 2026-12-12 | manual (403 to non-browser clients) |
| OTC Global Holdings | 2026-12-12 | manual (403 to non-browser clients) |
| ICE Futures Europe | 2026-12-12 | already in registry (ICE) |
| MTS Markets | 2026-12-12 | manual (static careers page, no vacancy list) |
| Trading Technologies | 2026-12-12 | manual (JavaScript listing, REST API behind Cloudflare) |
| Sahara Energy | 2026-12-12 | manual (403 to non-browser clients) |
| Kolmar Group | 2026-12-12 | manual (TLS certificate mismatch) |
| Sojitz Europe | 2026-12-12 | manual (Japan recruiting only, no European feed) |
| Wallenius Wilhelmsen | 2026-12-12 | manual (Workday board answers 429 from here; retry as workday) |
| Oxbow Energy | 2026-12-12 | manual (parked domain, no careers page) |
| Prax Group | 2026-12-12 | manual (connection reset) |
| Evercore ISI Europe | 2026-12-13 | already in registry (Evercore) |
| Cavendish Financial Advisory | 2026-12-13 | already in registry (Cavendish) |
| Clearwater Valuation | 2026-12-13 | already in registry (Clearwater International) |
| Duff & Phelps Italy | 2026-12-13 | already in registry (Kroll) |
| Canaccord Genuity Wealth | 2026-12-13 | already in registry (Canaccord Genuity) |
| Berenberg Corporate Finance | 2026-12-13 | already in registry (Berenberg) |
| Oakley Capital Advisory | 2026-12-13 | already in registry (Oakley Capital) |
| Evolution Securities | 2026-12-13 | manual (parked domain) |
| Ardian Italy | 2026-12-13 | already in registry (Ardian) |
| Idinvest | 2026-12-13 | already in registry (Eurazeo) |
| Azimut Libera Impresa | 2026-12-13 | already in registry (Azimut) |
| Dunedin Capital | 2026-12-13 | manual (no careers page) |
| Patron Capital | 2026-12-13 | manual (no vacancy list) |
| Cboe Europe | 2026-12-13 | already in registry (Cboe) |
| Bloomberg Tradebook | 2026-12-13 | already in registry (Bloomberg) |
| Oanda Europe | 2026-12-13 | already in registry (Oanda) |
| ETX Capital | 2026-12-13 | manual (redirects to capital.com, no feed) |
| Nex Group | 2026-12-13 | already in registry (CME Group) |
| Cassa di Compensazione e Garanzia | 2026-12-13 | already in registry (Euronext) |
| Euronext Dublin | 2026-12-13 | already in registry (Euronext) |
| Saras | 2026-12-13 | manual (stub page, no job list) |
| MSC Mediterranean Shipping | 2026-12-13 | already in registry (MSC) |
| Mercuria Energy | 2026-12-13 | already in registry (Mercuria) |
| ADM Switzerland | 2026-12-13 | already in registry (ADM) |
| Cargill Geneva | 2026-12-13 | already in registry (Cargill) |
| Glencore Agriculture | 2026-12-13 | already in registry (Glencore) |
| Gunvor Shipping | 2026-12-13 | already in registry (Gunvor) |
| Hill Dickinson | 2026-12-13 | live (Hireful sitemap, 17 pages, 2 in scope) |
| Alpha Trading Genève | 2026-12-13 | manual (no careers page) |
| Sempra Trading | 2026-12-13 | manual (ADP portal, US roles) |
| Commission de Surveillance du Secteur Financier | 2026-12-13 | already in registry (CSSF) |
| International Swaps and Derivatives Association | 2026-12-13 | manual (no vacancy list) |
| European Bank for Reconstruction and Development | 2026-12-13 | already in registry (EBRD) |
| Axiom Alternative Investments | 2026-12-13 | manual (no careers page) |
| Markit | 2026-12-13 | already in registry (S&P Global) |
| Moody's Analytics | 2026-12-13 | already in registry (Moody's) |
| Quantifi | 2026-12-13 | manual (TLS hostname mismatch) |
| DNCA Investments | 2026-12-13 | already in registry (DNCA Finance) |
| H2O Asset Management | 2026-12-13 | manual (connection reset / 502) |
| Eleva Capital | 2026-12-13 | manual (no careers page) |
| Notz Stucki | 2026-12-13 | manual (connection reset) |
| Pelham Capital | 2026-12-13 | manual (no careers page) |
| Rubrics Asset Management | 2026-12-13 | manual (no careers page) |
| Hermes Investment Management | 2026-12-13 | already in registry (Federated Hermes) |
| Montrose Capital | 2026-12-13 | manual (no careers page) |
| Brummer & Partners | 2026-12-13 | manual (editorial page, no vacancy list) |
| Orbis Investments | 2026-12-13 | manual (no vacancy list) |
| Tages Capital | 2026-12-13 | already in registry (Tages Group) |
| Ellerston | 2026-12-13 | manual (no careers page, Australian) |
| Greenhill Europe | 2026-12-14 | already in registry (Greenhill is now part of Mizuho; entry Mizuho EMEA) |
| Mediobanca Advisory | 2026-12-14 | already in registry (entry Mediobanca) |
| Ambrosetti Finance | 2026-12-14 | already in registry (entry Ambrosetti) |
| Sandler Capital Advisory | 2026-12-14 | manual (domain parked, no careers page) |
| Cattaneo Zanetto & Co | 2026-12-14 | manual (site resets plain clients) |
| Paragon Partners | 2026-12-14 | manual (no careers page) |
| Hg Capital | 2026-12-14 | already in registry (entry Hg) |
| Capza | 2026-12-14 | already in registry (entry Capzanine (Capza's former name)) |
| Abris Capital | 2026-12-14 | manual (no careers page, /careers 404) |
| Waterland Private Equity | 2026-12-14 | manual (Dutch recruitment site, no feed) |
| Parquest Capital | 2026-12-14 | manual (site unreachable, 502) |
| Hutton Collins | 2026-12-14 | manual (domain parked, no careers page) |
| Liquidnet Europe | 2026-12-14 | already in registry (entry Liquidnet) |
| Tullett Prebon Italia | 2026-12-14 | already in registry (hires via TP ICAP, entry TP ICAP) |
| Tradition Group | 2026-12-14 | already in registry (entry Tradition (Compagnie Financière Tradition)) |
| Spectron Group | 2026-12-14 | already in registry (entry Spectron) |
| Sunrise Brokers | 2026-12-14 | manual (403 to non-browser clients) |
| Axpo Trading | 2026-12-14 | already in registry (entry Axpo) |
| Uniper Global Commodities | 2026-12-14 | already in registry (entry Uniper) |
| Equinor Trading | 2026-12-14 | already in registry (entry Equinor) |
| Maersk Tankers | 2026-12-14 | manual (Cornerstone JavaScript portal, no feed) |
| Stemcor | 2026-12-14 | manual (no careers page) |
| Bominflot | 2026-12-14 | manual (site resets plain clients) |
| Axyon AI | 2026-12-14 | manual (client-rendered careers page, no feed) |
| SS&C Algorithmics | 2026-12-14 | live (Workday on the SS&C board, GB/FR/IE/LU facet, 49 postings, 16 in scope) |
| Clarus Financial Technology | 2026-12-14 | manual (no careers page) |
| Qontigo | 2026-12-14 | already in registry (merged into Axioma, entry Axioma) |
| DBRS Morningstar | 2026-12-14 | already in registry (entry Morningstar DBRS) |
| Axioma Risk | 2026-12-14 | already in registry (entry Axioma) |
| Modefinance | 2026-12-14 | manual (static lavora-con-noi page, no vacancy list) |
| Fiera Capital Europe | 2026-12-14 | live (Workday, 11 postings, 1 in scope) |
| Hosking Partners | 2026-12-14 | manual (site unreachable, 502) |
| Sandbar Asset Management | 2026-12-14 | manual (JavaScript one-page site, no careers page) |
| BlueCrest | 2026-12-14 | already in registry (entry BlueCrest Capital) |
| Mirabaud Asset Management | 2026-12-14 | already in registry (entry Mirabaud) |
| Syz Asset Management | 2026-12-14 | already in registry (entry Bank Syz) |
| Oliver Wyman | 2026-12-14 | already in registry (hires on the Marsh McLennan portal, entry Marsh McLennan) |
| Roland Berger | 2026-12-14 | live (SmartRecruiters, 215 postings, 16 in scope) |
| L.E.K. Consulting | 2026-12-14 | live (tal.net Europe listing, 15 postings, 1 in scope) |
| Gerald Eve | 2026-12-15 | manual (Newmark site, nmrk.com answers 403) |
| Colliers | 2026-12-15 | manual (403 to non-browser clients) |
| Avison Young | 2026-12-15 | live (iCIMS sitemap, 27 postings, 1 in scope) |
| Carter Jonas | 2026-12-15 | live (own job site sitemap, 30 postings, 9 in scope) |
| Saffery | 2026-12-15 | live (Kallidus listings, 24 postings, 4 in scope) |
| Azets | 2026-12-15 | manual (JavaScript talent-portal widget, no feed) |
| Rothschild Five Arrows | 2026-12-15 | already in registry (hires via Rothschild & Co, manual) |
| Glendower Capital | 2026-12-15 | manual (now CVC Secondaries, no vacancy list) |
| MML Capital | 2026-12-15 | manual (no careers page) |
| ICG Enterprise | 2026-12-15 | already in registry (managed by ICG, entry Intermediate Capital Group (ICG)) |
| Metric Capital Partners | 2026-12-15 | manual (client-rendered careers shell, no feed) |
| Montana Capital Partners | 2026-12-15 | manual (site unreachable or wrong entity, no feed) |
| Bregal Freshstream | 2026-12-15 | manual (site unreachable through proxy, 502) |
| Capital Four | 2026-12-15 | manual (Emply portal, no vacancies today) |
| Exane BNP Paribas | 2026-12-15 | already in registry (hires via BNP Paribas, entry BNP Paribas) |
| Calastone | 2026-12-15 | already in registry (hires on SS&C's Workday board, entry SS&C Algorithmics) |
| Fundsquare | 2026-12-15 | manual (no careers page) |
| Gibson Shipping | 2026-12-15 | already in registry (entry Gibson Shipbrokers) |
| Intermodal | 2026-12-15 | manual (no careers page found) |
| World Fuel Services | 2026-12-15 | live (Workday, 40 postings, 11 in scope) |
| Minerva Bunkering | 2026-12-15 | manual (site resets connection, no careers page) |
| Redington | 2026-12-15 | manual (Gallagher site behind bot challenge) |
| Barnett Waddingham | 2026-12-15 | live (Howden Oracle HCM API, 9 postings, 4 in scope) |
| XPS Pensions | 2026-12-15 | manual (JavaScript Webitrent portal, no feed) |
| Ortec Finance | 2026-12-15 | live (Teamtailor RSS, 5 postings, 1 in scope) |
| Finalyse | 2026-12-16 | manual (no job list or ATS link in the HTML) |
| Kyriba | 2026-12-16 | live (Workday Kyriba-Careers, 2 in scope) |
| Sciens Capital | 2026-12-16 | manual (site fails TLS verification) |
| Kharis Capital | 2026-12-16 | manual (static home page, no careers page) |
| Triton Debt Opportunities | 2026-12-16 | already in registry (hires via Triton Partners, entry Triton Partners) |
| Kearney | 2026-12-16 | live (Workday, ~140 roles, 26 in scope) |
| Revolut | 2026-12-16 | manual (403 to non-browser clients) |
| Wise | 2026-12-16 | live (SmartRecruiters, ~330 roles, 7 in scope) |
| Adyen | 2026-12-16 | live (Greenhouse, ~230 roles, 0 in scope today) |
| Worldline | 2026-12-16 | live (SuccessFactors sitemap, target-city pages, 5 in scope) |
| Hiscox | 2026-12-16 | manual (403 to non-browser clients) |
| Beazley | 2026-12-16 | live (iCIMS/Jibe API, 6 in scope) |
| Capco | 2026-12-16 | live (Greenhouse, ~660 roles, 11 in scope) |
| Zanders | 2026-12-16 | live (Teamtailor RSS, 3 in scope) |
| Sia Partners | 2026-12-16 | live (Drupal listing pages, 8 in scope) |
| Charles River Associates | 2026-12-16 | live (Greenhouse, ~90 roles, 6 in scope) |
| Oxera | 2026-12-16 | manual (Teamtailor board empty today) |
| Mercer | 2026-12-16 | already in registry (careers.marsh.com, entry Marsh McLennan) |
| Lane Clark & Peacock | 2026-12-16 | manual (client-rendered vacancy search) |
| Simon-Kucher | 2026-12-16 | manual (Cornerstone JavaScript portal) |
| Arthur D. Little | 2026-12-16 | manual (no vacancy list or ATS link) |
| Broadridge | 2026-12-16 | live (Workday, 52 in scope) |
| Crestline Investors | 2026-12-17 | live (BambooHR) |
| Patrizia | 2026-12-17 | live (TYPO3 listing, 19 roles, 2 in scope) |
| Aksia | 2026-12-17 | live (Greenhouse) |
| DTCC | 2026-12-17 | live (Oracle HCM REST API, ~405 roles, none in scope today) |
| Ampol | 2026-12-17 | live (SmartRecruiters, ~120 roles, mostly Australia) |
| Allen & Company | 2026-12-17 | manual (no public careers page) |
| Capiton | 2026-12-17 | manual (static career page, no job list) |
| Cobepa | 2026-12-17 | manual (no careers page) |
| Vam Partners | 2026-12-17 | manual (no careers page) |
| Lunar Capital | 2026-12-17 | manual (no careers page, site unreachable) |
| Tristan Capital Partners | 2026-12-17 | manual (no careers page (404)) |
| LaSalle Investment Management | 2026-12-17 | manual (no careers page (404)) |
| Kennet Partners | 2026-12-17 | manual (no careers page (404)) |
| Argentex | 2026-12-17 | manual (blocked/empty response) |
| Quantlab | 2026-12-17 | manual (403 to plain clients) |
| Aquatic Capital | 2026-12-17 | manual (blocked/empty response) |
| Euromobiliare | 2026-12-17 | manual (site answers 503) |
| Ginkgo Trading | 2026-12-17 | manual (JavaScript-loaded careers page) |
| ICIS | 2026-12-17 | manual (blocked/empty response) |
| Addax Energy | 2026-12-17 | manual (site unreachable) |
| Hamilton Lane Advisors | 2026-12-18 | already in registry (as Hamilton Lane) |
| Fenchurch Advisory Partners | 2026-12-18 | already in registry (as Fenchurch Advisory) |
| Vernon Partners | 2026-12-18 | manual (stub site, no careers page) |
| Canaccord Genuity Europe | 2026-12-18 | already in registry (as Canaccord Genuity) |
| Oakley Advisory | 2026-12-18 | manual (TLS/502 errors, no careers page) |
| Aon Valuation Advisory | 2026-12-18 | already in registry (as Aon) |
| Arrowpoint Advisory | 2026-12-18 | manual (Cloudflare challenge (403)) |
| Kroll Valuation Services | 2026-12-18 | already in registry (as Kroll) |
| Jamieson Corporate Finance | 2026-12-18 | manual (no careers page) |
| Rede Partners | 2026-12-18 | manual (static page, no job list) |
| Inflexion Private Equity | 2026-12-18 | already in registry (as Inflexion) |
| LDC Private Equity | 2026-12-18 | already in registry (as LDC) |
| Intermediate Capital Partners | 2026-12-18 | already in registry (as Intermediate Capital Group (ICG)) |
| Investec Capital Markets | 2026-12-18 | already in registry (as Investec) |
| London Stock Exchange Derivatives | 2026-12-18 | already in registry (as LSEG) |
| BME Group | 2026-12-18 | manual (connection reset, no careers page) |
| Equita Group | 2026-12-18 | already in registry (as Equita) |
| Hauck Aufhaeuser Lampe | 2026-12-18 | manual (ABN AMRO group portal, no feed) |
| Investec Bank | 2026-12-18 | already in registry (as Investec) |
| Peel Hunt Brokerage | 2026-12-18 | already in registry (as Peel Hunt) |
| Redburn Atlantic | 2026-12-18 | already in registry (as Redburn) |
| Mitsui Bussan Commodities | 2026-12-18 | already in registry (as Mitsui & Co) |
| Statkraft Trading | 2026-12-18 | already in registry (as Statkraft) |
| Vattenfall Energy Trading | 2026-12-18 | already in registry (as Vattenfall) |
| Orsted Trading | 2026-12-18 | manual (Azure WAF 403, JavaScript job search) |
| Mabanaft Group | 2026-12-18 | already in registry (as Mabanaft) |
| AM Best | 2026-12-18 | manual (Radware bot challenge) |
| KfW | 2026-12-18 | live (sitemap of job ads, ~80 pages, 0 in scope so far) |
| Chatham Financial | 2026-12-18 | manual (403 to plain clients) |
| Lloyd's Market Association | 2026-12-18 | live (BambooHR, 2 roles, 1 in scope) |
| ISS Market Intelligence | 2026-12-18 | live (Workday ISS STOXX board, 53 roles, 2 in scope) |
| Gravis Capital | 2026-12-18 | manual (connection reset, no careers page) |
| Anthilia Capital Partners | 2026-12-18 | manual (no job list (open applications only)) |
| Zenith Investment Partners | 2026-12-18 | manual (no careers page) |
| Hermes GPE | 2026-12-18 | already in registry (as Federated Hermes) |
| Fondaco SGR | 2026-12-18 | manual (TLS failure, no careers page) |
| Brandes | 2026-12-18 | live (careers page + detail pages, 3 US roles, 0 in scope) |
| Marshall Wace Asset Management | 2026-12-18 | already in registry (as Marshall Wace) |
| Systematica Investments | 2026-12-18 | already in registry (as Systematica) |
| Azimut Group | 2026-12-18 | already in registry (as Azimut) |
| Janus Henderson Investors | 2026-12-18 | already in registry (as Janus Henderson) |
| Preqin | 2026-12-18 | manual (careers page 404; now BlackRock) |
| Datasite | 2026-12-18 | live (Workday, 6 roles, all in scope) |
| Bowers Advisory | 2026-12-19 | manual (no careers page) |
| Tamesis Partners | 2026-12-19 | manual (no careers page) |
| Ion Pacific | 2026-12-19 | manual (placeholder careers page, applications by email) |
| Whitman Howard | 2026-12-19 | manual (502 through the proxy, no careers page) |
| Dow Schofield Watts | 2026-12-19 | manual (parked domain, no careers page) |
| Valuescope | 2026-12-19 | manual (parked domain, no careers page) |
| Greenhill & Co | 2026-12-19 | already in registry (as Mizuho EMEA; Greenhill is now part of Mizuho) |
| finnCap Group | 2026-12-19 | manual (now Cavendish; one inline role, no feed) |
| Mooreland Partners | 2026-12-19 | manual (502 through the proxy, no careers page) |
| Hamilton Bradshaw | 2026-12-19 | manual (no careers page) |
| Cairn Financial Advisers | 2026-12-19 | manual (502 through the proxy, no careers page) |
| Shard Capital | 2026-12-19 | manual (403 to plain clients) |
| Ambrian Capital | 2026-12-19 | manual (502 through the proxy, no careers page) |
| Leumi ABL Corporate Finance | 2026-12-19 | manual (empty page to plain clients, no careers page) |
| Crédit Mutuel Equity | 2026-12-19 | manual (no careers page) |
| Idinvest Partners | 2026-12-19 | already in registry (as Eurazeo) |
| Cathay Capital | 2026-12-19 | manual (no careers page) |
| Abenex Capital | 2026-12-19 | manual (no careers page) |
| Wafra Capital | 2026-12-19 | live (WordPress REST API, `positions` type, 0 open roles today) |
| Horizon Capital Partners | 2026-12-19 | manual (parked domain, no careers page) |
| Isomer Capital | 2026-12-19 | manual (no careers page) |
| Zeta Capital Partners | 2026-12-19 | manual (no careers page) |
| Fremman Capital | 2026-12-20 | manual (drops the connection from plain clients, no careers page) |
| Invest Securities | 2026-12-20 | manual (redirects to all-invest.com, no job list) |
| Gilbert Dupont | 2026-12-20 | manual (connection reset) |
| Sparta Commodities | 2026-12-20 | manual (403 to plain clients) |
| Monecor London | 2026-12-20 | manual (placeholder page, no careers) |
| Danske Markets | 2026-12-20 | already in registry (Danske Bank) |
| Bomin Group | 2026-12-20 | manual (TLS failure, no careers page) |
| Autorite des Marches Financiers | 2026-12-20 | already in registry (Autorité des marchés financiers) |
| Nordic Investment Bank | 2026-12-20 | manual (Reachmee list loaded in the browser) |
| Council of Europe Development Bank | 2026-12-20 | live (SuccessFactors sitemap, Paris; 1 in scope) |
| Verisk Maplecroft | 2026-12-20 | live (Verisk Oracle HCM REST API; 4 in scope) |
| Jupiter Fund Management | 2026-12-20 | already in registry (Jupiter Asset Management) |
| Mediolanum Gestione Fondi | 2026-12-20 | manual (no careers link on the site) |
| Kryalos SGR | 2026-12-20 | manual (TLS failure) |
| Heptagon Capital | 2026-12-20 | manual (no careers page) |
| Sanlam Investments | 2026-12-20 | manual (no careers page) |
| Findlay Park Partners | 2026-12-20 | manual (no careers page) |
| Seilern Investment Management | 2026-12-20 | manual (502 through the proxy) |
| Strategy& | 2026-12-20 | manual (PwC territory Phenom portals, UK covered by PwC UK) |
| Brunswick Group | 2026-12-20 | live (Greenhouse; 1 in scope) |
| FGS Global | 2026-12-20 | live (Greenhouse; 2 in scope) |
| Novantas | 2026-12-20 | manual (now Curinos, no job list) |
| Finastra | 2026-12-20 | live (Workday FINC; 8 in scope) |
| Ambromobiliare | 2026-12-21 | manual (no careers page) |
| Golding Capital | 2026-12-21 | live (sitemap listing; 2 in scope, Munich-heavy) |
| Italmobiliare | 2026-12-21 | manual (no careers page) |
| Investitori Associati | 2026-12-21 | manual (TLS verification fails) |
| Core Equity Holdings | 2026-12-21 | manual (TLS or proxy error) |
| Orlando Italy | 2026-12-21 | manual (502 through the proxy) |
| Orfeo Capital | 2026-12-21 | manual (TLS hostname mismatch) |
| Tikehau Ace Capital | 2026-12-21 | already in registry (Tikehau Capital) |
| Spectrum Markets | 2026-12-21 | manual (502 and expired TLS certificate) |
| Iccrea Banca | 2026-12-21 | live (Oracle HCM REST; 7 in scope) |
| BNL | 2026-12-21 | manual (no careers page, BNP Paribas group portal) |
| Invest Banca | 2026-12-21 | manual (no careers page) |
| Websim | 2026-12-21 | manual (no careers page) |
| Phillips 66 International Trading | 2026-12-21 | already in registry (Phillips 66 (UK)) |
| Cepsa Trading | 2026-12-21 | already in registry (Moeve (Cepsa) Trading) |
| MOL Trading | 2026-12-21 | already in registry (MOL Group, manual) |
| Hera Trading | 2026-12-21 | live (as Hera Group, Oracle HCM REST; 76 in scope) |
| A2A Trading | 2026-12-21 | manual (Oracle HCM API blocked by WAF (403)) |
| Saras Trading | 2026-12-21 | already in registry (Saras, manual) |
| Iren Mercato | 2026-12-21 | manual (ASP.NET candidate portal, no feed) |
| Valero Energy Trading | 2026-12-21 | manual (Taleo, no public feed) |
| Kroll Bond Rating Agency | 2026-12-21 | live (Greenhouse; 0 in scope, 68 postings out of geography) |
| Axesor | 2026-12-21 | manual (careers page answers HTTP 500) |
| Chubb Europe | 2026-12-21 | already in registry (Chubb) |
| AIG Europe | 2026-12-21 | live (Workday; 54 in scope) |
| Eneco Trading | 2026-12-21 | manual (JavaScript vacancy search, Netherlands only) |
| Mapfre | 2026-12-22 | live (SuccessFactors sitemap, ~120 pages mostly Spain/LatAm, Madrid and target-city pages opened, 8 in scope) |
| UnipolSai | 2026-12-22 | live (Oracle HCM REST API CX_1, 56 in scope) |
| CNP Assurances | 2026-12-22 | manual (Talent-Soft portal, job pages without location or JSON-LD, no feed) |
| Covea | 2026-12-22 | manual (site answers 502 through the proxy, no careers page reached) |
| Brit Insurance | 2026-12-22 | live (Salesforce fRecruit listing, 1 in scope) |
| Partner Re | 2026-12-22 | already in registry (entry PartnerRe) |
| Everest Re | 2026-12-22 | live (Workday everestre/wd5/careers, 69 roles, 20 in scope; job pages answered 429 on retries) |
| Axis Capital | 2026-12-22 | live (Workday axiscapital/wd1/axiscareers, 65 roles, 12 in scope) |
| QBE Europe | 2026-12-22 | already in registry (entry QBE, manual) |
| FM Global | 2026-12-22 | manual (fm.com answers 502 through the proxy) |
| St James's Place | 2026-12-22 | manual (Cornerstone JavaScript career site, no feed) |
| La Francaise | 2026-12-22 | already in registry (entry La Française, manual) |
| UBP | 2026-12-22 | already in registry (entry Union Bancaire Privée) |
| Fundamentum Asset Management | 2026-12-22 | manual (parked domain, no careers page) |
| Temenos | 2026-12-22 | live (Workday temenos/wd103/Temenoscareers, 43 roles, 1 in scope) |
| Quantexa | 2026-12-22 | live (Ashby, 2 in scope) |
| Zanders Treasury | 2026-12-22 | already in registry (entry Zanders, Teamtailor) |
| Elixirr | 2026-12-22 | live (WordPress vacancies sitemap with JSON-LD, 4 in scope) |
| Nomisma | 2026-12-22 | manual (page states no open positions) |
| Begbies Traynor | 2026-12-22 | live (own server-rendered vacancies list on btguk.com, 3 in scope) |
| Cooper Parry | 2026-12-22 | manual (careers page has no vacancy list or ATS link) |
| Baker Tilly | 2026-12-22 | manual (connection reset for plain clients) |
| Moore Kingston Smith | 2026-12-22 | manual (TLS hostname mismatch) |
| Wavestone | 2026-12-22 | manual (per-country softgarden sites, no France/UK/LU/CH feed) |
| Management Solutions | 2026-12-22 | manual (editorial careers pages, no vacancy list) |
| BDT & MSD Partners | 2026-12-23 | manual (no careers page (404)) |
| Solomon Partners | 2026-12-23 | live (Greenhouse board solomonpartnersprofessionals, 3 roles, 0 in scope (US only)) |
| Union Square Advisors | 2026-12-23 | manual (parked JavaScript lander, no careers page) |
| Menzies LLP | 2026-12-23 | manual (Pinpoint JSON exists (~79 UK roles) but no Pinpoint adapter; add a kind when a second employer uses it) |
| PKF Littlejohn | 2026-12-23 | manual (vacancy search answers 202 with empty body to plain clients) |
| BlueBay Asset Management | 2026-12-23 | already in registry (hires on the RBC portal, entry RBC) |
| Twenty Four Asset Management | 2026-12-23 | manual (no careers page) |
| Charme Capital Partners | 2026-12-23 | manual (site fails TLS (expired certificate)) |
| Pamplona Capital Management | 2026-12-23 | manual (site resets plain clients) |
| TA Associates | 2026-12-23 | manual (Getro portfolio job board, no feed) |
| Summit Partners | 2026-12-23 | manual (Getro portfolio job board, no feed) |
| Insight Partners | 2026-12-23 | manual (Getro portfolio job board, no feed) |
| Allied Irish Banks | 2026-12-23 | manual (403 to non-browser clients) |
| CaixaBank | 2026-12-23 | live (SuccessFactors sitemap, target-city and Madrid pages only; 36 pages opened, 0 in scope) |
| Banco Sabadell | 2026-12-23 | manual (no careers portal reachable (timeouts, 502)) |
| Nord/LB | 2026-12-23 | manual (editorial careers pages, no vacancy list) |
| DekaBank | 2026-12-23 | live (SuccessFactors sitemap, Luxembourg/target-city/Frankfurt pages; 40 opened, 0 in scope, 29 still to open) |
| Aareal Bank | 2026-12-23 | live (own job list, 10 roles, 10 in scope) |
| WH Ireland | 2026-12-23 | manual (site resets plain clients) |
| Brown Brothers Harriman | 2026-12-23 | manual (Workday tenant exists but site name not public, careers page has no list) |
| Computershare | 2026-12-23 | manual (careers site resets plain clients) |
| Bridgepoint Credit | 2026-12-24 | already in registry (Bridgepoint, hires on the same portal) |
| Angelo Gordon | 2026-12-24 | already in registry (TPG; Angelo Gordon is part of TPG, board tpgcareers) |
| Sound Point Capital | 2026-12-24 | manual (no vacancy list, email contact only) |
| Cevian Capital | 2026-12-24 | manual (no vacancy list, email contacts) |
| Round Hill Capital | 2026-12-24 | manual (no careers page found; roundhill.com is a hotel) |
| CBRE Investment Management | 2026-12-24 | already in registry (CBRE) |
| Savills Investment Management | 2026-12-24 | already in registry (Savills) |
| GLP Capital Partners | 2026-12-24 | manual (site answers 502) |
| Banque Cantonale de Genève | 2026-12-24 | manual (careers link JavaScript-only, no feed) |
| Banque Cantonale Vaudoise | 2026-12-24 | live (SuccessFactors sitemap, ~36 jobs, 27 kept) |
| Basler Kantonalbank | 2026-12-24 | manual (503 to plain clients) |
| St. Galler Kantonalbank | 2026-12-24 | live (own vacancy list, 7 roles) |
| Luzerner Kantonalbank | 2026-12-24 | live (Prospective career centre listing, 5 roles) |
| PostFinance | 2026-12-24 | manual (SuccessFactors sitemap is the whole Swiss Post group, search JavaScript-only) |
| Valiant Bank | 2026-12-24 | live (Prospective career centre listing, 9 roles) |
| Hypothekarbank Lenzburg | 2026-12-24 | live (rexx portal listing, 3 roles) |
| Permanent TSB | 2026-12-24 | manual (403 to non-browser clients) |
| Hauck Aufhäuser Lampe | 2026-12-24 | already in registry (Hauck Aufhaeuser Lampe, manual) |
| Maerki Baumann | 2026-12-24 | manual (no vacancy list on the page) |
| Fnality International | 2026-12-24 | manual (Deel board, JavaScript-only) |
| Baton Systems | 2026-12-24 | manual (site answers 502) |
| Hellenic Petroleum | 2026-12-24 | manual (editorial career pages, no vacancy list) |
| Südzucker | 2026-12-24 | live (d.vinci sitemap, ~90 jobs, 8 kept so far, mostly German plants) |
| Tate & Lyle | 2026-12-24 | live (Phenom sitemap, ~100 jobs worldwide; 40 opened, none in scope, 33 still to open) |
| Navios Maritime | 2026-12-24 | manual (careers page 404, no ATS link) |
| Waystone | 2026-12-25 | live (BambooHR, 66 roles, 7 in scope) |
| Allianz SE | 2026-12-25 | live (Phenom People, global board, 351 in scope) |
| Accenture Finance | 2026-12-25 | live (Workday, country facet, 655 roles, 189 in scope) |
| Deutsche Bundesbank | 2026-12-25 | manual (editorial pages, no feed) |
| De Nederlandsche Bank | 2026-12-25 | manual (403 to non-browser clients) |
| Norges Bank | 2026-12-25 | manual (no vacancy list or ATS link) |
| Sveriges Riksbank | 2026-12-25 | manual (JavaScript vacancy page, no feed) |
| Talanx | 2026-12-25 | manual (no ATS link or vacancy list) |
| Helvetia | 2026-12-25 | manual (careers pages answer 504/502) |
| Admiral Group | 2026-12-25 | manual (403 to non-browser clients) |
| Direct Line Group | 2026-12-25 | manual (acquired by Aviva, careers site down) |
| Aberforth Partners | 2026-12-25 | manual (no careers page) |
| APG Asset Management | 2026-12-25 | manual (Dutch-only roles outside target cities, no feed) |
| PGGM | 2026-12-25 | manual (403 / connection reset) |
| Swisscanto | 2026-12-25 | manual (part of ZKB, no careers page of its own) |
| Carne Group | 2026-12-25 | manual (no ATS link or vacancy list) |
| Seven Investment Management | 2026-12-25 | manual (no careers page) |
| Cantab Capital Partners | 2026-12-25 | manual (domain now a sale page) |
| Hymans Robertson | 2026-12-25 | manual (JavaScript-loaded vacancy portal, no feed) |
| SimCorp | 2026-12-25 | manual (careers page 404/502) |
| State Street Global Advisors | 2026-12-25 | already in registry (State Street) |
| Lombard Odier Investment Managers | 2026-12-25 | already in registry (Lombard Odier) |
| La Banque Postale Asset Management | 2026-12-25 | already in registry (La Banque Postale) |
| MUFG Investor Services | 2026-12-25 | already in registry (MUFG) |
| Alvarez Capital | 2026-12-25 | already in registry (Alvarez & Marsal) |
| Duff & Phelps | 2026-12-26 | already in registry (Kroll) |
| Grant Thornton Advisory | 2026-12-26 | already in registry (Grant Thornton) |
| Hawkpoint | 2026-12-26 | already in registry (Hawkpoint Partners) |
| Mazars Financial Advisory | 2026-12-26 | already in registry (Forvis Mazars) |
| Oakhill Capital | 2026-12-26 | manual (site unreachable, no careers page) |
| Intermediate Capital Group | 2026-12-26 | already in registry (Intermediate Capital Group (ICG)) |
| Oaktree Capital | 2026-12-26 | already in registry (Oaktree Capital Management) |
| Ardian Credit | 2026-12-26 | already in registry (Ardian) |
| Adveq | 2026-12-26 | already in registry (Schroders) |
| Tullett Prebon | 2026-12-26 | already in registry (TP ICAP) |
| Bourse de Luxembourg | 2026-12-26 | already in registry (Luxembourg Stock Exchange) |
| Tradition | 2026-12-26 | already in registry (Tradition (Compagnie Financière Tradition)) |
| Mizuho Securities | 2026-12-26 | already in registry (Mizuho EMEA) |
| Nomura International | 2026-12-26 | already in registry (Nomura) |
| Daiwa Capital Markets | 2026-12-26 | already in registry (Daiwa Capital Markets Europe) |
| Sumitomo Mitsui Banking Corporation | 2026-12-26 | already in registry (SMBC Group EMEA) |
| Exane | 2026-12-26 | manual (exane.com times out; hires via BNP Paribas) |
| Cenkos | 2026-12-26 | live (sitemap, Cavendish vacancies page; Cenkos merged into Cavendish) |
| Winterflood | 2026-12-26 | already in registry (Winterflood Securities) |
| Orlen Trading | 2026-12-26 | already in registry (Orlen) |
| Linedata | 2026-12-26 | manual (careers page 502, no ATS link) |
| Sapiens | 2026-12-26 | manual (403) |
| Clearstream Services | 2026-12-26 | already in registry (Clearstream) |
| Bearingpoint | 2026-12-26 | manual (503/502) |
| Zeb Consulting | 2026-12-26 | live (sitemap, career site job pages) |
| Smith Square Partners | 2026-12-26 | manual (403) |
| Opus Corporate Finance | 2026-12-26 | manual (no vacancy list) |
| Oxford Economics | 2026-12-26 | manual (403) |
| Frontier Economics | 2026-12-26 | live (Workday) |
| Cornerstone Research | 2026-12-26 | manual (iCIMS not reachable by plain HTTP) |
| Analysis Group | 2026-12-26 | manual (iCIMS not reachable by plain HTTP) |
| Alpha FMC | 2026-12-26 | live (Greenhouse) |
| Sopra Banking Software | 2026-12-26 | manual (careers page 404) |
| Avaloq | 2026-12-26 | manual (403) |
| GTreasury | 2026-12-26 | manual (now Ripple Treasury, no feed) |
| Wolters Kluwer | 2026-12-26 | live (Workday, global board; scope filter keeps target cities) |
| Fiserv | 2026-12-26 | live (Phenom People API, six-country filter) |
| Marakon | 2026-12-26 | manual (part of CRA, no vacancy list) |
| Mid Capital Partners | 2026-12-27 | manual (502 through the proxy, no careers page) |
| Alcedo | 2026-12-27 | manual (no careers page found) |
| Wisequity | 2026-12-27 | already in registry (entry Wise Equity) |
| Peninsula Capital | 2026-12-27 | manual (site resets plain clients) |
| Tethys Invest | 2026-12-27 | manual (site resets plain clients) |
| Swedbank | 2026-12-27 | live (Teamtailor jobs.rss, 46 rows, mostly Sweden and Baltics) |
| BayernLB | 2026-12-27 | live (SuccessFactors sitemap, 1 row, Munich only) |
| Sygnum | 2026-12-27 | manual (JavaScript careers portal, no feed) |
| Banque Transatlantique | 2026-12-27 | manual (no careers page found) |
| Raiffeisen Luxembourg | 2026-12-27 | manual (JavaScript careers app, no feed) |
| Fexco | 2026-12-27 | manual (520 to plain clients) |
| JERA Global Markets | 2026-12-27 | manual (expired TLS certificate) |
| Foyer | 2026-12-27 | live (server-rendered vacancy cards, 4 roles) |
| La Luxembourgeoise | 2026-12-27 | manual (site resets plain clients) |
| Cardif Lux Vie | 2026-12-27 | manual (no vacancy list or ATS link) |
| Irish Life Investment Managers | 2026-12-27 | live (SuccessFactors sitemap, Irish Life board, 1 role in Dublin) |
| Meeschaert | 2026-12-27 | live (Flatchr offers listed on the site, 2 roles, Paris) |
| Vescore | 2026-12-27 | manual (site resets plain clients) |
| Hottinger | 2026-12-27 | manual (502 through the proxy) |
| Value Partners | 2026-12-27 | manual (Angular app, no job list in HTML) |
| Cartesian | 2026-12-27 | manual (no feed, openings behind external links) |
| Cembra Money Bank | 2026-12-28 | live (Softgarden careers site read through its sitemap, 5 roles, Zurich) |
| Migros Bank | 2026-12-28 | live (Migros group jobs portal, Migros Bank listing page, 10 roles, 2 in a target city) |
| Invitalia | 2026-12-28 | live (Intervieweb JSON feed, empty list today) |
| Downing | 2026-12-28 | live (careers page listing, 3 roles, none in scope) |
| Goodbody Stockbrokers | 2026-12-28 | already in registry (as Goodbody) |
| Cantor Fitzgerald Ireland | 2026-12-28 | already in registry (as Cantor Fitzgerald) |
| Permira Credit | 2026-12-28 | already in registry (as Permira) |
| Equita SIM | 2026-12-28 | already in registry (as Equita) |
| Bellevue Asset Management | 2026-12-28 | already in registry (as Bellevue Group) |
| Banca Euromobiliare | 2026-12-28 | already in registry (as Euromobiliare) |
| Banque Degroof Petercam | 2026-12-28 | already in registry (as Degroof Petercam) |
| Banca Popolare di Sondrio | 2026-12-28 | already in registry (as BPER Banca (Sondrio now redirects to bper.it)) |
| Sun European Partners | 2026-12-28 | manual (empty site) |
| Access Capital Partners | 2026-12-28 | manual (domain parked) |
| Partech | 2026-12-28 | manual (no careers page) |
| Turenne Capital | 2026-12-28 | manual (offers on Welcome to the Jungle) |
| August Equity | 2026-12-28 | manual (no careers page) |
| Christofferson Robb & Company | 2026-12-28 | manual (no careers page) |
| Banca Sistema | 2026-12-28 | manual (JavaScript reload, no job list) |
| BFF Bank | 2026-12-28 | manual (no job list in HTML) |
| Banco Desio | 2026-12-28 | manual (no job list) |
| Banca Passadore | 2026-12-28 | manual (TLS hostname mismatch) |
| Directa SIM | 2026-12-28 | manual (server disconnects) |
| VP Bank | 2026-12-28 | manual (Abacus Umantis portal, no feed) |
| SACE | 2026-12-28 | manual (403) |
| Simest | 2026-12-28 | manual (CDP SuccessFactors JavaScript portal) |
| Cardano | 2026-12-28 | manual (redirects to Mercer) |
| Dalton Strategic Partnership | 2026-12-28 | manual (502) |
| Mazarine Advisory | 2026-12-29 | manual (no careers page or unreachable) |
| Aelios Finance | 2026-12-29 | manual (no careers page or unreachable) |
| Cappitall | 2026-12-29 | manual (no careers page or unreachable) |
| Sodica Corporate Finance | 2026-12-29 | manual (no careers page or unreachable) |
| Ciclad | 2026-12-29 | manual (no careers page or unreachable) |
| Lion Capital | 2026-12-29 | manual (no careers page or unreachable) |
| Igneo Infrastructure Partners | 2026-12-29 | manual (no careers page or unreachable) |
| Elaia Partners | 2026-12-29 | manual (jobs on Welcome to the Jungle, external board) |
| Archimed | 2026-12-29 | live (Workable, 4 postings, 0 in a target city; Lyon and remote roles) |
| Banca Consulia | 2026-12-29 | manual (now Banca Finint; positions page points to finint.com, 502) |
| Banca Zarattini | 2026-12-29 | manual (502) |
| Banca del Fucino | 2026-12-29 | manual (no open positions, spontaneous form only) |
| Banca Valsabbina | 2026-12-29 | manual (spontaneous application form only) |
| Banca Widiba | 2026-12-29 | manual (merged into MPS, no careers page) |
| Banca Patrimoni Sella | 2026-12-29 | manual (JavaScript bot challenge) |
| Banque Eurofin | 2026-12-29 | manual (502, no careers page found) |
| Banque Richelieu | 2026-12-29 | manual (no offers listed, spontaneous form only) |
| Banque Delubac | 2026-12-29 | manual (offer pages answer 404 to plain clients) |
| Vertom Group | 2026-12-29 | manual (React vacancies app, no feed) |
| Sonatrach | 2026-12-29 | manual (no careers page) |
| Moelis & Company Valuation | 2026-12-30 | already in registry (valuation arm of Moelis, entry Moelis) |
| Globalscope | 2026-12-30 | manual (parked-domain lander, globalscope.it 502) |
| Stifel Europe | 2026-12-30 | already in registry (hires on the Stifel portal, entry Stifel) |
| Keefe Bruyette & Woods | 2026-12-30 | already in registry (a Stifel company, entry Stifel) |
| Numis Securities | 2026-12-30 | already in registry (now Deutsche Numis, entry Deutsche Bank) |
| Davy Group | 2026-12-30 | already in registry (entry Davy) |
| Zurich Cantonal Bank | 2026-12-30 | already in registry (entry Zürcher Kantonalbank) |
| Raiffeisen Schweiz | 2026-12-30 | already in registry (entry Raiffeisen Switzerland) |
| Thurgauer Kantonalbank | 2026-12-30 | manual (Abacus job-portal app, JavaScript, no feed) |
| Graubündner Kantonalbank | 2026-12-30 | manual (editorial pages, vacancy list rendered by script) |
| Bolloré Energy | 2026-12-30 | live (sitemap with JSON-LD job pages; 14 postings, 14 in scope) |
| Tradition Energy | 2026-12-30 | already in registry (entry Tradition) |
| Gunvor Group | 2026-12-30 | already in registry (entry Gunvor, Workday live) |
| Bunge Geneva | 2026-12-30 | already in registry (entry Bunge) |
| Alpiq Trading | 2026-12-30 | already in registry (entry Alpiq) |
| Axia Energia | 2026-12-30 | manual (502 through the proxy) |
| Sinopec Trading Europe | 2026-12-30 | manual (connection reset for plain clients) |
| Howden Re | 2026-12-30 | live (Howden Group Workday board, 86 postings, 34 in a target country) |
| Guy Carpenter | 2026-12-30 | already in registry (hires on the Marsh McLennan portal, entry Marsh McLennan) |
| Miller Insurance | 2026-12-30 | manual (403) |
| Ascot Underwriting | 2026-12-30 | manual (403) |
| Fidelis Insurance | 2026-12-30 | already in registry (entry Pelagos Insurance Capital (Fidelis)) |
| Conduit Re | 2026-12-30 | manual (502 through the proxy) |
| Ardonagh | 2026-12-30 | live (Teamtailor RSS for Ardonagh Europe, 3 postings kept, 0 in a target city) |
| Lockton Re | 2026-12-30 | manual (Phenom site, widgets API answers 404) |
| LCH Group | 2026-12-30 | already in registry (hires through the LSEG portal, entry LCH) |
| AMF France | 2026-12-30 | already in registry (entry AMF) |
| Hedge Invest | 2026-12-30 | manual (parked-domain lander) |
| Man Numeric | 2026-12-30 | already in registry (hires on the Man Group portal, entry Man Group) |
| Zenit SGR | 2026-12-30 | manual (502 through the proxy) |
| Symphonia SGR | 2026-12-30 | manual (no careers page) |
| Mediobanca SGR | 2026-12-30 | already in registry (Mediobanca group portal, entry Mediobanca) |
| Quaero Capital | 2026-12-30 | manual (no careers page) |
| Mandarine Gestion | 2026-12-30 | manual (no careers page found) |
| Tocqueville Finance | 2026-12-30 | manual (TLS error for plain clients) |
| Heronbridge | 2026-12-30 | manual (no careers page) |
| Tavistock Partners | 2026-12-30 | manual (redirects to tavistockinvestments.com, no vacancy list) |
| Triago | 2026-12-31 | manual (triago.com redirects to hl.com stub, no careers page) |
| CDP Venture Capital | 2026-12-31 | manual (careers page links only to LinkedIn; xjobs is a start-up job board) |
| Banque Syz | 2026-12-31 | manual (careers pages answer 404) |
| Crédit Mutuel Arkéa | 2026-12-31 | live (server-rendered offer list on recrutement.arkea.com, 9 postings, locations not exposed) |
| Banque Palatine | 2026-12-31 | manual (TLS handshake failure for plain clients) |
| Louvre Banque Privée | 2026-12-31 | manual (Arkéa group; jobs on recrutement.arkea.com, tracked as Crédit Mutuel Arkéa) |
| Berner Kantonalbank | 2026-12-31 | manual (vacancy list rendered by script; berneykb.ch 502) |
| Banque Havilland | 2026-12-31 | manual (connection reset for plain clients) |
| Golden Ocean Group | 2026-12-31 | manual (502 through the proxy) |
| FundRock | 2026-12-31 | already in registry (careers page lists Apex Group openings; Apex Group is live) |
| Hauck Aufhäuser Lampe Luxembourg | 2026-12-31 | manual (redirects to Bethmann Bank site, no Luxembourg vacancy list) |
| Analysys Mason | 2026-12-31 | live (SmartRecruiters, 8 postings kept, 6 in scope) |
| RBB Economics | 2026-12-31 | manual (no vacancy list, spontaneous-application form only) |
| Europe Economics | 2026-12-31 | manual (429 to plain clients) |
| London Economics | 2026-12-31 | manual (no careers page, 404) |
| Dealogic | 2026-12-31 | manual (ION Group job search rendered by script) |
| Mergermarket | 2026-12-31 | manual (ION Group job search rendered by script) |
| Pitchbook | 2026-12-31 | manual (403 to plain clients) |
| LEK Consulting | 2026-12-31 | live (tal.net Atom feed, 6 postings kept, 6 in scope) |
| Alix Partners | 2026-12-31 | already in registry (AlixPartners) |
| Huron Consulting | 2026-12-31 | already in registry (Huron) |
| Accuracy Consulting | 2026-12-31 | already in registry (Accuracy) |
| Efficio | 2026-12-31 | manual (no vacancy list on careers page) |
| Stout Risius Ross | 2026-12-31 | already in registry (Stout) |
| Ernst Young Parthenon | 2026-12-31 | already in registry (EY) |
| Houlihan Lokey Financial Advisory | 2026-12-31 | already in registry (Houlihan Lokey) |
| NERA Economic Consulting | 2026-12-31 | already in registry (jobs on Marsh McLennan portal, tracked) |
| Broadstone | 2026-12-31 | manual (Salesforce Sites recruit page, no feed) |
| Allsop | 2027-01-01 | manual (503 to non-browser clients) |
| Ocean Tomo | 2027-01-01 | manual (403 to non-browser clients) |
| Amber Infrastructure | 2027-01-01 | manual (no vacancy list or ATS link on the careers page) |
| Cube Infrastructure | 2027-01-01 | manual (static careers page, no vacancy list) |
| Starwood Capital | 2027-01-01 | manual (script-rendered open-positions page, no feed) |
| Tishman Speyer | 2027-01-01 | manual (403 to non-browser clients) |
| Hines | 2027-01-01 | manual (403 to non-browser clients) |
| Bank Cler | 2027-01-01 | manual (no vacancy list or feed on the careers pages) |
| St Galler Kantonalbank | 2027-01-01 | already in registry (St. Galler Kantonalbank, sitemap live) |
| Banque Cantonale du Valais | 2027-01-01 | manual (careers URLs 404, no vacancy list) |
| Navigator Gas | 2027-01-01 | manual (Emply portal rendered by script, no feed) |
| Vortexa | 2027-01-01 | manual (Workable account vortexa-ltd, API answered 429 all evening; retry) |
| Vistra | 2027-01-01 | live (SuccessFactors sitemap, target-city pages only; 2 roles seen, 0 in scope) |
| Intertrust Group | 2027-01-01 | manual (403 to non-browser clients) |
| TMF Group | 2027-01-01 | manual (Avature listing has no location, ~147 roles worldwide) |
| Link Group | 2027-01-01 | manual (now MUFG Pension & Market Services, Oracle HCM site, see MUFG) |
| Praxis IFM | 2027-01-01 | manual (Teamtailor widget loaded by script, no public feed) |
| Prelios | 2027-01-01 | manual (PeopleHR job board rendered by script) |
| doValue | 2027-01-01 | manual (site redirect loop / 502 to plain clients) |
| Intrum | 2027-01-01 | live (Workday, 15 postings, 0 in scope; mostly Nordic) |
| Hoist Finance | 2027-01-01 | manual (no vacancy list on the country career pages) |
