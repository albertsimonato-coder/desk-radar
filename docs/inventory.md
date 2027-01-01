# Source inventory

Live inventory taken on 2026-10-23 with plain HTTP requests (no browser). "Live" means the
adapter was verified end to end against the real endpoint; the posting count is what the
endpoint reported that day.

## Live sources (55)

| Company | ATS | Config | Postings | Notes |
|---|---|---|---|---|
| Bank of America | workday | `ghr` / wd1 / `Lateral-EMEA` | 74 | US lateral site is `Lateral-US` (~2000). Campus roles are on campus.bankofamerica.com, not Workday. |
| Barclays | workday | `barclays` / wd3 / `External_Career_Site_Barclays` | 717 | |
| BP Trading | workday | `bpinternational` / wd3 / `bpCareers` | 292 | Whole-of-BP board. |
| Citi | workday | `citi` / wd5 / `2` | 2000 (capped) | Workday stops counting at 2000; add `applied_facets` by country if this becomes a problem. |
| Deutsche Bank | workday | `db` / wd3 / `DBWebsite` | 1145 | |
| Euronext | workday | `hrhub` / wd3 / `Euronext_Career_Page` | 150 | Shared tenant. |
| Flow Traders | greenhouse | board `flowtraders` | 47 | Fixture source for the tests. |
| Gunvor | workday | `gunvor` / wd3 / `Gunvor_Careers` | 35 | Rebranding to Centalion. Fixture source for the tests. |
| IMC | greenhouse | board `imc` | 168 | |
| Jane Street | greenhouse | board `janestreet` | 220 | |
| Julius Baer | workday | `juliusbaer` / wd3 / `External` | 179 | |
| Lombard Odier | workday | `lombardodier` / wd3 / `Lombard_Odier_Careers` | 65 | |
| LSEG | workday | `lseg` / wd3 / `Careers` | 670 | |
| Man Group | greenhouse | board `mangroup` | 61 | |
| Moelis | workday | `moelis` / wd1 / `Experienced-Hires` | 36 | Campus hiring is on moelis-careers.tal.net. |
| Optiver | greenhouse | board `optiverus` | 169 | The `optiver` board exists but is empty. |
| PJT Partners | workday | `pjtpartners` / wd1 / `Careers` | 55 | |
| Point72 | greenhouse | board `point72` | 212 | |
| Shell Trading | workday | `shell` / wd3 / `ShellCareers` | 139 | |
| TP ICAP | workday | `tp` / wd107 / `TP-ICAP` | 110 | |
| Trafigura | workday | `trafigura` / wd3 / `TrafiguraCareerSite` | 71 | |
| Vitol | smartrecruiters | company `Vitol` | 35 | |
| Mediobanca | custom (`intervieweb`) | feed discovered from mediobanca.com/it/lavora-con-noi/posizioni-aperte.html | 23 | In-recruiting (Intervieweb) JSON feed; Milan, Madrid, Paris, London roles. |
| Intesa Sanpaolo | sitemap (RSS) | jobs.intesasanpaolo.com/sitemap.xml (an RSS feed) | 322 | SuccessFactors; title, link and location straight from the feed, no page fetches. |
| UniCredit | sitemap (paginated index) | careers.unicredit.eu/en_GB/jobsuche/SearchJobs/?jobOffset=N | ~560 | BeeSite portal; 15 per page, JSON-LD on job pages, backfilled 150 per run. |
| Banca Sella | workday | `sellagroup` / wd3 / `ID01` | 38 | Found via join.sellagroup.eu. |
| Macquarie Group | sitemap (listing only) | recruitment.macquarie.com/en_US/careers/SearchJobs | ~580 | Avature; title, office, date, category read from the listing pages (`fetch_pages: false`), job pages never opened. |
| Pemberton Asset Management | ashby | board `pemberton` | 3 | |
| Fasanara Capital | workable | account `fasanara` | 8 | |
| MUFG | workday | `mufgub` / wd3 / `MUFG-Careers` + `Country` facet | 68 | Global board ~680. |
| TD Securities | workday | `td` / wd3 / `TD_Bank_Careers` + `jobFamilyGroup` (TD Securities) + country facet | 10 | Whole-of-TD board ~1800. |
| Standard Chartered | sitemap | jobs.standardchartered.com/sitemap.xml, city-prefixed URLs only | ~40 of 1200 | SuccessFactors; JSON-LD on job pages. |
| Wells Fargo | sitemap (job XML feed) | wellsfargojobs.com/en/jobs/xml/ | ~1600 (11 in scope) | One 15 MB request per run. |
| Onyx Capital Group | workable | account `onyx-capital-group` | 7 | Graduate Trader / Graduate Quant Analyst roles. |
| Trading 212 | ashby | board `trading212` | 53 | Mostly Sofia; London roles classified by rules. |
| Glencore | custom (`glencore`) | JSON API behind glencore.com/en/careers/jobs | 353 | Workday feed re-published by Glencore's own site. |
| Nomura | sitemap | careers.nomura.com/sitemap.xml, 507 job pages | 507 | SuccessFactors; no JSON-LD, title/location from page metadata. Campus on nomuracampus.tal.net stays manual. |
| Société Générale | sitemap | careers.societegenerale.com/sitemap.xml | ~660 | JSON-LD on every job page, includes 2027 programmes. |
| Marex | sitemap (index page) | marex.com/careers/career-opportunities | 85 | Server-rendered listing; title/location from meta description. |
| Cargill | sitemap | careers.cargill.com/sitemap.xml | ~1300 | JSON-LD; worldwide, backfilled 150 pages per run. |
| Eurex / Deutsche Börse | sitemap | careers.deutsche-boerse.com/sitemap.xml | 181 | JSON-LD; covers Clearstream. |
| Jump Trading | greenhouse | board `jumptrading` | 95 | Added 2026-10-23. |
| Qube Research & Technologies | greenhouse | board `quberesearchandtechnologies` | 194 | Added 2026-10-23. London/Paris heavy, 2027 graduate roles. |
| Squarepoint Capital | greenhouse | board `squarepointcapital` | 92 | Added 2026-10-23. |
| DRW | greenhouse | board `drweng` | 163 | Added 2026-10-23. |
| Tower Research Capital | greenhouse | board `towerresearchcapital` | 101 | Added 2026-10-23. |
| Virtu Financial | greenhouse | board `virtu` | 48 | Added 2026-10-23. |
| Akuna Capital | greenhouse | board `akunacapital` | 39 | Added 2026-10-23. |
| Mako | greenhouse | board `mako` | 4 | Added 2026-10-23. |
| GSA Capital | greenhouse | board `gsacapital` | 13 | Added 2026-10-23. |
| Schonfeld | greenhouse | board `schonfeld` | 68 | Added 2026-10-23. |
| AQR | greenhouse | board `aqr` | 57 | Added 2026-10-23. |
| TransMarket Group | greenhouse | board `transmarketgroup` | 18 | Added 2026-10-23. |
| Keyrock | ashby | board `keyrock` | 8 | Added 2026-10-23. |
| Quadrature Capital | greenhouse | board `quadraturecapital` | 3 | Added 2026-10-23. |

## Identified, adapter not built yet (set `active: false`)

| Company | ATS | Plan |
|---|---|---|
| EY | SAP SuccessFactors (careers.ey.com) | 9,000+ job pages worldwide without JSON-LD; needs a title/URL filter before it is worth crawling. |
| Pictet | Old-style SuccessFactors portal (career012.successfactors.eu, company `banquepict`), JavaScript only | Needs browser |
| ExxonMobil | SAP SuccessFactors (jobs.exxonmobil.com) | Sitemap empty. |

## Manual (blocked, bespoke, or portal not identified)

| Company | What was found | Difficulty |
|---|---|---|
| UBS | jobs.ubs.com and ubs.com/careers return 403 to non-browser clients | Needs browser |
| Jefferies | Both experienced and campus hiring run on jefferies.tal.net (the Workday tenant is not used publicly) | Medium: tal.net board scrape |
| HSBC | mycareer.hsbc.com (Avature); per-locale sitemaps exist but list no job pages | Hard |
| Goldman Sachs | higher.gs.com, bespoke JS portal | Hard |
| JPMorgan | Oracle Recruiting Cloud (jpmc.fa.oraclecloud.com) | Medium: Oracle has a JSON API, could be a later adapter |
| Morgan Stanley | Eightfold | Medium: Eightfold has a JSON API |
| Millennium | Eightfold (mlp.eightfold.ai) | Medium |
| BNP Paribas, BGL BNP Paribas | group.bnpparibas returns 403; BGL careers URLs 404 | Needs browser |
| Natixis CIB | recrutement.natixis.com is a JavaScript app with no feed or sitemap | Needs browser |
| Crédit Agricole CIB | Talentsoft/Cegid (jobs.ca-cib.com) | Medium: try sitemap |
| Banca Monte dei Paschi di Siena | Taleo career section (lavoraconnoi.mps.it); the list is loaded by Taleo's internal joblist.ajax POST, ~20 openings | Medium: replicate the AJAX call |
| EIB, EIF | PeopleSoft eRecruitment | Hard |
| Banque de Luxembourg | Portal not identified | Unknown |
| Peel Hunt, Citadel, Citadel Securities, StoneX | 403 to non-browser clients (Citadel's job pages are also blocked; their sitemap only lists articles) | Needs browser |
| Bregal Milestone | No careers page on the site | n/a |
| ADM, Centerview, Rothschild & Co | JS-rendered careers pages, ATS not visible in the source; sitemaps hold no job pages | Unknown |
| Dare, Vela Trading, Mercuria | Connection/TLS errors from this client | Retry from GitHub runner |
| Louis Dreyfus | `ldc.wd3.myworkdayjobs.com` answers 401 on guessed sites | Medium |
| Evercore | `evercore.wd1.myworkdayjobs.com` answers 401; campus on tal.net | Medium |
| Houlihan Lokey | `hl.wd1` / `External` answers but lists one role; main site unknown | Medium |
| Lazard | Oracle Recruiting Cloud (professionals) + lazard-careers.tal.net (campus) | Medium |
| Perella Weinberg | tal.net job board | Medium |
| ICE | iCIMS/Jibe front end (careers.ice.com); sitemap.xml answers AccessDenied | Medium |
| TotalEnergies Trading | Avature | Hard |

## How the inventory was done

1. Guessed Greenhouse boards straight against `boards-api.greenhouse.io`.
2. Fetched each careers page (and one level of job-ish links) and grepped the source for
   `myworkdayjobs.com`, `greenhouse.io`, `lever.co`, `smartrecruiters.com`, `ashbyhq.com`,
   `oraclecloud.com`, `successfactors`, `avature`, `eightfold`, `tal.net`, `taleo`, `workable`.
3. For every Workday hit, called the CXS `jobs` endpoint to confirm it answers 200 with a
   `jobPostings` array. Workday returns 422 for a wrong site name and 406 for the bare tenant
   root, so a site name must come from the employer's own page.

## Added on 2026-10-23 (second phase)

- Adapters: Lever, SmartRecruiters, Ashby, Workable, sitemap + JSON-LD (with HTML index pages
  and a metadata fallback), and a `custom` adapter for Glencore's JSON API.
- Lever: none of the seed or extra finance employers probed use Lever; the test fixture is a
  generic public board (Palantir) so the adapter stays covered.
- The extra employers were found by probing public Greenhouse/Ashby boards for market makers,
  prop shops and quant funds with London or European desks. Remove any you do not want from
  `companies.yaml`.

## Added on 2026-10-23 (Italian banks)

Mediobanca, Intesa Sanpaolo, UniCredit and Banca Sella are live (see table). Monte dei Paschi
stays manual (Taleo). New adapter features for them: RSS feeds (`rss_url`), offset-paginated
listing pages (`index_url_pattern`), and the `intervieweb` custom kind.

## Added on 2026-10-25 (wishlist batch)

Live check with plain HTTP requests; "in scope" = rows kept after the profile scope filter on
the day of adding (GB/IT/LU/CH/FR/IE, no experienced, no summer internships).

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| PIMCO | workday | `pimco` / wd1 / `pimco-careers` | 182 | 7 | |
| Blackstone | workday | `blackstone` / wd1 / `Blackstone_Careers` | 147 | 5 | Experienced hires. |
| Blackstone Campus | workday | `blackstone` / wd1 / `Blackstone_Campus_Careers` | 26 | 2 | Internships / analyst programmes. |
| BlackRock | workday | `blackrock` / wd1 / `BlackRock_Professional` | 291 | 10 | Campus hiring is on careers.blackrock.com (Radancy), not on this board. |
| Apollo | workday | `athene` / wd5 / `apollo_careers` | 54 | 9 | Shared Athene tenant. |
| The Carlyle Group | workday | `carlyle` / wd1 / `Carlyle` | 72 | 5 | |
| Ardian | workday | `ardian` / wd103 / `ardiancareers` | 67 | 5 | Many stages (summer-type internships) dropped by scope. |
| Castleton Commodities International | workday | `osv-cci` / wd1 / `ccicareers`, `cxs_tenant: osv_cci` | 12 | 3 | The API path uses an underscore while the host uses a hyphen. |
| ICE | custom `jibe` | host careers.ice.com | 341 | 9 | iCIMS Jibe: `/api/jobs` only answers after the `/jobs` page set the session cookie. |
| Susquehanna (SIG) | custom `jibe` | host careers.sig.com | 286 | 54 | Dublin office. |
| RBC | custom `phenom` | jobs.rbc.com, en_ca/ca, country filter | 26 | 8 | Phenom `/widgets` refineSearch API, countries filtered server-side. |
| Brevan Howard | custom `phenom` | careers.brevanhoward.com, en_gb/gb | 27 | 1 | |
| Mizuho EMEA | sitemap | careers.mizuhoemea.com/sitemap.xml | 32 | 6 | SuccessFactors. Mizuho Americas is Workday `mizuho` / wd1 / `MizuhoAmericas` (119), out of geography. |
| ExxonMobil | sitemap (rss_url) | jobs.exxonmobil.com/sitemap.xml | 508 | 27 | The file is a Google-Jobs RSS feed (6 MB); priority 2. |
| Capgemini | custom `capgemini` | wp-json/llm/v1/jobs, 8 country codes | ~600 | 0 | Almost everything is IT and dropped by scope; priority 2. |
| Chevron | manual | careers.chevron.com (Eightfold) | | | Eightfold JSON API answers 404 for this tenant. |
| Capula | manual | careers.capula.com (Hireserve) | | | AWS WAF browser challenge. |

## Added on 2026-10-26 (wishlist batch: banks, boutiques, valuation firms, fund administrators)

Inventory with plain HTTP requests (no browser available that day). "Postings" is what the
source returned; "In scope" is what survived the country / function / employment-type filter.
Three new custom kinds were added for this batch: `bamboohr`, `oracle` (Oracle HCM Cloud
recruiting sites) and `wordpress` (jobs published as a WordPress post type over the REST API).

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Lloyds Banking Group | workday | `lbg` / wd3 / `LBG_Careers` | 70 | 18 | Experienced hires only; campus programmes are elsewhere. |
| Santander CIB | workday | `santander` / wd3 / `SantanderCareers` | 1078 | 487 | Group-wide board (retail, all countries); 6 London rows. |
| BBVA | workday | `bbva` / wd3 / `BBVA` | 618 | 396 | Mostly Mexico and Spain; unknown-country rows are kept by the scope rule. |
| ING | sitemap | careers.ing.com/sitemap.xml, target-city `/en/job/<city>/` URLs | ~700 (9 in target cities) | 9 | Radancy; JSON-LD with datePosted. |
| Nordea | sitemap | careers.nordea.com/sitemap.xml, target cities + the four Nordic head offices | 159 (38 opened) | 0 | SuccessFactors; no London role today. The head-office cities keep the pattern matching something, otherwise the adapter reports an error. |
| Koch Minerals & Trading | sitemap (listing only) | koch.avature.net SearchJobs/Minerals, `fetch_pages: false` | 8 | 0 | Wishlist name "Koch Supply & Trading". London roles today are trade support, middle office and IT, all dropped by the function filter. |
| LionTree | greenhouse | board `liontree` | 3 | 0 | US roles only today. |
| Guggenheim Securities | workday | `guggenheim` / wd1 / `Guggenheim_Partners` | 5 | 1 | US board; Guggenheim Investments is `guggenheiminvestment` / wd5 / `External` (24). |
| Panmure Liberum | custom `bamboohr` | subdomain `panmure` | 3 | 2 | Incl. the entry-level expression of interest. No posting date. |
| Kroll | sitemap | careers.kroll.com/en/sitemap.xml, target-city `/en/job/<city>/` URLs | 350 (34 in target cities) | 8 | Valuation / portfolio-valuation analyst roles in London, Milan, Paris, Luxembourg. JSON-LD without datePosted (backfilled over the next runs). |
| BDO | sitemap | careers.bdo.co.uk/sitemap.xml, London URLs only | 199 (91 London) | 4 so far | Radancy; 60 pages per run, the rest follows tomorrow. |
| Forvis Mazars | workday | `forvismazarsuk` / wd107 / `FM_1`, locale en-GB | 188 | 43 | UK board; treasury advisory, valuations, deals. |
| S&P Global | workday | `spgi` / wd5 / `SPGI_Careers` | 321 | 33 | Wishlist name "S&P Global Portfolio Valuations"; whole group. |
| Lincoln International | greenhouse | board `lincolninternational` | 5 | 5 | M&A analyst/associate roles; apply links go to lincolninternational.com/greenhouse/. |
| Aztec Group | workday | `aztecgroup` / wd103 / `External` | 28 | 10 | |
| Langham Hall | sitemap (listing only) | langhamhall.com/apply/current-vacancies, `fetch_pages: false` | 7 | 0 | Hong Kong, Singapore, New York today. No posting date. |
| Alter Domus | sitemap | careers.alterdomus.com/sitemap.xml, target-city URLs | 221 (37 in target cities) | 7 | Radancy; JSON-LD. |
| IQ-EQ | custom `wordpress` | iqeq.com/careers/wp-json/wp/v2, type `vacancy`, taxonomies `vacancy_location` / `department` | 110 | 4 | Location is country-level (United Kingdom, Luxembourg...), so the city stays empty. |
| Apex Group | workday | `theapexgroup` / wd3 / `apexgroupcareers` | 1085 | 11 | |
| Citco | custom `oracle` | host fa-euxc-saasfaprod1.fa.ocs.oraclecloud.com, site `CX_1` | 536 | 20 | Dublin and London fund-services roles; some requisitions have no location. |
| Ocorian | sitemap | ocorian.com/sitemap.xml, `/job/` URLs | 53 | 2 | Drupal; JSON-LD. |
| JTC | custom `wordpress` | jtcgroup.com/wp-json/wp/v2, type `job`, taxonomies `location` / `job_department` | 56 | 9 | Office names like "Jersey - St Helier" are not target cities; applications go to a Cornerstone portal. |

Manual (no feed reachable without a browser):

| Company | What was found | Difficulty |
|---|---|---|
| ENEL | Avature portal; the SearchJobs page is an empty client-rendered shell, no sitemap, no feed. | Needs a browser or the Avature XHR endpoint. |
| NatWest Markets | jobs.natwestgroup.com answers 403 to every non-browser request. | Bot protection. |
| Rabobank | rabobank.jobs answered 403 "Tijdelijk niet beschikbaar" all day. | Retry the inventory. |
| Alvarez & Marsal | alvarezandmarsal.com answers 403; no Workday/iCIMS tenant found by guessing. | Needs a browser to see the job-search XHR. |
| Grant Thornton (UK) | Job pages carry JSON-LD but are not in the sitemap; the job search is a JavaScript app with no visible API. | Needs a browser. |
| RSM UK | AEM site, job search rendered client-side. | Needs a browser. |
| Crowe UK | crowe.com answers 403. | Bot protection. |
| Valuation Research Corporation | ADP Workforce Now portal. | JavaScript only; tiny London office. |
| Robey Warshaw, Zaoui & Co, Ondra Partners | No careers page or job feed (Robey Warshaw and Ondra sites did not answer). | Headhunter-driven hiring. |

## Added on 2026-11-03 (evening routine)

First 20 rows of `backlog.md` (tier 1: valuation, transaction services, M&A advisory); the wishlist had no new rows. Plain HTTP only. "Postings" is what the source returned; "In scope" is what survived the country / function / employment-type filter.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Deloitte UK | sitemap (listing only) | apply.deloitte.co.uk/UKCareers/SearchJobs, 20 per page, `fetch_pages: false` | ~594 | 3 | Avature; title, office, service line and date from the listing. Mostly non-finance roles. |
| KPMG UK | sitemap | experienced.kpmgcareers.co.uk/sitemap.xml, London URLs only | 121 London (190 total) | 0 so far | SuccessFactors; 60 pages opened per run, 61 left for tomorrow. Graduate vacancies are on www.kpmgcareers.co.uk (not read). |
| KPMG Italia | sitemap | careers.kpmg.it/sitemap.xml | 222 | 27 so far | SuccessFactors; 140 pages left for the next runs. |
| KPMG Luxembourg | sitemap | careers.kpmg.lu/sitemap.xml | 54 | 18 | SuccessFactors. |
| Deloitte Luxembourg | sitemap | jobs.deloitte.lu/sitemap.xml | 82 | 19 | SuccessFactors; 3 pages left for the next run. |
| Evelyn Partners | smartrecruiters | company `EvelynPartners` | 17 | 9 | |
| Stout | workday | `stout` / wd5 / `Stout-Careers` | 41 | 2 | Mostly US roles. |
| Alantra | workday | `alantra` / wd3 / `Alantra` | 51 | 3 | |

Manual (no feed reachable without a browser):

| Company | What was found | Difficulty |
|---|---|---|
| PwC UK, PwC Italia, PwC Luxembourg | pwc.co.uk, pwc.com and pwc.lu answer 403 to plain clients. | Bot protection. |
| Teneo, Clearwater International | teneo.com and clearwatercf.com answer 403. | Bot protection. |
| Deloitte Italia | Avature portal deloittecm.avature.net shared with Greece and others; 418 roles, 6 per page, no location in the listing. | Could be done with ~70 requests per run plus job pages; not worth it blind. |
| FTI Consulting | Coveo JavaScript search; jobs.fticonsulting.com not reachable. | Needs a browser. |
| AlixPartners | Client-rendered job search; no ATS link in page source, no job URLs in sitemaps. | Needs a browser. |
| Accuracy | Openings embedded from app-accuracy.bc.direct (JavaScript app). | Needs a browser or the app's XHR. |
| Eight Advisory | eight-advisory.com fails the TLS handshake (unrecognized name). | Retry later. |
| Interpath Advisory | Workable account `interpath-advisory` exists, but Workable answered 429 (Retry-After ~24h) to this egress IP. | Retry tomorrow and switch to `workable`. |
| Oaklins | Network of independent firms; no central vacancy list. | Per-member-firm sites. |

## Added on 2026-11-04 (evening routine)

First 20 processable rows of `backlog.md` (tier 1 rows 1-18 and Berenberg, plus KKR from tier 2); the wishlist had no new rows. Deutsche Numis, Greenhill (Mizuho) and Natixis Partners are already covered by the Deutsche Bank, Mizuho EMEA and Natixis entries and did not use a slot. Plain HTTP only. "Postings" is what the source returned; "In scope" is what survived the country / function / employment-type filter.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| William Blair | greenhouse | board `williamblair` | 48 | 3 | Mostly Chicago and New York; 6 London roles, 3 in scope. |
| Piper Sandler | workday | `pipersandler` / wd501 / `Piper_Sandler_Careers` | 51 | 9 | Mostly US; data centre wd501 is on the company page. |
| Harris Williams | workday | `pnc` / wd5 / `HarrisWilliams` | 13 | 7 | PNC's tenant; 2027 M&A associate hiring. |
| Stifel | sitemap | careers-stifel.icims.com/sitemap.xml | ~143 | 0 so far | iCIMS; 60 pages opened per run, 83 left, mostly US. SmartRecruiters company `stifel` is a stale 2016 posting. |
| Berenberg | sitemap (listing) | careers.berenberg.com/search-our-jobs | 48 | 10 | Concrete CMS; the sitemap is stale (404s), so the listing page is harvested; JSON-LD on job pages. |

Manual (no feed reachable without a browser):

| Company | What was found | Difficulty |
|---|---|---|
| DC Advisory, Baird, Raymond James | dcadvisory.com, bairdcareers.com and raymondjames.com answer 403 to plain clients. | Bot protection. |
| Cavendish | Hand-made WordPress vacancy pages (2 roles), no feed. | Small; re-check by hand. |
| Arma Partners | Vacancies page says none open. | Email applications. |
| Fenchurch Advisory, Equita, Vitale & Co | No vacancy list, applications by email. | No public feed. |
| Fineurop Soditic, Klecha & Co | Sites fail TLS or proxy (502) from this egress. | Retry later. |
| Ethica Group, Intermonte | No careers page found. | Parent / LinkedIn hiring. |
| Banca Akros | Banco BPM Intervieweb spontaneous-application form only; the vacancy feed key is not public. | Needs the feed key or a browser. |
| Banca Profilo | One teaser card (Junior Private Banker) and a form. | Small. |
| KKR | Greenhouse embed on kkr.com/careers/career-opportunities, board token not in the page source (`for=stage`). | Needs a browser. |

## Added on 2026-11-05 (evening routine)

First 20 rows of `backlog.md` (tier 2, TPG to Triton Partners); tier 1 was empty and the wishlist had no new rows. Plain HTTP only. "Postings" is what the source returned; "In scope" is what survived the country / function / employment-type filter (the run log figure).

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| TPG | greenhouse | board `tpgcareers` | 19 | 0 | Fort Worth, New York, remote. |
| Bain Capital | workday | `baincapital` / wd1 / `External_Public` | 31 | 1 | |
| EQT | greenhouse | board `eqtpartners` | 13 | 2 | Mostly Stockholm; 3 London roles. |
| Permira | greenhouse | board `permiraexternalprivate` | 7 | 1 | EU-hosted job pages. |
| PAI Partners | sitemap | careers.paipartners.com/sitemap.xml | 42 open | 5 | Recruitee; `closed-` slugs excluded; Paris internships. |
| Partners Group | sitemap | jobs.partnersgroup.com/sitemap.xml | 79 | 11 | SuccessFactors; target-city slugs only (Zug, Zurich, London, Luxembourg, Milan, Paris, Dublin, Geneva). |
| Intermediate Capital Group (ICG) | workday | `icg` / wd3 / `external_careers` | 15 | 2 | |
| Triton Partners | workday | `tritonpartners` / wd3 / `External` | 5 | 0 | |

Manual (no feed reachable without a browser):

| Company | What was found | Difficulty |
|---|---|---|
| CVC Capital Partners | No careers page on cvc.com; CVC Credit Partners Workable account answers 429 and shows no openings. | Retry Workable later. |
| Cinven, Hg, Investindustrial, Charterhouse, Alpha Private Equity | No vacancy list, feed or ATS link on their sites (careers pages 404 or editorial only). | No public feed. |
| Advent International | Site answers 403 to plain clients. | Bot protection. |
| Warburg Pincus | ClearCompany portal is JavaScript only; main site 403. | Needs a browser. |
| Bridgepoint | SmartRecruiters company `Bridgepoint` has 0 postings; site behind a bot challenge. | Switch to `smartrecruiters` when it fills. |
| Eurazeo | JobTeaser / Cornerstone flow. | Needs a browser. |
| Clessidra, Ambienta | /lavora and /careers pages have no job list (form only). | No public feed. |

## Added on 2026-11-06 (evening routine)

First 20 rows of `backlog.md` (tier 2, Nordic Capital to HPS Investment Partners); tier 1 was empty and the wishlist had no new rows. Plain HTTP only. "Postings" is what the source returned; "In scope" is what survived the country / function / employment-type filter (the run log figure).

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Nordic Capital | sitemap (RSS) | career.nordiccapital.com/jobs.rss | 4 | 0 | Teamtailor; feed read directly. Frankfurt / Stockholm internships. |
| General Atlantic | greenhouse | board `generalatlantic` | 14 | 0 | |
| Brookfield | workday | `brookfield` / wd5 / `brookfield` | 142 | 7 | Whole-of-Brookfield board. |
| Antin Infrastructure Partners | sitemap (RSS) | antininfrastructurepartners-1655458195.teamtailor.com/jobs.rss | 1 | 0 | Teamtailor; feed read directly. |
| Tikehau Capital | smartrecruiters | company `tikehaucapital` | 1 | 1 | |
| HPS Investment Partners | greenhouse | board `hpsinvestmentpartners` | 1 | 0 | |

Manual (no feed reachable without a browser):

| Company | What was found | Difficulty |
|---|---|---|
| Oaktree Capital Management | Workday `oaktree` / wd1 / `Oaktree`, 52 roles. The workday adapter takes the first bullet field as the job id, which is the country here, so every posting collapses to 2. | Adapter fix: derive id from the path when bullet fields repeat; then switch to `workday`. |
| Hayfin Capital Management | Workable account `hayfin-capital-management` (~5 London roles); Workable answered 429 to every request tonight. | Retry the `workable` adapter later. |
| Silver Lake | silverlake.com 403; Greenhouse page `silverlakecareerpage` is a talent-database form, boards API 404. | Bot protection / no list. |
| Ares Management, 3i Group, Blue Owl | Sites answer 403 to plain clients; no ATS link visible. | Bot protection. |
| Thoma Bravo | Careers page has no ATS link or job list. | No public feed. |
| Inflexion, Livingbridge, ECI Partners, Montagu, Astorg | Careers URLs 404; no ATS link on the sites. | No public feed. |
| LDC | Editorial careers page, applications by email. | No public feed. |
| Arcmont Asset Management | arcmontam.com fails through the proxy. | Retry later. |

## Added on 2026-11-07 (evening routine)

First 20 rows of `backlog.md` (tier 2, Sixth Street to StepStone Group); tier 1 was empty and the wishlist had no new rows. Plain HTTP only. "Postings" is what the source returned; "In scope" is what survived the country / function / employment-type filter (the run log figure).

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Sixth Street | workday | `sixthstreet` / wd1 / `sixthstreetcareers` | 18 | 0 | Mostly Dallas / US. |
| Apax Partners | lever | company `apax` | 0 | 0 | Board exists, empty tonight. |
| Pantheon | greenhouse | board `pantheonpublic` | 7 | 1 | The `pantheon` slug is an unrelated company. |
| HarbourVest | workday | `harbourvest` / wd5 / `HVP` | 77 | 6 | |
| LGT Capital Partners | workday | `lgtcp` / wd502 / `lgtcpcurrentvacancies` | ~20 | 8 | Pfäffikon, Dublin, London. |
| Capital Dynamics | greenhouse | board `capitaldynamicsag` | 10 | 1 | |
| Hamilton Lane | workday | `hamiltonlane` / wd108 / `search` | 50 | 5 | |
| StepStone Group | greenhouse | board `stepstone` | 62 | 1 | Board embedded on the careers page; London, Zurich, Dublin programmes. |

Manual (no feed reachable without a browser):

| Company | What was found | Difficulty |
|---|---|---|
| Golub Capital | Site 403; Workday tenant `golub` (wd1) exists but the site name is unknown (422 on guesses). | Bot protection / site name. |
| Coller Capital | Teamtailor `jobs.rss` answers 200 but is empty, so the sitemap adapter errors. | Switch to `sitemap` with `rss_url` when roles appear. |
| Unigestion | Join page has an application form only. | No public feed. |
| NB Renaissance | No vacancy list; only a Neuberger Berman Workday tenant link (`nb`, wd1, site unknown). | No public feed. |
| Fondo Italiano d'Investimento, Quadrivio Group, Wise Equity, Xenon Private Equity, Tamburi Investment Partners | No careers page or job list (404, editorial or spontaneous-application page only). | No public feed. |
| F2i, Mandarin Capital Partners, Green Arrow Capital | Sites unreachable through the proxy (F2i only via f2isgr.it, no careers page). | Retry later. |

## Added on 2026-11-08 (evening routine)

Rest of tier 2 (Vista Equity Partners to CDP Equity) was added; the eleven tier-3 corporate rows (Eni, Leonardo, Stellantis, Ferrari, Prada Group, EssilorLuxottica, Pirelli, TIM, A2A, Snam, Terna) were then removed again at the user's request (finance roles inside corporates are out of scope; only M&A and investment banking wanted). Tier 3 of `backlog.md` is dropped.

Manual (no feed reachable without a browser):

| Company | What was found | Difficulty |
|---|---|---|
| Vista Equity Partners, Searchlight Capital, Epiris | Sites answer 403 to plain clients. | Bot protection. |
| Francisco Partners | Careers link is a Getro job board covering portfolio companies, JavaScript app. | No public feed. |
| Stirling Square, Exponent Private Equity, AnaCap, Pollen Street | No careers page or job list (404). | No public feed. |
| CDP Equity | cdp.it behind a Radware bot challenge. | Bot protection. |

## Added on 2026-11-09 (evening routine)

First 20 rows of `backlog.md` (tier 4, BNY to Investec); tiers 1-3 were empty and the wishlist had no new rows. Plain HTTP only. "Postings" is what the source returned before scope (approximate where noted); "In scope" is the run-log figure.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| BNY | custom (oracle) | `eofe.fa.us2.oraclecloud.com` / `CX_3001` | 21 | 21 | Oracle HCM REST API. |
| State Street | workday | `statestreet` / wd1 / `Global`, Location_Country facet | ~118 | 14 | Of ~1160 worldwide. |
| Northern Trust | workday | `ntrs` / wd1 / `northerntrust`, locationCountry facet | ~107 | 34 | Mostly Limerick. |
| Scotiabank | sitemap (rss_url) | sitemap.xml is an RSS feed; London|Dublin links | 43 | 13 | 1293 items worldwide, mostly Canada. |
| CIBC | workday | `cibc` / wd3 / `search`, Country facet | 2 | 0 | Technology / legal roles dropped by scope. |
| BMO Capital Markets | workday | `bmo` / wd3 / `External`, Country facet | 0 | 0 | No role in the six countries tonight (board is Canada/US only). |
| ANZ | sitemap | `careers.anz.com` sitemap, target-city pages | ~4 | 1 | London pages. |
| Commerzbank | sitemap | `jobs.commerzbank.com` sitemap (jobad) | 60 opened of 472 | 5 | 380 pages left for later runs. |
| Danske Bank | custom (oracle) | `ejqi.fa.ocs.oraclecloud.eu` / `CX_1001` | 120 | 0 | Nordic and India roles, all out of scope tonight. |
| DNB | sitemap | `jobb.dnb.no` sitemap, target cities + Oslo | 2 | 0 | Norwegian roles only. |
| ABN AMRO | sitemap | `werkenbijabnamro.nl/sitemap.vacancy.xml` | 40 opened of ~140 | 11 | 102 pages left; mostly NL. |
| RBI (Raiffeisen Bank International) | sitemap | `jobs.rbinternational.com` sitemap, target cities + Wien | 36 | 0 | Vienna roles only. |
| SMBC Group EMEA | sitemap | `careersemea.smbcgroup.com` sitemap, target cities | 60 opened of ~110 | 14 | 96 pages left; London 96, Dublin 40, Paris 19 in sitemap. |

Manual (no feed reachable without a browser):

| Company | What was found | Difficulty |
|---|---|---|
| Bank of China (UK) | UK site redirects to boc.cn, bankofchina.co.uk fails TLS. | No careers page. |
| ICBC Standard Bank | Both domains answer 403 to plain clients. | Bot protection. |
| Erste Group | Vacancies are a JavaScript SAP job-board app; jobs.erstegroup.com 502 through the proxy. | No public feed. |
| SEB | Careers page only; vacancy portal unreachable (502). | No public feed. |
| KBC | Local per-country portals (kbc.be/jobs, jobs.cbc.be), Belgian roles, no feed. | No public feed. |
| Daiwa Capital Markets Europe | Careers page lists no vacancies and links to no ATS. | No public feed. |
| Investec | 403 to plain clients; rotational graduate programmes paused. | Bot protection. |

## Added on 2026-11-10 (evening routine)

First 20 rows of `backlog.md` (tier 4, Close Brothers to Raiffeisen Switzerland); tiers 1-3 were empty and the wishlist had no new rows. Plain HTTP only. "Postings" is what the source listed (approximate where noted); "In scope" is the number of rows that survived the scope filter.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Kepler Cheuvreux | sitemap (rss_url) | `keplercheuvreux.teamtailor.com/jobs.rss` | 4 | 2 | Teamtailor RSS. |
| Credem | custom (oracle) | `hczf.fa.em2.oraclecloud.com` / `CX_1` | 5+ | 5 | Oracle HCM REST API. |
| Banca Ifis | sitemap (index_urls) | `posizioniaperte.bancaifis.it`, 3 listing pages | ~30 | 20 | Own job board; title from page title, no JSON-LD. |
| illimity | workday | `illimitybank` / wd3 / `Illimity` | 1 | 1 | Only a spontaneous application tonight. |
| Vontobel | workday | `vontobel` / wd3 / `Vontobel_External_Career` | 58 | 13 | Mostly Zurich. |
| Mirabaud | sitemap (listing only) | `mirabaud.com/en/careers/job-opportunities` | 10 | 2 | Server-rendered listing, `fetch_pages: false`. |

Manual (no feed reachable without a browser):

| Company | What was found | Difficulty |
|---|---|---|
| Close Brothers | SuccessFactors portal behind the careers page; Workday guess 422. | No public feed. |
| Cantor Fitzgerald, BGC Group, Banca Mediolanum, EFG International | Sites answer 403 to plain clients. | Bot protection. |
| Tradition | Static careers page, no vacancy list or ATS link. | No public feed. |
| ODDO BHF | WordPress site, job list client-rendered; jobs subdomains 502. | No public feed. |
| Banco BPM, Banca Generali, FinecoBank, BPER Banca | Careers sections found but no ATS link, or URLs 404. | No public feed. |
| Bank Syz, Zürcher Kantonalbank | Sites unreachable through the proxy (502); ZKB shows ~60 roles on third-party boards. | Retry later. |
| Raiffeisen Switzerland | jobs.raiffeisen.ch is a JavaScript app with an empty HTML shell. | No public feed. |

## Added on 2026-11-11 (evening routine)

First 20 rows of `backlog.md` (tier 4, Banque Internationale à Luxembourg to Cboe); tiers 1-3 were empty and the wishlist had no new rows. Plain HTTP only. "Postings" is what the source listed (approximate where noted); "In scope" is the number of rows that survived the scope filter.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Quintet Private Bank | sitemap (index_urls) | `quintet.com/en-gb/your-career-at-quintet/vacancies` | 15 | 6 | Server-rendered listing grouped by office; `fetch_pages: false`. |
| Swissquote | smartrecruiters | company `Swissquote` | 35 | 7 | |
| IG Group | workday | `ig` / wd103 / `EXT_IG` | 85 | 6 | |
| CMC Markets | workday | `cmcmarkets` / wd3 / `CMC_Markets_Careers` | 76 | 5 | |
| Saxo Bank | workday | `saxobank` / wd3 / `CareeratSaxoBank` | 62 | 5 | |
| eToro | sitemap (index_urls) | `etoro.com/about/careers/` | 17 | 0 | Listing on the careers page; roles are US/Israel today. |
| CME Group | workday | `cmegroup` / wd1 / `cme_careers` | 71 | 2 | |
| Cboe | custom (phenom) | `careers.cboe.com`, en_us | ~114 | 0 | No server-side country filter added; only US roles today. |

Manual (no feed reachable without a browser):

| Company | What was found | Difficulty |
|---|---|---|
| Banque Internationale à Luxembourg | bil.com careers URLs 404, careers subdomains 502. | Portal not identified. |
| Spuerkeess | Cornerstone (csod) career site. | JavaScript only. |
| CACEIS | 412 to plain clients; careers subdomain 502. | Bot protection. |
| Bpifrance | No careers page or ATS link found. | No public feed. |
| La Banque Postale, XTB, Tradeweb, Bloomberg | Sites answer 403 to non-browser clients. | Bot protection. |
| CIC Market Solutions | Static join-us page on cic-cib.com. | No public feed. |
| Interactive Brokers | Dayforce candidate portal. | JavaScript only. |
| Plus500 | Careers URL redirects to the US home page; no list. | No public feed. |
| MarketAxess | Open-positions list loaded by JavaScript. | No public feed. |

## Added on 2026-11-12 (evening routine)

First 20 rows of `backlog.md` (tier 4, Nasdaq to Instinet; tier 5, Freepoint Commodities to Statkraft); tiers 1-3 were empty and the wishlist had no new rows. Plain HTTP only. "Postings" is what the source listed (listed in-scope plus dropped); "In scope" is the number of rows that survived the scope filter.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Nasdaq | workday | `nasdaq` / wd1 / `Global_External_Site` + `Location_Country` facet | ~175 worldwide, 10 after facet | 6 | Site name from the public Workday listing; nasdaq.com answers 403. |
| SIX Group | sitemap | `jobs.six-group.com/sitemap.xml`, city-prefixed slugs | 39 | 10 | SuccessFactors; only target-city and Swiss office pages opened. |
| EEX (European Energy Exchange) | sitemap | `career.deutsche-boerse.com/sitemap.xml`, paths `/eex/` and `/ecc/` | 20 | 9 | Same SuccessFactors site as Deutsche Börse; mostly Leipzig. |
| Freepoint Commodities | workday | `freepoint` / wd12 / `Freepoint_Commodities` | 1 | 0 | Single Stamford role today; London roles appear when open. |
| Equinor | workday | `equinor` / wd3 / `EQNR` | 17 | 1 | London Junior Deal Handler; rest Norway/Aberdeen. |
| Uniper | sitemap | `jobs.uniper.energy/sitemap.xml`, target cities + Düsseldorf | 30 | 7 | SuccessFactors, mostly German roles. |
| RWE Supply & Trading | sitemap | `jobs.rwe.com/sitemap.xml`, London, Swindon, Essen and target cities | 59 | 26 | Group-wide SuccessFactors sitemap. |
| EDF Trading | workday | `edftrading` / wd1 / `EDFTrading` | 29 | 6 | Link from the job-opportunities page; London and Paris. |
| Axpo | sitemap (RSS) | `careers.axpo.com/jobs.rss` | 71 | 29 | Teamtailor RSS feed. |
| Alpiq | sitemap (index_urls) | `alpiq.com/career/open-jobs`, 3 listing pages | 12 | 4 | Server-rendered list; `fetch_pages: false`. |
| Statkraft | smartrecruiters | company `Statkraft1` | 71 | 31 | |

Manual (no feed reachable without a browser):

| Company | What was found | Difficulty |
|---|---|---|
| London Metal Exchange | lme.com answers 403 to non-browser clients. | Bot protection. |
| Liquidnet | Job list loaded by JavaScript from a Workday custom report that answers 401. | JavaScript only. |
| Instinet | instinet.com answers 403 to non-browser clients. | Bot protection. |
| Hartree Partners | hartreepartners.com answers 403 to non-browser clients. | Bot protection. |
| Mabanaft | Now MB energy; careers pages point to a German HubSpot form site. | No public feed. |
| Petroineos | petroineos.com answers 403 to non-browser clients. | Bot protection. |
| Eni Trading & Shipping | Eni Taleo portal. | JavaScript only. |
| ENGIE Global Energy Management & Sales | Jobs paths 404, careers.engie.com 502. | Portal not identified. |
| BKW | job.bkw.com SuccessFactors career centre, JavaScript "jobabo", no sitemap. | JavaScript only. |

## Added on 2026-11-13 (evening routine)

First 20 rows of `backlog.md` (tier 5, Ørsted to BHP); tiers 1-4 were empty and the wishlist had no new rows. Plain HTTP only. "Postings" is the count the run log printed for the source; "In scope" is the number of openings stored after the scope filter (the two coincide because the run log counts kept rows; the source totals are in Notes).

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Vattenfall | smartrecruiters | company `Vattenfall` | 81 | 81 | 264 listed at the source; roles in Sweden, Germany, NL, Denmark, none in target cities today. Priority 2. |
| Centrica | workday | `centrica` / wd3 / `Centrica` | 10 | 10 | 59 on the board; centrica.com answers 403, site name found by probing. |
| SEFE | sitemap | `careers.sefe.eu/sitemap.xml` | 5 | 5 | SuccessFactors; 25 jobs listed (London, Manchester, Paris, Germany). |
| COFCO International | sitemap | `careers.cofcointernational.com/sitemap.xml` | 21 | 21 | SuccessFactors, 48 jobs listed worldwide. |
| Olam Agri | sitemap | `careers.olamagri.com/sitemap.xml` | 30 | 30 | SuccessFactors, 46 jobs listed; mostly operations. |
| ED&F Man | sitemap (index_urls) | `edfman.com/careers/our-opportunities/` | 13 | 13 | The WordPress jobs sitemap uses CDATA locs the adapter cannot read, so job links are harvested from the listing page. |
| Anglo American | smartrecruiters | company `AngloAmericanDeBeersGroup` | 52 | 52 | 77 listed; found via the SmartRecruiters link on the apply page. |
| Rio Tinto | workday | `riotinto` / wd3 / `RioTinto_Careers` | 70 | 70 | 140 on the board; site name from the careers page. |
| BHP | sitemap | `careers.bhp.com/sitemap.xml` | 29 | 29 | SuccessFactors, 119 jobs listed; 60 pages per run, rest queued. |

Manual (no feed reachable without a browser):

| Company | What was found | Difficulty |
|---|---|---|
| Ørsted | Vacancy list rendered by JavaScript; no feed or ATS link in the source. | JavaScript only. |
| Bunge | jobs.bunge.com is SuccessFactors with an empty sitemap and no feed; bunge.com answers 403. | No public feed. |
| Sucden | Job-opportunities page lists no openings, only a spontaneous application form. | No listings. |
| Czarnikow | Jobs embedded from an Occupop Next.js app. | JavaScript only. |
| Wilmar | Careers page links only regional portals (Indonesia, ANZ, Vietnam). | No group feed. |
| Amaggi | No careers page or ATS link found. | Portal not identified. |
| Concord Resources | Careers page without listings or ATS link. | Portal not identified. |
| IXM | ixmetals.com refuses connections from plain clients. | Bot protection. |
| Traxys | Static careers page with no listings. | No listings. |
| Ocean Partners | oceanpartners.com answers 403 to non-browser clients. | Bot protection. |
| Transamine | No careers page. | Portal not identified. |

## Added on 2026-11-14 (evening routine)

First 20 rows of `backlog.md` (tier 5, Vale to E.ON); tiers 1-4 were empty and the wishlist had no new rows. Plain HTTP only. "Postings" is the number of raw roles at the source; "In scope" is the number of openings stored after the scope filter.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Aurubis | sitemap | `jobs.aurubis.com/sitemap-jobs.xml` | 54 | 0 | Job-shop portal; German plant and engineering roles. |
| Boliden | workday | `boliden` / wd3 / `BolidenJobs` | 45 | 37 | Sweden, Finland, Norway; none in target cities. |
| Engelhart Commodities Trading Partners | greenhouse | board `engelhart` | 3 | 0 | London data engineer, Berlin, Houston/Stamford treasury analyst. |
| BB Energy | custom (`bamboohr`) | subdomain `bbenergy` | 8 | 0 | London roles are legal, business development and engineering. |
| Danske Commodities | sitemap (index_urls) | `danskecommodities.com/join-us/vacancies` | 5 | 5 | Links harvested from the vacancies page; Aarhus, Singapore, Italy. |
| InCommodities | sitemap (index_urls) | `incommoditiesas.hr-on.com/` | 6 | 6 | Hr-On listing page. |
| MET Group | smartrecruiters | company `metgroup` | 64 | 13 | Zug, Geneva and other offices. |
| EnBW | custom (`phenom`) | `careers.enbw.com`, de_de / de | 139 | 0 | German-language Phenom site, Germany roles. |
| E.ON | custom (`oracle`) | `fa-eylc-saasfaeuraprod1` / `CX_1` | 145 | 1 | Oracle HCM behind jobs.eon.com. |

Manual (no feed reachable without a browser):

| Company | What was found | Difficulty |
|---|---|---|
| Vale | Eightfold portal (vale.eightfold.ai, ~90 roles); its JSON API answers, but only Vale uses Eightfold tonight so no adapter was written. | No adapter. |
| Litasco | Careers page without listings or ATS link. | Portal not identified. |
| SOCAR Trading | No careers page. | Portal not identified. |
| Aramco Trading | SuccessFactors job search (career23.sapsf.com) rendered by JavaScript, no sitemap. | JavaScript only. |
| ADNOC Global Trading | Site resets connections from plain clients. | Bot protection. |
| PetroChina International (London) | Site resets connections from plain clients. | Bot protection. |
| Unipec UK | Site unreachable through the proxy (502). | Unreachable. |
| Alvean | WordPress site without careers page. | Portal not identified. |
| Ameropa | Career page links only to LinkedIn. | No own listings. |
| Varo Energy | varopreem.com has no careers page. | Portal not identified. |
| Trailstone | Minimal homepage, no careers page. | Portal not identified. |

## Added on 2026-11-15 (evening routine)

First 20 rows of `backlog.md` (tier 5, Iberdrola to Affinity Shipping); tiers 1-4 were empty and the wishlist had no new rows. Plain HTTP only. "Postings" is the number of raw roles at the source (for sitemap sources, the job pages opened tonight); "In scope" is the number of openings stored after the scope filter.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Octopus Energy | lever | company `octoenergy` | 156 | 30 | London, Paris, Italy, Germany. |
| SSE | sitemap | `careers.sse.com/sitemap.xml`, `/jobs/<slug>` pages | 80 | 27 | JSON-LD on job pages; 60 pages per run, rest queued. |
| Puma Energy | workday | `trafigura` / wd3 / `Puma_Energy_Careers` | 44 | 7 | Shared Trafigura tenant; mostly Africa, Asia, Latin America. |
| Repsol Trading | workday | `repsol` / wd3 / `Repsol` | 59 | 18 | Whole-of-Repsol board; trading not separated. |
| OMV Trading | sitemap | `careers.omv.com/sitemap.xml`, target-city and Vienna pages | 8 | 0 | SuccessFactors, ~67 jobs, mostly Romania and Austria. |
| Galp Trading | sitemap | `jobs.galp.com/sitemap.xml` | 20 | 20 | SuccessFactors; mostly Portugal and Spain. |
| Moeve (Cepsa) Trading | sitemap | `jobs.moeveglobal.com/sitemap.xml` | 38 | 31 | SuccessFactors; Madrid and Spanish refineries. |
| Phillips 66 (UK) | sitemap | `careers.phillips66.com/sitemap.xml`, London/Jarrow/Houston pages | 37 | 3 | SuccessFactors, ~75 jobs, nearly all US. |
| Clarksons | sitemap | `careers.clarksons.com/sitemap.xml` | 37 | 18 | SuccessFactors; London broking roles. Early-careers programmes on clarksons.com. |
| Howe Robinson Partners | sitemap (index_urls) | `howerobinson.com/careers/` | 3 | 2 | WordPress directory pages; London, Singapore, Hamburg. |

Manual (no feed reachable without a browser):

| Company | What was found | Difficulty |
|---|---|---|
| Iberdrola | iberdrola.com answers 403; Workday tenant exists but site name unknown. | Bot protection. |
| Drax | drax.com answers 403; careers site unreachable. | Bot protection. |
| ScottishPower | scottishpower.com answers 403. | Bot protection. |
| National Grid | careers.nationalgrid.com and nationalgrid.com answer 403. | Bot protection. |
| Eni Plenitude | Eni group Taleo portal, JavaScript search, no feed. | JavaScript only. |
| Duferco | WordPress site, no careers page (404). | Portal not identified. |
| Gerald Group | Careers page is an empty stub; main site refuses connections. | No listings. |
| Braemar | Roles page is static text linking to a LinkedIn search. | No own listings. |
| Simpson Spence Young | ssy.co unreachable through the proxy; no careers page found on ssyglobal.com. | Unreachable. |
| Affinity Shipping | Careers page states no open positions (CV submission only). | No listings. |

## Added on 2026-11-16 (evening routine)

First 20 rows of `backlog.md` (tier 5 Maersk to Amerex, tier 6 Bank of England to EBRD); the wishlist had no new rows. CSC Commodities was already covered by the Marex entry (Marex portal, breezy.hr) and did not use a slot. Plain HTTP only. "Postings" is the count the run log printed; "In scope" is the number of openings stored after the scope filter.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Bank of England | custom `oracle` | `eoff.fa.em1.ukg.oraclecloud.com`, site `CX_1001` | 3 | 3 | Oracle HCM REST API, London. |
| European Central Bank | sitemap (index listing) | `talent.ecb.europa.eu/careers/SearchJobs`, 10 per page | 2 | 2 | Avature; Frankfurt, no location in the listing, so rows carry no city. |
| Swiss National Bank | sitemap | `careers.snb.ch/sitemap.xml` | 10 | 10 | SuccessFactors; Swiss cash-logistics and IT roles, few finance. |
| European Banking Authority | sitemap (index_urls) | `careers.eba.europa.eu/en` | 1 | 1 | Own recruitment site, Paris; 3 vacancies linked, page titles only. |
| EBRD | sitemap (rss_url) | `jobs.ebrd.com/sitemap.xml` | 6 | 6 | SuccessFactors Google-Jobs RSS, London HQ. |

Manual (no feed reachable without a browser):

| Company | What was found | Difficulty |
|---|---|---|
| Maersk | Vacancies page is a JavaScript search; Workday tenant answers 406. | JavaScript only. |
| MSC | msc.com answers 403. | Bot protection. |
| Oldendorff | Static office-careers page, no feed. | No feed. |
| Klaveness | Squarespace vacancies page, no feed. | No feed. |
| Hafnia | hafniabw.recruiterpal.com AngularJS portal. | JavaScript only. |
| Frontline | Corporate site, no careers page. | No listings. |
| Scorpio Tankers | Corporate site, no careers page. | No listings. |
| d'Amico | damicoship.join-us.it refuses connections through the proxy. | Unreachable. |
| Grimaldi | Connection reset from plain clients. | Bot protection. |
| Amerex | amerexenergy.com answers 403. | Bot protection. |
| Banca d'Italia | Competitions on a static page, no ATS. | No feed. |
| Banque de France | banque-france.fr answers 403. | Bot protection. |
| Central Bank of Ireland | Candidate Manager list is server-rendered (2 roles) but has no location, so the scope filter would drop them; could be revisited with a default-location option. | No location. |
| Bank for International Settlements | Workday `bis`/wd3/External answered a manual request but the adapter got a Cloudflare 429; retry later. | Bot protection. |
| ESMA | Vacancies on esmacareers.adequasys.com login portal. | No feed. |

## Added on 2026-11-17 (evening routine)

First 20 rows of `backlog.md` after CSC Commodities (tier 6 Fitch Ratings to Jupiter, then Fidelity International in tier 7); the wishlist had no new rows. CSC Commodities was already covered by the Marex entry and did not use a slot. Plain HTTP only. "Postings" is the count the run log printed (rows kept by the scope filter); "In scope" is the number of openings stored. Workday answered the adapter with 429 for part of the evening (an existing entry, Stout, failed the same way), so four new Workday entries were confirmed with curl only.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Moody's | sitemap | `careers.moodys.com/en/sitemap.xml`, `/en/job/` pages | 7 | 7 | JSON-LD pages, ~340 roles worldwide; 223 pages still to open on later runs. |
| MSCI | sitemap | `careers.msci.com/sitemap.xml`, `/job/` pages | 9 | 9 | iCIMS behind own site, ~130 roles worldwide. |
| Lloyd's of London | workday | `lloyds` / wd3 / `Lloyds-of-London` | 1 | 1 | 8 roles in total. |
| Aon | custom `jibe` | `jobs.aon.com` | 129 | 129 | iCIMS/Jibe API, ~1000 roles worldwide. |
| Marsh McLennan | custom `phenom` | `careers.marsh.com`, lang `en`, country `global` | 91 | 91 | Phenom People site. |
| WTW | sitemap | `careers.wtwco.com/sitemap.xml`, `/jobs/` pages | 18 | 18 | ~640 job pages worldwide; 532 pages still to open on later runs. |
| Legal & General | sitemap (index_urls) | `careers.legalandgeneral.com/jobs` | 0 | 0 | Server-rendered list, first page only (~10 roles, none in scope tonight). |
| Phoenix Group | custom `oracle` | `fa-enor-saasfaprod1.fa.ocs.oraclecloud.com`, site `CX` | 9 | 9 | Oracle HCM REST API. |
| Schroders | custom `oracle` | `ekbq.fa.em2.oraclecloud.com`, site `CX_2` | 20 | 20 | Oracle HCM REST API. |
| abrdn | workday | `abrdn` / wd3 / `abrdn` | 6 | 6 | 21 roles in total. |
| Morningstar DBRS | workday | `morningstar` / wd5 / `MorningstarDBRS` | not run (429) | not run | curl: 54 roles in total. |
| Prudential plc | workday | `prudential` / wd3 / `prudential` | not run (429) | not run | curl: 468 roles, nearly all Asia/Africa; expect few in scope. |
| M&G | workday | `mgpru` / wd3 / `mandgprudential` | not run (429) | not run | curl: 143 roles in total. |
| Fidelity International | workday | `fil` / wd3 / `001` | not run (429) | not run | curl: 79 roles in total; graduate programmes are on fidelityinternational.tal.net. |

Manual (no feed reachable without a browser):

| Company | What was found | Difficulty |
|---|---|---|
| Fitch Ratings | fitchgroup.com and careers.fitchgroup.com fail through the proxy (502 / refused). | Unreachable. |
| Scope Ratings | Careers page is a client-rendered single-page app. | JavaScript only. |
| FactSet | Careers page is client-rendered, no ATS link or feed in the HTML. | JavaScript only. |
| Nationwide Building Society | nationwide-jobs.co.uk is an Angular app, sitemap answers 404. | JavaScript only. |
| Legal & General Investment Management | Hires on the Legal & General group site (see that entry); am.landg.com careers page answers 404. | No separate feed. |
| Jupiter Asset Management | No careers page or ATS link reachable from plain clients. | No listings. |

## Added on 2026-11-18 (evening routine)

First 20 slots of `backlog.md` (tier 7 from Baillie Gifford to Janus Henderson, then Neuberger Berman and Nuveen); the wishlist had no new rows. AXA Investment Managers (now part of BNP Paribas AM, entry BNP Paribas) and Eurizon Capital (hires on the Intesa Sanpaolo portal, entry Intesa Sanpaolo) were already covered and did not use a slot. Plain HTTP only. "Postings" is the count the run log printed (rows kept by the scope filter); "In scope" is the same number. Workday answered the adapter with 429 all evening, so the seven new Workday entries are unconfirmed by the adapter; Baillie Gifford's board was confirmed with curl (11 roles), the others were read from the employer's own careers page.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Baillie Gifford | workday | `bailliegifford` / wd3 / `BaillieGiffordCareers` | not run (429) | not run | curl: 11 roles in total. |
| Aviva Investors | workday | `aviva` / wd1 / `Aviva_Investors_External` | not run (429) | not run | Site linked from careers.avivainvestors.com. |
| Amundi | sitemap (rss_url) | `jobs.amundi.com/handlers/offerRss.ashx?LCID=2057` | 6 | 6 | ~100 roles in the feed (Paris, Luxembourg 15, Ireland 12, Italy 3); feed has only a postcode, so most fall out of scope. |
| GAM | workday | `gam` / wd3 / `GAM` | not run (429) | not run | Linked from gam.com/en/careers. |
| LGT | sitemap (index_urls) | `lgt.com/global-en/career/jobs`, 5 list pages | 18 | 18 | Server-rendered list; LGT Capital Partners is a separate entry. |
| Capital Group | workday | `capgroup` / wd1 / `capitalgroupcareers` | not run (429) | not run | Mostly US roles expected. |
| Wellington Management | workday | `wellington` / wd5 / `External` | not run (429) | not run | |
| T. Rowe Price | workday | `troweprice` / wd5 / `TRowePriceInternational` | not run (429) | not run | International site; US site is `TRowePrice`. |
| Franklin Templeton | custom `phenom` | `careers.franklintempleton.com`, six-country filter | 8 | 8 | Phenom People site over Workday. |
| Invesco | workday | `invesco` / wd1 / `IVZ` | not run (429) | not run | |
| Janus Henderson | sitemap | `jobs.janushenderson.com/sitemap.xml`, `/job/` pages | 7 | 7 | SuccessFactors; 76 pages still to open on later runs. |

Manual (no feed reachable without a browser):

| Company | What was found | Difficulty |
|---|---|---|
| Natixis Investment Managers | im.natixis.com has no careers page (404); hiring is on the JavaScript Natixis group portal. | JavaScript only. |
| Anima SGR | Static page with an email address, no vacancy list. | No feed. |
| Generali Investments | Hires on the gogenerali.com group portal, JavaScript app. | JavaScript only. |
| Azimut | Next.js page with only an unsolicited-application link. | No listings. |
| Kairos Partners | No careers page or vacancy list. | No listings. |
| Algebris Investments | algebris.com answers 403. | Bot protection. |
| Vanguard | vanguardjobs.com WordPress site, JavaScript search, US-only postings, no job sitemap. | JavaScript only. |
| Neuberger Berman | nb.com answers 429, careers.nb.com unreachable through the proxy. | Bot protection. |
| Nuveen | TIAA Phenom site (careers.tiaa.org/nuveen); the widgets API answers 404 under the site prefix. | No feed. |

## Added on 2026-11-19 (evening routine)

First 20 slots of `backlog.md` (tier 7 from Allianz Global Investors to Elliott Management); the wishlist had no new rows and none of the 20 was already in the registry. Walleye Capital has two Greenhouse boards (full-time and students), so it got two entries. Plain HTTP only. "Postings" is the count the run log printed (rows kept by the scope filter); "In scope" is the same number. Workday and Workable answered the adapter with 429 for DWS and Caxton Associates (curl worked and confirmed the boards), so those two are unconfirmed by the adapter. Robeco's adapter run succeeded after two 429 retries.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Allianz Global Investors | custom `phenom` | `careers.allianz.com`, lang `en_global`, six-country filter | 335 | 335 | Allianz group portal; includes group roles, not only AGI (the adapter has no keyword option). |
| DWS | workday | `db` / wd3 / `DWSWebsite` | not run (429) | not run | curl: 83 roles worldwide. |
| Robeco | workday | `robeco` / wd3 / `robecoexternalcareers` | 0 | 0 | curl: 10 roles, mostly Rotterdam. |
| Caxton Associates | workable | account `caxton` | not run (429) | not run | curl: 30 roles incl. London programmes. |
| ExodusPoint | greenhouse | board `exoduspoint` | 2 | 2 | 5 on the board, mostly Asia and US. |
| Verition | greenhouse | board `veritiongroupllc` | 1 | 1 | 14 on the board, mostly US and Asia. |
| Walleye Capital | greenhouse | board `walleyecapital-external-fulltime` | 0 | 0 | 13 roles, all New York. |
| Walleye Capital (students) | greenhouse | board `walleyecapital-external-students` | 0 | 0 | 1 role (Miami). |
| Winton | greenhouse | board `winton` | 3 | 3 | 7 London roles, EU-hosted board; includes the graduate quant role. |

Manual (no feed reachable without a browser):

| Company | What was found | Difficulty |
|---|---|---|
| Carmignac | Careers page says "This website requires JS enabled and cookies". | JavaScript only. |
| Comgest | Static job-offers page with a generic application form. | No listings. |
| Marshall Wace | Static join-us pages (early careers, internships); no ATS link. | No feed. |
| Rokos Capital Management | Static page with a careers email address. | No listings. |
| BlueCrest Capital | No careers page (404); the SmartRecruiters "BlueCrest" board is another company. | No listings. |
| Eisler Capital | eislercapital.com returns 502 through the proxy; no other page found. | Unreachable. |
| Balyasny Asset Management | Programme pages only; vacancies on a Salesforce site that needs JavaScript. | JavaScript only. |
| Aspect Capital | HiBob careers widget rendered in the browser. | JavaScript only. |
| Lansdowne Partners | Static page: "There are currently no open positions". | No listings. |
| Egerton Capital | No careers page (404). | No listings. |
| TCI Fund Management | No careers page (404). | No listings. |
| Elliott Management | /careers redirects to the contact page. | No listings. |

## Added on 2026-11-20 (evening routine)

The wishlist had no new rows. First slots of `backlog.md` (tier 1 to tier 4, Raine Group to Davy); Centerview Partners and BGC Group were already in the registry and did not use slots (22 rows removed from the queue, 20 processed). Plain HTTP only. Workable and Workday probes were rate-limited (429) tonight, so a Workable or Workday board for the manual employers cannot be ruled out. "Postings" is the count the run log printed (rows kept by the scope filter).

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Raine Group | lever | company `raine` | 0 | 0 | 1 role on the board (2027 off-cycle analyst, Singapore), out of geography. |
| Oakley Capital | greenhouse | board `oakleycapital` | 0 | 0 | Board exists, empty tonight. |
| Adams Street Partners | greenhouse | board `adamsstreetpartners` | 2 | 2 | 13 roles on the board, mostly US; one London analyst role. |

Manual (no feed reachable without a browser):

| Company | What was found | Difficulty |
|---|---|---|
| Qatalyst Partners | Only mailto careers addresses. | No listings. |
| Livingstone Partners | Site answers 403. | Bot protection. |
| GP Bullhound | Careers/jobs pages without a list; Sesame HR link answers 503. | No listings. |
| Bryan Garnier & Co | 502 through the proxy. | Unreachable. |
| IK Partners | Site answers 403. | Bot protection. |
| Park Square Capital | Site answers 403. | Bot protection. |
| Cerberus Capital Management | Site answers 403. | Bot protection. |
| Clayton Dubilier & Rice | No careers page (404). | No listings. |
| Eight Roads Ventures | No careers page (404). | No listings. |
| Argos Wityu | 502 through the proxy. | Unreachable. |
| Vitruvian Partners | No careers page (404). | No listings. |
| Cairn Capital | TLS handshake fails. | Unreachable. |
| Investcorp | Careers page without vacancy list or ATS link. | No listings. |
| Cambridge Associates | Site answers 403. | Bot protection. |
| Euroclear | Careers site answers 403; no public ATS found. | Bot protection. |
| LCH | Hires via the LSEG group portal (entry LSEG). | Covered by LSEG. |
| Davy | Editorial careers pages, no vacancy list. | No listings. |

## Added on 2026-11-21 (evening routine)

The wishlist had no new rows. First slots of `backlog.md` (tier 4 to tier 7, Goodbody to Pharo Management); Sucden Financial (entry Sucden) and Viterra (merged into Bunge, entry Bunge) were already in the registry and did not use slots, so 22 rows left the queue and 20 were processed. Plain HTTP only. "Postings" is the count the run log printed (rows kept by the scope filter) and "In scope" is the same number; the total on the board is in Notes. Sculptor's Workday site answered 200 to the probe but 429 to the adapter during the run, so its row count is unconfirmed by the adapter.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Goodbody | sitemap (RSS) | `jobs.aib.ie/sitemap.xml`, pattern `/goodbody/job/` | 1 | 1 | SuccessFactors site shared with AIB; 3 Goodbody roles in the group feed. |
| Old Mission Capital | ashby | board `old-mission-capital` | 4 | 4 | 39 roles on the board. |
| Argus Media | sitemap (RSS) | `careers.argusmedia.com/jobs.rss` | 15 | 15 | Teamtailor; 58 roles in the feed. |
| Kpler | lever | company `kpler` | 12 | 12 | 110 roles on the board. |
| Munich Re | sitemap | `careers.munichre.com/sitemap.xml`, target-city URL pattern | 17 | 17 | ~1,700 global job pages; only target-city pages are fetched (60 new pages per run, more on later runs). |
| KBRA | greenhouse | board `krollbondratingagency` | 0 | 0 | 62 roles, mostly New York; none passed scope today. |
| Sculptor Capital | workday | `sculptor` / wd12 / `Sculptor_External_Career_Site` | 0 | 0 | Probe: 1 role. Adapter run hit 429 tonight. |
| Davidson Kempner | greenhouse | board `1456754456yhgbhfg` | 1 | 1 | Single evergreen "Opportunities" posting. |

Manual (no feed reachable without a browser):

| Company | What was found | Difficulty |
|---|---|---|
| Sucafina | No careers page or job feed on the site. | No listings. |
| Tereos | Careers site redirects to a WordPress sign-up page. | No listings. |
| CMA CGM | Main site 403, group careers URL 404. | Bot protection. |
| Hapag-Lloyd | Site answers 403. | Bot protection. |
| Torm | Site answers 403 (www host resets the connection). | Bot protection. |
| Swiss Re | Site answers 403. | Bot protection. |
| Zurich Insurance Group | Incapsula bot challenge. | Bot protection. |
| Hannover Re | Careers URLs 404, no ATS link found. | No listings. |
| Willis Towers Watson | JavaScript job search, main site answers 429. | Needs browser. |
| Lombard International | TLS verification fails (expired certificate). | Unreachable. |
| King Street | No careers page. | No listings. |
| Pharo Management | No careers page (redirects to disclaimers). | No listings. |

## Added on 2026-11-22 (evening routine)

The wishlist had no new rows. First slots of `backlog.md` (tier 1, tier 2, then tier 4: Moelis & Company to Winterflood Securities). Moelis & Company (entry Moelis), Perella Weinberg Partners (entry Perella Weinberg), HarbourVest Partners (entry HarbourVest) and Cboe Global Markets (entry Cboe) were already in the registry and did not use slots, so 24 rows left the queue and 20 were processed. Plain HTTP only. "Postings" is the count the run log printed (rows kept by the scope filter) and "In scope" is the same number; the total on the board is in Notes. Muzinich's Workday site answered 429 to every request tonight, so it is recorded as manual.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Meridiam | sitemap | `careers.meridiam.com/sitemap.xml`, pattern `/o/` | 1 | 1 | Recruitee portal; 5 job pages in the sitemap (Paris internships, spontaneous applications). |
| Mutares | sitemap (RSS) | `career.mutares.com/jobs.rss` | 4 | 4 | Teamtailor; 24 roles in the feed, mostly portfolio-company roles. |

Manual (no feed reachable without a browser):

| Company | What was found | Difficulty |
|---|---|---|
| Muzinich & Co | Workday site `muzinich` / wd5 / `muzinichcareers` linked from the careers page, but every request answers 429. | Rate limited; retry later. |
| Hawkpoint Partners | TLS certificate verification fails. | Unreachable. |
| Hoche Partners | No careers page; hoche.com is an unrelated accounting group. | No listings. |
| Messier Maris & Associés | TLS certificate verification fails. | Unreachable. |
| Degroof Petercam | JavaScript careers page, no ATS link or feed; Luxembourg page answers 412. | Needs browser. |
| Zeus Capital | Static WordPress careers page, no vacancy list. | No listings. |
| MCF Corporate Finance | TLS handshake fails. | Unreachable. |
| Aream | Connection reset by the server. | Unreachable. |
| Kartesia | Open positions block rendered client-side, no feed. | Needs browser. |
| Apera Asset Management | Parked domain, no careers page. | No listings. |
| Wendel | Site answers 403. | Bot protection. |
| Arle Capital | Proxy 502, site unreachable. | Unreachable. |
| Phoenix Equity Partners | Parked domain, no careers page. | No listings. |
| Duke Street | No careers page (/careers 404). | No listings. |
| Hellman & Friedman | Site answers 403. | Bot protection. |
| Stonepeak | No vacancy list or ATS link; /careers 404. | No listings. |
| InfraVia Capital Partners | No careers page found. | No listings. |
| Winterflood Securities | Careers URL answers 403; firm now part of Marex. | Bot protection. |

## Added on 2026-11-23 (evening routine)

The wishlist had no new rows. First slots of `backlog.md` (tier 1, tier 2, tier 4 up to LBBW). Cenkos Securities and finnCap (both now Cavendish), Clayton Dubilier & Rice, SMBC Nikko (SMBC Group EMEA), Société Générale and TD Cowen (TD Securities) were already in the registry and did not use slots, so 26 rows left the queue and 20 were processed. Plain HTTP only. "Postings" is the count the run log printed (rows kept by the scope filter) and "In scope" is the same number; the total on the board is in Notes. Workday answered 429 to rapid requests tonight (Trayport's last re-run failed for that reason; its first run read the board fine).

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Ardea Partners | ashby | board `ardea-partners` | 0 | 0 | 3 roles on the board, all New York. |
| Compass Lexecon | workday | `fticonsulting` / wd108 / `CompassLexeconCareers` | 7 | 7 | 26 roles on the board (London, Paris, Madrid, Berlin, Beijing analysts and interns). |
| Ontario Teachers' Pension Plan | workday | `otppb` / wd3 / `OntarioTeachers_Careers` | 0 | 0 | 34 roles, mostly Toronto. |
| OMERS | custom (`phenom`) | `careers.omers.com`, en_ca | 0 | 0 | 49 roles, mostly Toronto. |
| Trayport | workday | `tmx` / wd3 / `Trayport_Careers` | 1 | 1 | 7 roles, London; mostly engineering. |
| Helaba | sitemap | `helaba.com/sitemap.xml`, pattern `/de/karriere/jobs/` | 0 | 0 | 46 roles with JSON-LD, all Frankfurt, Offenbach, Düsseldorf and similar. |
| LBBW | sitemap | `karriere.lbbw.de/sitemap.xml` | 36 | 36 | SuccessFactors; ~83 roles, nearly all Stuttgart; 47 pages still to open. |

Manual (no feed reachable without a browser):

| Company | What was found | Difficulty |
|---|---|---|
| Hilco Valuation Services | Site answers 403. | Bot protection. |
| Singer Capital Markets | Site answers 403. | Bot protection. |
| Shore Capital | Site answers 403. | Bot protection. |
| Brattle Group | Site answers 403. | Bot protection. |
| Lexington Partners | WordPress careers page with no vacancy list or ATS link. | No listings. |
| Oak Hill Advisors | Site answers 403. | Bot protection. |
| CPP Investments | Empty 202 answer to plain clients. | Bot challenge. |
| Kester Capital | No careers page (/careers 404). | No listings. |
| Alcentra | Now BSP; no careers page (404). | No listings. |
| Canaccord Genuity | UK & Europe opportunities page behind an Incapsula challenge. | Bot protection. |
| Luxembourg Stock Exchange | Server-rendered vacancy cards with no per-job URL. | Cannot be tracked. |
| Aquis Exchange | Every request answers 429. | Rate limited; retry later. |
| Oppenheimer | opco.com and oppenheimer.com answer 403. | Bot protection. |

## Added on 2026-11-24 (evening routine)

The wishlist had no new rows. Backlog rows taken in order: tier 4 (DZ Bank), tier 5, tier 6 and tier 7 up to Symmetry Investments. Louis Dreyfus Company and Engie Global Markets were already in the registry and did not use slots, so 22 rows left the queue and 20 were processed. Plain HTTP only; "Postings" is the count the run log printed (rows kept by the scope filter) and the board total is in Notes.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| FINMA | sitemap (listing only) | `jobs.finma.ch/` as `index_urls`, pattern `/offene-stellen/` | 5 | 5 | Own career centre; 8 roles (Bern, Zurich), JSON-LD on job pages, includes the traineeship. |
| Systematica | sitemap | `systematica.pinpointhq.com/sitemap.xml`, pattern `/postings/` | 0 | 0 | Pinpoint portal; 3 roles, London fund accounting and recruitment, none in scope. |

Manual (no feed reachable without a browser):

| Company | What was found | Difficulty |
|---|---|---|
| DZ Bank | Careers page redirects to dzbank.de, no vacancy list or ATS link. | No listings. |
| Edison | Site fails TLS verification; no careers page reachable. | Unreachable. |
| Odfjell | Careers page 404; vacancies on odfjell.easycruit.com, which answers an empty 202. | Bot challenge. |
| Pacific Basin | Static vacancies page, no ATS link or feed. | No listings. |
| Aquila Capital | Editorial careers pages, no vacancy list or ATS link. | No listings. |
| Noble Resources | Site unreachable through the proxy (502). | Unreachable. |
| Mitsui & Co | career.mitsui.com is the Japan new-graduate WordPress site, no EMEA vacancy list. | No listings. |
| Mitsubishi Corporation International | Site answers 403. | Bot protection. |
| Sumitomo Corporation Europe | SuccessFactors XML listing (5 roles) has no job link or location. | Cannot be tracked. |
| CSSF | careers.cssf.lu answers errors or drops the connection; vacancies also on Moovijob. | Bot protection. |
| Tudor Investment | Site answers 403. | Bot protection. |
| Moore Capital | Domain redirects to a lander page. | No listings. |
| Graham Capital | Site answers 403. | Bot protection. |
| Cheyne Capital | No careers page found (/careers 404). | No listings. |
| CQS | Site answers 403. | Bot protection. |
| LMR Partners | Static careers page, no vacancy list. | No listings. |
| Garda Capital | Domain redirects to a lander page. | No listings. |
| Symmetry Investments | No careers page or vacancy list found. | No listings. |

## Added on 2026-11-25 (evening routine)

The wishlist had no new rows. Backlog rows taken in order from tier 1: EY-Parthenon, EY Luxembourg, EY Italia and EY Switzerland were already in the registry (the global EY entry, currently inactive) and did not use slots, so 24 rows left the queue and 20 were processed. Plain HTTP only. Workday answered 429 to this IP for most of the evening, which is why Ankura and Barings are manual for now.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Berkeley Research Group | workday | `thinkbrg` / wd5 / `BRG_External_Career_Site` | 131 | 18 | Linked from thinkbrg.com/careers; whole board, mostly US. |

Manual (no feed reachable without a browser, or rate-limited):

| Company | What was found | Difficulty |
|---|---|---|
| Ankura | Workday board found (`ankura` / wd5 / `Ankura`, 92 roles by hand), but the API answered 429 to every run tonight. | Rate limit; retry. |
| Barings | Workday site `barings` / wd1 / `Barings` (44 roles by hand), API answered 429 to every run tonight. | Rate limit; retry. |
| Hawthorn Advisors | /join lists vacancies on Breathe HR pages; no parseable job data. PR firm, mostly non-finance. | No feed. |
| Deloitte Switzerland | Global Avature portal (apply.deloitte.com), no Swiss-only feed. | No location filter. |
| Deloitte France | Global Avature portal, no French-only feed. | No location filter. |
| KPMG Switzerland | jobs.kpmg.ch is a JavaScript app; sitemap 404. | JavaScript portal. |
| KPMG France | Recruitment site does not answer plain HTTP. | Unreachable. |
| Foresight Group | Careers page is a mailbox only. | No listings. |
| Gresham House | Site answers 403. | Bot protection. |
| Beechbrook Capital | /careers redirects to a not-found page. | No listings. |
| Benefit Street Partners | /careers 404, no vacancy list. | No listings. |
| Eiffel Investment Group | JavaScript (Frontity) single-page app, no feed. | JavaScript portal. |
| Siparex | Vacancies on Welcome to the Jungle (JavaScript). | JavaScript portal. |
| Andera Partners | No careers page found. | No listings. |
| Qualium Investissement | Vacancies as news posts; REST API blocked (401). | No listings. |
| Capzanine | Site unreachable through the proxy (502). | Unreachable. |
| Naxicap Partners | No careers page; REST API restricted (401). | No listings. |
| DeA Capital Alternative Funds | Site unreachable through the proxy. | Unreachable. |
| Capvis Equity Partners | Jobs page says to apply by email only. | No listings. |

## Added on 2026-11-26 (evening routine)

The wishlist had no new rows. Backlog rows taken in order: Luxempart through Headlands Technologies, then Da Vinci Derivatives. Borsa Italiana is part of the Euronext group (already in the registry) and did not use a slot. Plain HTTP only. Workday answered 429 to this IP tonight, so the Financial Conduct Authority is manual for now.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Stena Bulk | sitemap (RSS) | stena.teamtailor.com/jobs.rss, pattern `career.stena.com/jobs/` | 2 | 0 | Group-wide Teamtailor; only talent-pool registrations open. |
| Teekay | custom (`oracle`) | `eipv.fa.us6.oraclecloud.com` / `CX_2001` | 4 | 0 | Linked from teekay.com/careers. |
| XTX Markets | greenhouse | board `xtxmarketstechnologies` | 7 | 0 | London, Finland, Singapore. |
| Five Rings | greenhouse | board `fiveringsllc` | 22 | 2 | Amsterdam, London, New York. |
| Headlands Technologies | greenhouse | board `headlandstechnologiesllc` | 8 | 0 | Amsterdam, Chicago, London, New York. |

Manual (no feed reachable without a browser, or rate-limited):

| Company | What was found | Difficulty |
|---|---|---|
| Luxempart | No vacancy list, spontaneous applications only. | No feed. |
| Arbuthnot Latham | Vacancy list filled by script, no feed. | No feed. |
| Norden | Open-positions page without ATS link or feed. | No feed. |
| BW Group | Site answers 522 tonight; retry. | Rate limit; retry. |
| Naturgy | Bot-challenge redirect. | No feed. |
| Fortum | 406 to plain clients, careers subdomain 502. | No feed. |
| Single Resolution Board | Ajax vacancy view, no feed. | No feed. |
| EIOPA | No vacancy list or feed. | No feed. |
| Financial Conduct Authority | Workday found, API 429 tonight; retry. | Rate limit; retry. |
| Autorité des marchés financiers | Careers pages 404. | No feed. |
| Consob | Bot-challenge redirect. | No feed. |
| IVASS | Careers pages 404. | No feed. |
| Banque centrale du Luxembourg | No careers page reachable. | No feed. |
| Hudson River Trading | Site 403, Greenhouse token not public. | No feed. |
| Da Vinci Derivatives | Greenhouse form plugin, no public board token. | No feed. |

## Added on 2026-11-27 (evening routine)

The wishlist had no new rows. Backlog rows taken in order: Gimv through Bunker Holding, then Monjasa and Nyrstar. Mako Trading (entry Mako), MTS and Monte Titoli (both Euronext group, entry Euronext) were already in the registry and did not use a slot. Plain HTTP only. "In scope" is the count the run log printed after the scope filter.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Fortress Investment Group | workday | `fortress` / wd503 / `Careers` | 11 | 0 | Linked from fortress.com/careers; mostly New York. |
| Flowdesk | greenhouse | board `flowdesk` | 10 | 0 | Paris, London, Singapore, Hong Kong; one Paris algo-trader internship was dropped by the scope filter. |
| B2C2 | greenhouse | board `b2c2` | 5 | 1 | London, Lisbon, New York. |
| Pareto Securities | sitemap (RSS) | paretosecurities.teamtailor.com/jobs.rss, pattern `paretosecurities.teamtailor.com/jobs/` | 6 | 5 | Teamtailor; mostly open applications by country. |
| Nyrstar | sitemap | jobs.nyrstar.com/sitemap.xml, pattern `jobs.nyrstar.com/job/` | 15 | 11 | SuccessFactors; mostly smelter roles in Australia and Europe. |

Manual (no feed reachable without a browser, or rate-limited):

| Company | What was found | Difficulty |
|---|---|---|
| Gimv | Vacancies page takes spontaneous applications only. | No listings. |
| Mid Europa Partners | Recruitment page, no vacancy list. | No listings. |
| Tages Group | tagesgroup.com redirects to 21tages.eu, no careers page. | No listings. |
| Azulis Capital | Site answers 502. | Unreachable; retry. |
| Mérieux Equity Partners | Site answers 502. | Unreachable; retry. |
| Bregal Sagemount | TLS hostname mismatch. | Unreachable. |
| Graphite Capital | Working-with-us page, no vacancy list. | No listings. |
| Wintermute | Next.js careers page, no ATS link; Greenhouse, Lever, Ashby slugs not found. | JavaScript portal. |
| Cumberland DRW | Roles listed on drw.com by script, no feed. | JavaScript portal. |
| Redburn | Now Rothschild & Co Redburn; rothschildandco.com answers 403. | Bot protection. |
| KBL | TLS hostname mismatch. | Unreachable. |
| Cassa Depositi e Prestiti | Radware bot-manager challenge. | Bot protection. |
| Concord Energy | Careers page says no postings. | No listings. |
| Bunker Holding | Jobs page gives an HR contact only. | No listings. |
| Monjasa | Site answers 403. | Bot protection. |

## Added on 2026-11-28 (evening routine)

The wishlist had no new rows. Backlog rows taken in order: Umicore through Candriam, then Swiss Life Asset Managers. Ørsted was already in the registry (entry Ørsted, manual) and did not use a slot. Plain HTTP only. "Postings" is the count the run log printed after the scope filter, so it equals the in-scope count; the other roles seen are given in the notes.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Umicore | sitemap | careers.umicore.com/sitemap.xml, Brussels, Olen and target-city pages | 20 | 20 | SuccessFactors; ~215 job pages worldwide. |
| Neste | sitemap | jobs.neste.com/sitemap.xml | 5 | 5 | SuccessFactors; ~30 pages, Espoo, Geneva, Rotterdam. |
| Ebury | greenhouse | board `ebury` | 16 | 16 | EU Greenhouse host; the standard boards API answers. |
| Arrow Global | sitemap | arrowglobal.pinpointhq.com/sitemap.xml | 2 | 2 | Pinpoint portal. |
| G-Research | sitemap | gresearch.com/vacancies-sitemap.xml | 6 | 6 | ~80 London roles seen, mostly engineering and dropped by scope. |
| D. E. Shaw | sitemap (index) | deshaw.com/careers listing | 21 | 21 | ~110 job pages with JSON-LD; 49 still to open on later runs. |
| Candriam | sitemap (index) | jobs.candriam.com/job/list-of-all-jobs.aspx?all=1 | 0 | 0 | 10 roles seen (Brussels, Luxembourg), none in scope tonight. |

Manual (no feed reachable without a browser, or rate-limited):

| Company | What was found | Difficulty |
|---|---|---|
| Sorgenia | /lavora-con-noi answers 404; only an installers page and an offers portal. | No listings. |
| Equiniti | Careers pages 404, careers host resets the connection. | Unreachable. |
| Maven Securities | Site answers 502 through the proxy; Ashby slug `maven` is an unrelated company. | Unreachable; retry. |
| Two Sigma | Site answers 403. | Bot protection. |
| Arrowstreet Capital | Site answers 403. | Bot protection. |
| Ruffer | Careers paths 404, no ATS link. | No listings. |
| Rathbones | Static careers page, no ATS link. | No listings. |
| Liontrust | Careers paths 404. | No listings. |
| Polar Capital | Careers paths redirect to the funds site. | No listings. |
| Ninety One | Site answers 403. | Bot protection. |
| Federated Hermes | careers.federatedhermes.com serves a bare legacy page. | No listings. |
| Columbia Threadneedle | Hires on Ameriprise's Workday (`ameriprise` / wd5 / `Ameriprise`, search text Threadneedle); API answered 429 on every attempt. | Rate-limited; retry. |
| Swiss Life Asset Managers | Site answers 403. | Bot protection. |

## Added on 2026-11-29 (evening routine)

The wishlist had no new rows. Backlog rows taken in order: Huron through Coface (20 rows). Bain Capital Credit, Blackstone Credit, Macquarie Asset Management, Schroders Capital, Crédit Agricole CIB and Deutsche Börse were already in the registry under their parent's entry and did not use a slot. Plain HTTP only. "Postings" is the count the run log printed after the scope filter, so it equals the in-scope count; the roles seen on the board are in the notes. Workday answered 429 on every attempt tonight (same as Columbia Threadneedle last night), so the four Workday employers found are recorded as manual with their config in the notes.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| AJ Bell | smartrecruiters | company `AJBell1` | 4 | 4 | 29 roles on the vacancies page; slug found from a posting link (`AJBell`, `AJBellPlc` are empty). |
| Freetrade | ashby | board `freetrade` | 0 | 0 | 6 roles, all engineering or product. |
| Fastmarkets | smartrecruiters | company `fastmarkets` | 1 | 1 | 31 roles seen worldwide. |
| Rystad Energy | workable | account `rystad-energy` | 0 | 0 | 7 roles seen, none in scope tonight. |
| Navig8 | workable | account `navig8` | 0 | 0 | 3 roles seen, none in scope tonight. |
| Coface | smartrecruiters | company `Coface` | 40 | 40 | 225 roles worldwide. |

Manual (no feed reachable without a browser, or rate-limited):

| Company | What was found | Difficulty |
|---|---|---|
| Huron | Workday `huron` / wd1 / `huroncareers`; API 429 on every attempt. | Rate-limited; retry. |
| Copenhagen Infrastructure Partners | Workday `cip` / wd103 / `CIP_Careers` (also `CIPFS_Careers`); API 429. | Rate-limited; retry. |
| NIBC | Workday `nibcatwork` / wd3 / `External`; API 429. | Rate-limited; retry. |
| Wood Mackenzie | Workday `woodmac` / wd3 / `woodmaccareers`; API 429. | Rate-limited; retry. |
| Crescent Capital | Careers page links to a Dayforce candidate portal. | JavaScript portal, no feed. |
| Kennedy Lewis | /careers answers 404, no jobs link on the homepage. | No listings. |
| Global Infrastructure Partners | Site answers 403. | Bot protection. |
| DIF Capital Partners | Homepage is an empty JavaScript shell. | No listings. |
| Baltic Exchange | Cloudflare challenge page. | Bot protection. |
| Bayerische Landesbank | Careers paths answer 404, no ATS link. | No listings. |
| Energy Aspects | Site answers 403 beyond the homepage. | Bot protection. |
| Orlen | Static careers pages, no ATS or feed link. | No listings. |
| MOL Group | career.molgroup.info resets the connection. | Unreachable. |
| Stolt-Nielsen | Cloudflare 403. | Bot protection. |

## Added on 2026-11-30 (evening routine)

The wishlist had no new rows. Backlog rows taken in order: Clairfield International through Atradius (20 rows). Syz Group was already in the registry as Bank Syz and did not use a slot. Plain HTTP only. "Postings" is the count the run log printed after the scope filter, so it equals the in-scope count. The backlog still holds more than 60 rows, so it was not replenished.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Union Bancaire Privée | oracle (custom) | host `iaadtu.fa.ocs.oraclecloud.eu`, site `CX_1` | 22 | 22 | Oracle HCM site linked from the careers page. |
| Cornèr Banca | sitemap (Recruitee) | `jobs.corner.ch/o/` pages | 12 | 12 | Lugano and Zurich roles; closed postings skipped by the pattern. |
| Eramet | sitemap (SuccessFactors) | `jobs.eramet.com/job/` Paris, Courbevoie, London, Geneva, Luxembourg slugs | 1 | 1 | ~95 jobs on the board, mostly mining and plant sites; 3 Paris pages opened. |

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Clairfield International | Vacancies on join.com/companies/clairfieldcom. | JavaScript app, no feed. |
| Carnegie Investment Bank | SuccessFactors portal jobs.carnegie.se; sitemap empty today (adapter errors on zero URLs). | Retry when jobs appear. |
| Cambridge Corporate Finance | Site answers 502 through the proxy. | Unreachable. |
| Mubadala Capital | mubadalacapital.ae/careers answers 404; Mubadala group page has no ATS link. | No listings. |
| Verdane | Site answers 403. | Bot protection. |
| Alvarium | TLS handshake fails. | Unreachable. |
| Abénex | No careers page. | No listings. |
| Palamon Capital Partners | No careers page, 9 MB homepage without jobs link. | No listings. |
| Bank J. Safra Sarasin | No careers link in the HTML, careers paths 404. | No listings. |
| Reyl & Cie | reyl.com redirects to Intesa Sanpaolo Wealth Management (intesasanpaolowm.ch); no careers page. | No listings. |
| Banque Heritage | Self-signed TLS certificate. | Unreachable. |
| Aurora Energy Research | Graduate programmes listed per city; applications on SuccessFactors without a public feed. | No feed. |
| MKS PAMP | Site answers 502. | Unreachable. |
| Metalor | Jobs only on a jobup.ch company page. | Out of scope source. |
| Antofagasta | Static careers pages. | No listings. |
| Poten & Partners | No careers page. | No listings. |
| Atradius | careers.atradius.com vacancies page is a JavaScript app; sitemap has no jobs. | JavaScript portal, no feed. |


## Added on 2026-12-01 (evening routine)

The wishlist had no new rows. Backlog rows taken in order: Allianz Trade through Nexi (Tier 6), then Odey through Hargreaves Lansdown (Tier 7). Millennium Management was already in the registry (as Millennium) and did not use a slot. Plain HTTP only. "Postings" is the count the run log printed after the scope filter, so it equals the in-scope count. The backlog fell below 60 rows (51), so 40 new candidates were appended to Tiers 1, 2, 4, 5, 6 and 7.

Workday answered HTTP 429 to the adapter's HTTP client all evening, for existing tenants too (Barclays), although the same endpoints answer 200 to curl. Markel and Hargreaves Lansdown could therefore not be run through the adapter; their configs were checked with direct API calls.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Markel | workday | `markelcorp` / wd5 / `GlobalCareers` | 120 (curl) | not run | Adapter run blocked by the Workday 429 described above; API total 120 worldwide, UK roles in Birmingham, Croydon, Leeds, London. |
| Canopius | oracle (custom) | host `fa-exnr-saasfaprod1.fa.ocs.oraclecloud.com`, site `CX_1` | 4 | 4 | Oracle HCM site behind jobs.canopius.com. |
| PartnerRe | sitemap (SuccessFactors) | `careers.partnerre.com/job/` target-city slugs | 7 | 7 | Dublin, London, Zurich, Paris, Luxembourg, Milan and Geneva pages only. |
| Chubb | oracle (custom) | host `fa-ewgu-saasfaprod1.fa.ocs.oraclecloud.com`, site `CX_2001` | 26 | 26 | chubb.com/careers redirects to this Oracle HCM site. |
| Magnetar Capital | greenhouse | board `magnetar` | 2 | 2 | 5 roles on the board, all Evanston. |
| Hargreaves Lansdown | workday | `hargreaveslansdown` / wd3 / `HargreavesLansdown` | 0 | 0 | API answers total 0 today although careers.hl.co.uk still links old Workday jobs. |

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Allianz Trade | Jobs are on the Allianz group Phenom site careers.allianz.com (already covered by the Allianz Global Investors entry); careers.allianz-trade.com answers 502. | Duplicate of an existing source. |
| QBE | qbe.com answers 403. | Bot protection. |
| Chaucer | chaucergroup.com/careers 404; jobs.chaucergroup.com fails TLS. | Unreachable. |
| RenaissanceRe | renre.com answers 403. | Bot protection. |
| AXA XL | axaxl.com/careers 404; AXA group jobs are on careers.axa.com (iCIMS/Jibe, all AXA entities). | Needs an AXA XL filter in the Jibe adapter. |
| Baloise | Avature portal careers.baloise.com; baloise.com answers 406. | No location in the listing. |
| Poste Italiane | Oracle HCM portal carriere.posteitaliane.it (CX_3001) with a failing TLS certificate. | Unreachable. |
| Nexi | nexigroup.com/en/careers 404; careers.nexigroup.com 502. | Unreachable. |
| Odey Asset Management | No careers page. | No listings. |
| Third Point | No vacancies list, recruiting@thirdpoint.com only. | No listings. |
| Anchorage Capital | No careers page (500). Lever board `anchorage` is Anchorage Digital, not this employer. | No listings. |
| Hudson Bay Capital | Careers page has an email address only. | No listings. |
| Sona Asset Management | Site answers 502. Ashby board `sona` is a different company. | Unreachable. |
| Quilter | quilter.com answers 403. Ashby board `quilter` is a different company. | Bot protection. |


## Added on 2026-12-02 (evening routine)

The wishlist had no new rows. Backlog rows taken in order: Greenhill through Lancashire (Tiers 1, 2, 4, 5, 6), plus Aspen Insurance to fill the 20 slots. Twelve rows were already in the registry and did not use a slot: Greenhill (Mizuho EMEA), Cenkos Securities (merged into Cavendish), Numis (Deutsche Bank), BGC Partners (BGC Group), Eurex, Virtu Financial, Engelhart CTP, Olam (Olam Agri), Engie (ENGIE GEMS), OMV (OMV Trading), Fitch Ratings and Scope Ratings. Plain HTTP only. "Postings" is the raw count where the source reports one; "In scope" is the count the run log printed after the scope filter. The backlog had fallen to 57 rows, so 40 new candidates were appended to Tiers 1, 2, 4, 5, 6 and 7.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| CDPQ | workday | `cdpq` / wd10 / `CDPQ` | 26 | 0 | Linked from lacaisse.com; no country facet exists, Montreal roles dropped by scope. A campus site `CDPQ-recrutement-universitaire` also exists. |
| GIC | sitemap (RSS) | careers.gic.com.sg/sitemap.xml (an RSS feed) | feed | 4 | SuccessFactors; title, link and location straight from the feed. |
| Baader Bank | sitemap (index page) | www.baaderbank.de/karriere, links `/career/<slug>` | 5 | 3 | Own CMS, server-rendered links. |
| ECOM Agroindustrial | sitemap (RSS) | ecomtradinggroup.teamtailor.com/jobs.rss | feed | 33 | Teamtailor; job links point at careerseurope.ecomgroup.com. |
| Vopak | sitemap (RSS) | www.careersatvopak.com/jobs.rss | feed | 15 | Teamtailor, worldwide board. |
| Harbour Energy | sitemap (SuccessFactors) | careers.harbourenergy.com/sitemap.xml, city slugs | n/a | 2 | UK and target-city pages only. |
| Ineos | sitemap | careers.ineos.com/sitemap.xml | ~130 | 4 | Own careers site, mostly plant roles; 126 job pages still to open over the next runs. |
| European Stability Mechanism | oracle (custom) | host `ebuz.fa.em2.oraclecloud.com`, site `CX` | 4 | 2 | Oracle HCM behind vacancies.esm.europa.eu. |
| SCOR | oracle (custom) | host `fa-errt-saasfaprod1.fa.ocs.oraclecloud.com`, site `CX_2001` | 174 | 19 | Linked from scor.com/en/careers. |

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Vermilion Partners | Homepage is a JavaScript redirect to a parked "/lander" page. | No careers page. |
| Arcano | arcano.com resets the connection for plain clients. | Unreachable. |
| Leonardo & Co | Absorbed by Houlihan Lokey; leonardo.com is the unrelated defence group. | No careers site of its own. |
| Sofina | Editorial careers page, no vacancy list or ATS link. | No listings. |
| Napier Park | Site answers 502; no board on Greenhouse, Lever, Ashby or SmartRecruiters. | Unreachable. |
| Hong Kong Exchanges and Clearing | Editorial careers section; vacancy portal answers 502. | Unreachable. |
| Aviva | careers.aviva.co.uk answers 403. | Bot protection. |
| NN Group | nn-careers.com vacancies are a JavaScript search, sitemap has no job pages. | JavaScript portal, no feed. |
| Ageas | ageas.com answers 403. | Bot protection. |
| Lancashire | Careers page is a 1.8 kB JavaScript shell. | No listings. |
| Aspen Insurance | aspen.co redirects to Sompo and answers 403; careers.aspen.co answers 502. | Bot protection / unreachable. |

## Added on 2026-12-03 (evening routine)

The wishlist had no new rows. Backlog rows taken in order: Altium Capital through Itochu (Tiers 1, 2, 4, 5). Three rows were already in the registry and did not use a slot: M&G Investments (M&G), Mako Group (Mako) and Enel Trade (ENEL, Enel group). Plain HTTP only. "Postings" is the raw count the source reported; "In scope" is the count the run log printed after the scope filter. The backlog still holds 76 rows, so no new candidates were appended. Cloudflare answered 429 or 520 to the Workday and CMS endpoints below; those are recorded as manual and worth a retry on a later evening.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Oanda | workday | `oanda` / wd10 / `External` | 32 | 5 | Linked from oanda.com/group/join-oanda; roles mostly Warsaw, Krakow, Singapore and North America. |

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Altium Capital | altiumcapital.com resets the connection for plain clients; no ATS board found. | Unreachable. |
| Quayle Munro | Redirects to hl.com (Houlihan Lokey). | No careers site of its own. |
| IMAP | Nav links a Careers at IMAP page that answers 404. | No listings. |
| Hanover Partners | WordPress site with no careers page. | No careers page. |
| Ricerca Finanziaria | Site resets the connection for plain clients. | Unreachable. |
| Sodali & Co | Careers page lists roles only as LinkedIn links. | No feed. |
| Keensight Capital | No careers page (404). | No careers page. |
| Chenavari Investment Managers | Careers page is process text plus a spontaneous application form. | No listings. |
| MetLife Investment Management | metlife.com 403, investment-management.metlife.com 502. | Bot protection / unreachable. |
| AllianceBernstein | Workday `abglobal` / wd1 / `alliancebernsteincareers` found on the careers page; CXS API answers 429 behind a Cloudflare challenge. | Bot protection; retry later. |
| Allfunds | Workday `allfunds` / wd103 / `Allfunds_External_Career_Site` found in the careers script bundle; CXS API answers 429 behind a Cloudflare challenge. | Bot protection; retry later. |
| Admiral Markets | admiralmarkets.com answers 403. | Bot protection. |
| ADM Investor Services | Homepage has no careers link; /careers does not connect. | No careers page. |
| Gibson Shipbrokers | Site does not answer plain clients. | Unreachable. |
| CMB.TECH | cmb.tech/vacancies is server-rendered (about 3 roles, Recruitee `cmbtech` behind it) but answers 520 to the adapter's User-Agent. | Bot protection; few roles anyway. |
| Tamoil | No careers page (404). | No careers page. |
| Oiltanking | One-page site, no careers section. | No listings. |
| Marubeni | /en/recruit answers 403. | Bot protection. |
| Itochu | Japanese new-graduate recruiting pages only. | No EMEA vacancy feed. |

## Added on 2026-12-04 (evening routine)

The wishlist had no new rows. Backlog rows taken in order: Toyota Tsusho through Artemis Investment Management (Tiers 5, 6 and 7). Four rows were already in the registry and did not use a slot: FTSE Russell (LSEG), Lazard Asset Management (Lazard), Pictet Asset Management (Pictet) and Newton Investment Management (BNY). Plain HTTP only. "Postings" is the raw count the source reported; "In scope" is the count kept by the scope filter. Tier 3 stays dropped. After processing, 52 rows were left in the tier tables, so 40 new candidates were appended (Tiers 1, 2, 4, 5, 6, 7 and 8).

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Pelagos Insurance Capital (Fidelis) | sitemap (listing links) | careers-culture page of pelagosinsurancecapital.com | 3 | 3 | Fidelis rebranded to Pelagos; WordPress job pages with JSON-LD. |
| Marathon Asset Management | sitemap (listing only) | marathonfund.com/careers, iCIMS `careers-marathonfund` | 14 | 0 | iCIMS job pages need the iframe, so title, department and location are read from the server-rendered list; mostly New York. |
| Royal London Asset Management | sitemap | jobs.royallondon.com/sitemap.xml | 36 | 9 | Whole Royal London Group SuccessFactors board (UK, Dublin); RLAM hires on it. |
| Dimensional Fund Advisors | ashby | board `dimensional` | 13 | 0 | San Francisco and Shenzhen only today. |

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Toyota Tsusho | No careers or vacancy page on the English site (/english/careers and /english/recruit answer 404); no ATS link found. | No careers page. |
| Touton | Careers page is a text block with an application button; no vacancy list or ATS link. | No vacancy list. |
| Barry Callebaut | barry-callebaut.com answers 403 to plain clients; no feed reachable. | Bot protection (403). |
| Arch Capital | Workday site archgroup.wd1.myworkdayjobs.com/careers found on the careers page, but the CXS API answers 429 (Cloudflare challenge) to plain clients; retry later. | Bot protection (429); Workday site `archgroup` / wd1 / `careers` known, retry later. |
| Convex | Pinpoint board (convexin.pinpointhq.com, /postings.json answers) but no Pinpoint adapter and no second employer on it; keep manual until one exists. | Needs a Pinpoint adapter (`/postings.json` works); only one employer so far. |
| CreditSights | creditsights.com has no careers page (404); hiring runs through Fitch Group. | No careers page. |
| Edmond de Rothschild | Careers page links to a JobTeaser company page (JavaScript, no feed). | JobTeaser, JavaScript. |
| Bordier | No careers link on the homepage or /en/careers (404). | No careers page. |
| Insight Investment | No careers page on insightinvestment.com (/careers answers 404); BNY group hiring, see the BNY entry. | No careers page. |
| Mondrian Investment Partners | Careers and graduate programme pages are static text with no vacancy list or ATS link. | No vacancy list. |
| Brooks Macdonald | brooksmacdonald.com answers 403 to plain clients. | Bot protection (403). |
| Kempen (Van Lanschot Kempen) | Next.js careers site; the vacancy list is rendered client side, no feed found. | Client-rendered Next.js list. |
| Fundsmith | No careers page or vacancy list on the site. | No careers page. |
| Bridgewater Associates | Job openings list is client rendered; the .rss link answers but is an empty channel dated 2023. | Client-rendered list, empty RSS. |
| Impax Asset Management | HiBob careers site; /api/job-ad answers with companyIdentifier header but there is no HiBob adapter and no second employer on it. | Needs a HiBob adapter (`/api/job-ad` with `companyIdentifier` header works); only one employer so far. |
| Artemis Investment Management | Careers page is text only, no vacancy list or ATS link found. | No vacancy list. |

## Added on 2026-12-05 (evening routine)

The wishlist had no new rows. Backlog rows taken in order: Cairn Corporate Finance through ArcelorMittal (Tiers 1, 2, 4 and 5). Three rows were already in the registry and did not use a slot: Carlyle AlpInvest (The Carlyle Group), Rothschild & Co Wealth Management (Rothschild & Co) and Volcafe (ED&F Man). Plain HTTP only. "Postings" is the raw count the source reported; "In scope" is the count kept by the scope filter. After processing, 69 rows were left in the tier tables, so no new candidates were appended. Tier 3 stays dropped.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Neumann Kaffee Gruppe | workday | `nkg` / wd103 / `nkg` | 10 | 10 | Linked from nkg.net/career; the CXS API answers 429 to a bare curl but the adapter got through. |
| ArcelorMittal | custom (`oracle`) | `emfg.fa.em4.oraclecloud.com` / `CX_4001` | ~790 | 161 | Oracle HCM site linked from the Luxembourg careers page; global board, kept rows are mostly industrial roles in FR and LU. |

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Cairn Corporate Finance | No careers page on cairnfin.com (/careers answers 404). | No careers page. |
| Carlsquare | Personio account carlsquare-gmbh (/xml feed works); German offices only, no Personio adapter. | Needs a Personio adapter; one employer, out of geography. |
| Marlin & Associates | Site resets the connection for plain clients. | Unreachable. |
| Gleacher Shacklock | Site fails TLS verification (hostname mismatch). | Unreachable. |
| HIG Capital | No careers page (/careers answers 404), no ATS link. | No careers page. |
| Lone Star Funds | No careers page or vacancy list. | No careers page. |
| Castlelake | Careers page is a spontaneous-CV form only. | No vacancy list. |
| MV Credit | mvcredit.com redirects to clearlake.com/credit, which answers 403. | Bot protection (403). |
| Equistone Partners Europe | Homepage has no careers link. | No careers page. |
| Partners Capital | Site answered 502 through the proxy. | Unreachable today; retry later. |
| Palatine Private Equity | Site answered 502 through the proxy. | Unreachable today; retry later. |
| Sumitomo Mitsui Trust Bank | English recruit page is static text for Japanese new-graduate hiring. | No EMEA vacancy feed. |
| AlphaValue | Tiny homepage with no careers section. | No careers page. |
| Oriel Securities | Site answered 502 through the proxy. | Unreachable today; retry later. |
| Phibro | No careers page (404); jobs.pahc.com is Phibro Animal Health, unrelated. | No careers page. |
| Orion Commodities | No careers page (404). | No careers page. |
| Pavilion Energy | Acquired by Shell; site redirects to shell.com.sg, no careers page of its own. | No careers site of its own. |
| Aegean Marine Petroleum | aegeanmarine.com answers 403. | Bot protection (403). |

## Added on 2026-12-06 (evening routine)

The wishlist had no new rows. Backlog rows taken in order: Tata Steel Europe through Nomura Asset Management (Tiers 5, 6 and 7). Three rows were already in the registry and did not use a slot: GAM Investments (entry GAM), Anima Holding (entry Anima SGR) and AXA Investment Managers (now BNP Paribas Asset Management, entry BNP Paribas). Plain HTTP only. "Postings" is the raw count the source reported (Murex derived from the run totals); "In scope" is the count kept by the scope filter. After processing, 85 rows were left in the tier tables after appending 40 new candidates (Tiers 1, 2, 4, 5, 6 and 7); Tier 3 stays dropped.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Murex | workday | `murex` / wd3 / `MurexCareerPage1` | ~69 | 22 | Linked from murex.com/en/careers; bare curl gets 429 from Cloudflare but the adapter got through after retries. |
| Numerix | greenhouse | board `numerix` | 10 | 1 | Mostly New York, Tokyo and remote roles. |
| Capital Fund Management | sitemap | `jobs.cfm.com/sitemap.xml`, pattern `jobs\.cfm\.com/job/` | 24 | 5 | SuccessFactors career site linked from cfm.com/join-us; Paris, London and New York roles, no JSON-LD (title and location from page metadata). |

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Tata Steel Europe | tatasteeleurope.com fails TLS verification; tatasteelnederland.com answers 403. | Unreachable / bot protection. |
| Axioma | axioma.com answered 502 through the proxy. | Unreachable today; retry later. |
| Clearwater Analytics | cwan.com/company/careers has no job list or ATS link; slug probes on the five open ATS APIs found nothing. | No feed found. |
| Aegon Asset Management | /en/careers answers a 404 page; no ATS link. | No careers page. |
| Troy Asset Management | Tiny site with no careers section. | No careers page. |
| Mirova | /en/careers is 404; no ATS link. | No careers page. |
| Sand Grove Capital | Wix site with no careers page. | No careers page. |
| Lindsell Train | No careers page (404). | No careers page. |
| JO Hambro Capital Management | Connection reset for plain clients. | Unreachable. |
| Waverton Investment Management | Now part of W1M; w1m.com/careers has no job list or ATS link. | No vacancy list. |
| Coutts | jobs.coutts.com answers 403. | Bot protection (403). |
| Arrowgrass Capital | Expired TLS certificate. | Unreachable. |
| Quoniam | Careers page embeds an Abacus Umantis portal; Frankfurt only, no public feed. | Out of geography, no feed. |
| Eurizon | Careers page links to no ATS or feed. | No feed found. |
| Ashmore Group | Static careers page without a job list. | No vacancy list. |
| Premier Miton | /careers is 404; WordPress site with no vacancy list. | No careers page. |
| Nomura Asset Management | Japan-based site with no careers link or feed. | No careers page. |

## Added on 2026-12-07 (evening routine)

The wishlist had no new rows. Backlog rows taken in order: Clearsight Advisers through Kuwait Petroleum International (Tiers 1, 2, 4 and 5; Tier 3 stays dropped). Four rows were already in the registry and did not use a slot: Infracapital (hires on the M&G Workday portal, entry M&G), Landesbank Baden-Württemberg (entry LBBW), Portzamparc (BNP Paribas Portzamparc, entry BNP Paribas) and Gerald Metals (now Gerald Group, entry Gerald Group). Plain HTTP only. "Postings" is the raw count the adapter returned; "In scope" is not split per company tonight (the run log gives only totals: 290 postings kept across the three sources, 1,720 rows dropped by the scope filter, mostly JLL). After processing, 62 rows were left in the tier tables, so no new candidates were appended.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Savills | sitemap (RSS) | `careers.savills.com/jobs.rss`, pattern `careers\.savills\.com/jobs/` | 25 | 25 kept (4 valuation/advisory, 3 sales & trading) | Teamtailor; mostly UK real estate roles. |
| Knight Frank | workday | `knightfrank` / wd103 / `KF` | 29 | 29 kept (1 sales & trading) | Linked from knightfrank.com/careers; hit 429s from Workday but succeeded after retries. |
| JLL | workday | `jll` / wd1 / `jllcareers` | 236 | 236 kept (mostly non-finance functions) | Worldwide board linked from jll.com; most of the 1,720 filtered rows came from here. |

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Clearsight Advisers | clearsightadvisers.com answered 502 through the proxy. | Unreachable; retry later. |
| Eastdil Secured | Now Eastdil Secured Savills; static careers page with no job list. | No vacancy list. |
| Cushman & Wakefield | careers.cushmanwakefield.com, ~2,100 roles; sitemap lists ~6,600 URLs with no location, Workday link is internal only. | No location without opening every page. |
| CBRE | Avature portal; plain clients get an empty HTTP 202 (bot challenge). | Bot protection. |
| Dalmore Capital | /careers 404, no ATS link. | No careers page. |
| Arjun Infrastructure Partners | 403 to non-browser clients. | Bot protection. |
| Synova Capital | Empty 114-byte shell for plain clients. | No careers page. |
| Penta Capital | /careers 404, no vacancy list. | No careers page. |
| Handelsbanken | Client-rendered vacancies page, no feed. | JavaScript only. |
| Belfius | jobs.belfius.be is SuccessFactors with a sitemap, but Belgium only. | Out of geography. |
| Aurel BGC | 403 to non-browser clients. | Bot protection. |
| Louis Capital Markets | Site answered 502 through the proxy. | Unreachable; retry later. |
| Klesch Group | /careers 404, no vacancy list. | No careers page. |
| Petrogas | Expired TLS certificate. | Unreachable. |
| Euronav | Now CMB.TECH; careers page has only a Recruitee spontaneous-application form. | No vacancy list. |
| Verbund | Careers URLs 404, karriere.verbund.com 502. | No ATS found. |
| Kuwait Petroleum International | WordPress careers page without a job list. | No vacancy list. |

## Added on 2026-12-08 (evening routine)

The wishlist had no new rows. Backlog rows taken in order: Noble Group through Alken Asset Management and Banor SIM (Tiers 5 to 7; Tier 3 stays dropped). Three rows were already in the registry and did not use a slot: UBS Asset Management (hires on the UBS portal, entry UBS), Winton Group (entry Winton) and Brewin Dolphin (now RBC Wealth Management UK, hires on jobs.rbc.com, entry RBC). Plain HTTP only. "Postings" is the raw count the board returned; "In scope" is what survived the scope filter. After processing, 39 rows were left in the tier tables, so 40 new candidates were appended across Tiers 1, 2, 4, 5, 6, 7 and 8.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Sustainalytics | workday | `morningstar` / wd5 / `morningstar` | 150 | 2 | Sustainalytics hires on the Morningstar Workday site; Workday answered 429 several times but succeeded after retries. |
| Prudential Regulation Authority | custom `oracle` | `eoff.fa.em1.ukg.oraclecloud.com` / `CX_1001` | 18 | 0 | Bank of England Oracle HCM site. |
| Mastercard | workday | `mastercard` / wd1 / `CorporateCareers` | 479 | 3 | Only city-level location facets, so the scope filter does the narrowing. |
| Gallagher | custom `jibe` | `jobs.ajg.com` | ~1,160 | 217 | iCIMS/Jibe; mostly insurance broking roles. |
| Sycomore Asset Management | smartrecruiters | `SycomoreAssetManagement` | 2 | 1 | Paris internship posting. |

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Noble Group | Wound down and restructured; no careers page. | No careers page. |
| SWIFT | swift.com answers 403, careers.swift.com 502. | Bot protection / unreachable. |
| Visa Europe | visa.com 403, jobs.visa.com connection reset; Workday guesses 404. | Bot protection. |
| DNCA Finance | Static careers page, no job list or ATS link. | No vacancy list. |
| La Française | TLS hostname mismatch. | Unreachable. |
| Moneta Asset Management | moneta-am.com resets the connection; no careers link on moneta.fr. | Unreachable. |
| Fideuram Asset Management | fideuramassetmanagement.lu answers 502; fideuram.it has no job list. | Unreachable / no list. |
| Stenham | Site redirects to a disclaimer; no careers section. | No careers page. |
| Rahn+Bodmer | rexx portal whose list is filled by JavaScript. | JavaScript only. |
| Gonet | TLS verification fails. | Unreachable. |
| Union Investment | Careers 404 / 502; Frankfurt-based. | Out of geography, no feed. |
| Sarasin & Partners | Static join-us page. | No vacancy list. |
| Epsilon SGR | Redirects to Eurizon Capital, which has no job list. | No vacancy list. |
| Alken Asset Management | No careers link on the site. | No careers page. |
| Banor SIM | Site answered 502 through the proxy. | Unreachable; retry later. |

## Added on 2026-12-09 (evening routine)

The wishlist had no new rows. Backlog rows taken in order: Quantuma through Arca Fondi SGR (Tiers 1, 2, 4, 5, 6 and 7; Tier 3 stays dropped). Fourteen rows were already in the registry and did not use a slot: Close Brothers Corporate Finance, Montagu, Pollen Street, Brookfield, Blue Owl, Pantheon, IMC, Cantor Fitzgerald Europe, Investec Capital, SIX Digital Exchange (SIX Group portal), Tradeweb, Centrica Energy, Moody's Investors Service and ESMA. Plain HTTP only. "Postings" is what the source returned and was kept after the scope filter; where the log only prints the kept rows the raw count is not known. After processing, 45 rows were left in the tier tables, so 40 new candidates were appended across Tiers 1, 2, 4, 5, 6, 7 and 8.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Quantuma | sitemap (RSS) | `https://careers.k3advisorygroup.com/jobs.rss` | 11 | 11 | Teamtailor career site of K3 Advisory Group (Quantuma's parent); UK-heavy, mostly non-finance roles. |
| Cerved Rating Agency | workday | `cerved` / wd3 / `Cerved` | 4 | 4 | Cerved Group Workday site; Italy only. Workday answered 429 repeatedly on detail pages, retries succeeded. |

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Trinity Corporate Finance | trinitycf.com is parked; the firm's own site answered 502. | Unreachable. |
| Sabre Capital | Site answered 502; no careers page found by search. | Unreachable. |
| Hampleton Partners | Static careers page (Frankfurt internship by email). | No vacancy list. |
| Gambit Corporate Finance | Site answered 502. | Unreachable. |
| Harwood Capital | Static site with no careers link. | No careers page. |
| BC Partners | /careers redirects to the homepage; no job list or ATS. | No careers page. |
| Lyceum Capital | 114-byte JavaScript shell; the Ashby board `lyceum` belongs to an unrelated company. | JavaScript only. |
| Centerbridge Partners | Open Roles block rendered by JavaScript; careers@ email only. | JavaScript only. |
| Sagard | Static careers pages; Portage Greenhouse board answers 404. | No feed. |
| Equiduct | One plain WordPress vacancy page (Head of France) without JSON-LD; the sitemap reader returned 0 postings. | No feed. |
| Taurus Petroleum | Site answered 502; search found no careers page. | Unreachable. |
| Sinochem | sinochem.com/en answers 403. | Bot protection. |
| Cosco Shipping Trading | Site answered 502; only third-party listings for other COSCO entities. | Unreachable. |
| Egan-Jones | JavaScript single-page app, careers@ email only. | JavaScript only. |
| Creditreform Rating | Site answers 401 to non-browser clients. | Bot protection. |
| Banco de España | Static convocatorias pages in Spanish; Madrid is outside target cities. | No feed, out of geography. |
| AMF | Recruitment page shows a maintenance notice; no ATS link. | Unreachable / no list. |
| Arca Fondi SGR | Salesforce community shell; no careers link, guessed paths 404. | No careers page found. |

## Added on 2026-12-10 (evening routine)

The wishlist had no new rows. Backlog rows taken in order: Dowgate Capital through Petraco (Tiers 1, 2, 4, 5 and 6 as they stood; Tier 3 stays dropped). None of the 20 was already in the registry. Plain HTTP only. After processing, 65 rows were left in the tier tables, so no new candidates were appended. Workday answered 429 repeatedly on detail pages (Cloudflare); the adapter's retries kept the list but not every detail.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Aurelius | workday | `aureliusinvest` / wd3 / `AURELIUS` | 18 | 1 | Linked from career.aurelius-group.com; mostly operating-partner and practice roles, few in target scope. |

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Dowgate Capital | Five-page WordPress site, no careers or vacancies page. | No careers page. |
| Allenby Capital | Three-page site, no careers page. | No careers page. |
| Rothschild Martin Maurel | Hires on the Rothschild & Co careers site, which answers 403 (Cloudflare challenge) to plain HTTP. | Bot protection. |
| Ambrosetti | Static job-opportunities page with no vacancy list or ATS; login-only application flow. | No feed. |
| Churchill Asset Management | Five-page WordPress site, no careers page (roles sit on the Nuveen portal). | No careers page. |
| Chequers Capital | Static site, no careers page. | No careers page. |
| Vision Capital | visioncapital.com answers 410 Gone. | Unreachable. |
| Gilde Buy Out Partners | Rebranded Rivean Capital; five-page site with no careers page. | No careers page. |
| Omnes Capital | Careers page only links to the firm's LinkedIn jobs page (not scraped). | No feed. |
| Weinberg Capital Partners | Static site, no careers page. | No careers page. |
| Montefiore Investment | Static Talents page with an application form, no vacancy list. | No vacancy list. |
| Seven2 | Static Talents section, no vacancy list or ATS. | No vacancy list. |
| Latour Capital | Site did not answer; search found no careers page. | Unreachable. |
| Turquoise Global Holdings | Part of LSEG (LSEG Workday entry already live); turquoise.plus did not answer. | Unreachable; covered by LSEG. |
| Baymarkets | Four-page press-release site, no careers page. | No careers page. |
| Spectron | Small static site, no careers page or ATS link. | No careers page. |
| Leonteq | Open-positions page is a 4 KB JavaScript shell with no feed. | JavaScript only. |
| Banca Finnat | Recruitment desk is a CV upload form, no vacancy list. | No vacancy list. |
| Petraco | 114-byte JavaScript shell, no careers page reachable. | JavaScript only. |

## Added on 2026-12-11 (evening routine)

The wishlist had no new rows. Backlog rows taken in order: Ocean Network Express through Bain & Company (Tiers 5, 6, 7 and 8 as they stood; Tier 3 stays dropped). Nine rows were already in the registry and did not use a slot: Sucres et Denrées (Sucden), the ACPR (Banque de France), Cubist (Point72), Mediolanum (Banca Mediolanum), Nordea Asset Management (Nordea), Lyxor (Amundi), GAM Systematic (GAM), Kleinwort Hambros (Union Bancaire Privée) and Man FRM (Man Group). Plain HTTP only. After processing, 36 rows were left in the tier tables, so 40 new candidates were appended (Tiers 1, 2, 4, 5, 6, 7, 8).

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Ofi Invest | sitemap (listing only) | www.ofi-invest.com/fr/carriere/nos-offres, `index_item_regex`, `fetch_pages: false` | 14 (8 after dedupe) | 2 | Own server-rendered board, Paris and Issy-les-Moulineaux; many internships (stage) and CDIs. Title and city read from the listing. |

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Ocean Network Express | No ATS link or job list on the 680 KB careers page; careers subdomain answers 502. | JavaScript / unreachable. |
| Argor-Heraeus | Site resets the connection for plain HTTP clients; no careers page reachable. | Unreachable. |
| Valcambi | WordPress careers page answers 403 on repeat plain requests; no job feed seen. | Bot protection. |
| Metinvest | metinvestholding.com careers page is editorial (succession pool, programmes) with no vacancy list; metinvest.com resets the connection. | No vacancy list. |
| ARC Ratings | Generic join-us page inviting speculative applications. | No vacancy list. |
| Prometeia | Angular single-page app, no sitemap, no board under the name on Lever, Greenhouse or Workable (Workable answered 429). | JavaScript only. |
| Ostrum Asset Management | Offers are on recrutement.bpce.fr, a JavaScript app whose robots.txt disallows job paths. | JavaScript only. |
| Tobam | Static careers page with an editorial block, no job list or ATS link. | No vacancy list. |
| Groupama Asset Management | Static list of a few offers linking to the Groupama Gan Recrute portal (JavaScript). | JavaScript only. |
| Montpensier Finance | www host fails TLS; montpensier.com redirects to Montpensier Arbevel, which has no careers page. | No careers page. |
| Ellipsis Asset Management | One-page 5 KB site. | No careers page. |
| Sloane Robinson | One-page 3 KB site. | No careers page. |
| Crabel Capital | Careers page offers only a Future Opportunities talent-community form. | No open positions. |
| Quaestio Capital | WordPress site; /en/careers is 404; www host has a certificate hostname mismatch. | No careers page. |
| Oxford Asset Management | Join-us page mentions vacancies and an email address; the WordPress REST API exposes no vacancy type. | No feed. |
| Bellevue Group | Career page lists no vacancies, spontaneous applications by email. | No vacancy list. |
| McKinsey & Company | mckinsey.com and its sitemap time out for plain clients. | Bot protection / JavaScript. |
| Boston Consulting Group | bcg.com answers 403 to non-browser clients, sitemap included. | Bot protection. |
| Bain & Company | Find-a-role is a JavaScript search; the 3 MB sitemap holds no job URLs. | JavaScript only. |

## Added on 2026-12-12 (evening routine)

The wishlist had no new rows. Backlog rows taken in order: Hannam & Partners through Prax Group (Tiers 1, 2, 4 and 5 as they stood; Tier 3 stays dropped). Two rows were already in the registry and did not use a slot: Generali Real Estate (Generali Investments) and ICE Futures Europe (ICE). Plain HTTP only. After processing, 54 rows were left in the tier tables, so 40 new candidates were appended (Tiers 1, 2, 4, 5, 6, 7, 8).

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Spreadex | sitemap (RSS) | careers.spreadex.com/jobs.rss | 1 | 0 (not separately logged; the single role is customer support) | Teamtailor career site; the RSS feed lists every opening. |

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Hannam & Partners | WordPress careers page, no vacancy list or ATS link. | No vacancy list. |
| Catalyst Corporate Finance | Site answers 502 through the proxy for plain clients. | Unreachable. |
| Banca Leonardo | Site answers 502 through the proxy for plain clients. | Unreachable. |
| Sanderson Capital Partners | Server disconnects plain HTTP clients. | Unreachable. |
| Alpha Associates | Careers page points to open positions but the HTML has no list or ATS link. | JavaScript / no list. |
| Oquendo Capital | Connection reset. | Unreachable. |
| Jacobs Holding | Server disconnects plain clients. | Unreachable. |
| Cabot Square Capital | Static site, /careers is 404. | No careers page. |
| Bridges Fund Management | Editorial careers page on WordPress, no ATS link or feed. | No vacancy list. |
| GFI Group | 403 to non-browser clients. | Bot protection. |
| OTC Global Holdings | 403 to non-browser clients. | Bot protection. |
| MTS Markets | Static careers text, no vacancy list. | No vacancy list. |
| Trading Technologies | WP Job Manager list loaded by JavaScript; REST endpoint behind a Cloudflare challenge. | Bot protection. |
| Sahara Energy | 403 to non-browser clients. | Bot protection. |
| Kolmar Group | TLS certificate hostname mismatch. | Unreachable. |
| Sojitz Europe | Group recruiting page covers Japan only. | No European feed. |
| Wallenius Wilhelmsen | Workday board `walwil` / wd3 / `WalleniusWilhelmsen` found on the careers page, but every request answers 429 from here. Retry as `workday`. | Rate limited. |
| Oxbow Energy | oxbowenergy.com is a parked domain; oxbowcorp.com is a stub. | No careers page. |
| Prax Group | Connection reset on the main host. | Unreachable. |

## Added on 2026-12-13 (evening routine)

The wishlist had no new rows. Backlog rows taken in order: Evercore ISI Europe through Ellerston (Tiers 1, 2, 4, 5, 6 and 7 as they stood; Tier 3 stays dropped). 29 rows were already in the registry under another spelling or parent and did not use a slot (Evercore, Cavendish, Clearwater International, Kroll for Duff & Phelps, Canaccord Genuity, Berenberg, Oakley Capital, Eurazeo for Idinvest, Ardian, Azimut, Cboe, Bloomberg, Oanda, CME Group for NEX, Euronext for CC&G and Euronext Dublin, MSC, ADM, Mercuria, Cargill, Glencore, Gunvor, CSSF, EBRD, S&P Global for Markit, Moody's, DNCA Finance, Federated Hermes, Tages Group). Plain HTTP only. After processing, 45 rows were left in the tier tables, so 40 new candidates were appended (Tiers 1, 2, 4, 5, 6, 7, 8).

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Hill Dickinson | sitemap | careers.hilldickinson.com/sitemap.xml | 17 | 2 | Hireful portal; job pages have no JSON-LD, so title and meta description are used. Law firm, mostly legal roles. |

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Evolution Securities | evolutionsecurities.com is a parked domain for sale. | No careers page. |
| Dunedin Capital | Static site, team page only; greenhouse board `dunedin` is a US company. | No careers page. |
| Patron Capital | WordPress site, /careers is 404, only a recruitment privacy notice. | No vacancy list. |
| ETX Capital | Domain redirects to capital.com; its careers page shows no feed or ATS link. | No feed. |
| Saras | Site returns a 212-byte stub to plain clients. | No job list. |
| Alpha Trading Genève | Small static site, no careers page. | No careers page. |
| Sempra Trading | Careers on ADP (recruiting.adp.com), US-centred roles. | No feed, outside geography. |
| International Swaps and Derivatives Association | Careers page is a video page, no vacancy list. | No vacancy list. |
| Axiom Alternative Investments | Corporate site, no careers page. | No careers page. |
| Quantifi | TLS certificate hostname mismatch. | Unreachable. |
| H2O Asset Management | careers.h2o-am.com and the careers page reset the connection / answer 502. | Unreachable. |
| Eleva Capital | Fund site only, no careers page. | No careers page. |
| Notz Stucki | Connection reset. | Unreachable. |
| Pelham Capital | WordPress, /careers is 404. | No careers page. |
| Rubrics Asset Management | WordPress, /careers is 404. | No careers page. |
| Montrose Capital | WordPress, /careers is 404. | No careers page. |
| Brummer & Partners | Editorial career page, no vacancy list. | No vacancy list. |
| Orbis Investments | Careers page without vacancy list or ATS link. | No vacancy list. |
| Ellerston | Australian manager, /careers is 404. | No careers page, no European roles. |

## Added on 2026-12-14 (evening routine)

The wishlist had no new rows. Backlog rows taken in order: Greenhill Europe through L.E.K. Consulting (Tiers 1, 2, 4, 5, 6, 7 and 8 as they stood; Tier 3 stays dropped). 19 rows were already in the registry under another spelling or parent and did not use a slot (Greenhill for Mizuho EMEA, Mediobanca Advisory, Ambrosetti Finance, Hg Capital, Capza for Capzanine, Liquidnet Europe, Tullett Prebon Italia for TP ICAP, Tradition Group, Spectron Group, Axpo Trading, Uniper Global Commodities, Equinor Trading, Qontigo and Axioma Risk for Axioma, DBRS Morningstar, Mirabaud Asset Management, Syz Asset Management for Bank Syz, BlueCrest, Oliver Wyman for Marsh McLennan). Plain HTTP only. After processing, 46 rows were left in the tier tables, so 40 new candidates were appended (Tiers 1, 2, 4, 5, 6, 7, 8). "Postings" is what the endpoint returned (after the country facet where one is set); "In scope" is what survived the scope filter.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| SS&C Algorithmics | workday | `ssctech` / wd1 / `SSCTechnologies` + `locationCountry` facet (GB, FR, IE, LU) | 49 | 16 | Whole-of-SS&C board (~400 worldwide, mostly US and India); Algorithmics has no board of its own. No CH or IT roles listed. |
| Fiera Capital Europe | workday | `fieracapital` / wd3 / `Career` | 11 | 1 | Group-wide board, mostly Canada. |
| Roland Berger | smartrecruiters | company `rolandberger` | 215 | 16 | Mostly German roles; scope filter keeps target cities. |
| L.E.K. Consulting | sitemap (listing only) | lek.tal.net Europe job board, `index_item_regex` | 15 | 1 | tal.net tiles are server-rendered with location; job pages never opened. |

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Sandler Capital Advisory | Domain redirects to a parked lander page. | No careers page. |
| Cattaneo Zanetto & Co | Connection reset by the site. | Unreachable. |
| Paragon Partners | WordPress site, no careers page. | No careers page. |
| Abris Capital | WordPress site, /careers is 404. | No careers page. |
| Waterland Private Equity | waterland.nl/careers is 404; werkenvoorwaterland.nl is a Dutch recruitment site without a feed. | No feed. |
| Parquest Capital | parquestcapital.com and .fr answer 502 through the proxy. | Unreachable. |
| Hutton Collins | Domain redirects to a parked lander page. | No careers page. |
| Sunrise Brokers | 403 to non-browser clients. | Blocked. |
| Maersk Tankers | Cornerstone OnDemand portal (maersktankers.csod.com), JavaScript only. | No feed. |
| Stemcor | Corporate site, no careers page. | No careers page. |
| Bominflot | Connection reset by the site. | Unreachable. |
| Axyon AI | Client-rendered careers page, no vacancy list or ATS link in the HTML. | No feed. |
| Clarus Financial Technology | WordPress site, /careers is 404. | No careers page. |
| Modefinance | Static "lavora con noi" page, no vacancy list. | No vacancy list. |
| Hosking Partners | 502 through the proxy. | Unreachable. |
| Sandbar Asset Management | One-page JavaScript site, no careers page. | No careers page. |

## Added on 2026-12-15 (evening routine)

The wishlist had no new rows. Backlog rows taken in order: Gerald Eve through Ortec Finance (Tiers 1, 2, 4, 5 and 6; Tier 3 stays dropped). 5 rows were already in the registry under another spelling or parent and did not use a slot (Rothschild Five Arrows and Rothschild & Co, ICG Enterprise and ICG, Exane BNP Paribas and BNP Paribas, Gibson Shipping and Gibson Shipbrokers, Calastone on SS&C's Workday board / SS&C Algorithmics). Plain HTTP only. After processing, 61 rows were left in the tier tables, so no new candidates were appended. "Postings" is what the endpoint returned; "In scope" is what survived the scope filter.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Avison Young | sitemap (iCIMS) | `careers-avisonyounguk.icims.com/sitemap.xml` | 27 | 1 | UK iCIMS portal; job pages opened for title and location. Ireland and France have their own sites. |
| Carter Jonas | sitemap | `jobs.carterjonas.co.uk/sitemap.xml`, `/job/<uuid>` pages | 30 | 9 | Own job site; no JSON-LD, so title and meta description are used. Mostly surveying roles. |
| Saffery | sitemap (listing only) | two Kallidus `Search.aspx` boards, `index_item_regex` | 24 | 4 | Experienced and graduate boards; tables are server-rendered with location; job pages never opened. |
| World Fuel Services | workday | `wfscorp` / wd5 / `wfscareers` | 40 | 11 | World Kinect; Workday board linked from worldfuel.com/careers. |
| Barnett Waddingham | custom (`oracle`) | `fa-evup-saasfaprod1.fa.ocs.oraclecloud.com` / `CX_1` | 9 | 4 | Howden Group Oracle HCM site linked from the Howden page for Barnett Waddingham. |
| Ortec Finance | sitemap (RSS) | `careers.ortecfinance.com/jobs.rss` | 5 | 1 | Teamtailor career site; one request for all openings. |

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Gerald Eve | Now part of Newmark; geraldeve.com redirects to nmrk.com. | Blocked (403). |
| Colliers | colliers.com answers 403. | Blocked (403). |
| Azets | Job list is a JavaScript talent-portal widget (emea3.recruitmentplatform.com). | No feed. |
| Glendower Capital | Now CVC Secondaries; redirects to cvc.com, no vacancy list. | No careers page. |
| MML Capital | WordPress site, /careers is 404, no vacancy page linked. | No careers page. |
| Metric Capital Partners | Careers page is a 1.7 KB client-rendered shell. | No feed. |
| Montana Capital Partners | montanacapital.com is an unrelated US lender; the secondaries firm's site fails TLS verification. | Unreachable. |
| Bregal Freshstream | bregalfreshstream.com answers 502 through the proxy; bregal.com has no careers link. | Unreachable. |
| Capital Four | Emply career site, empty sitemap and "no jobs available" today. | No vacancies; switch to sitemap when roles appear. |
| Fundsquare | No careers page; the careers URL redirects to FE fundinfo (a different firm, Workable). | No careers page. |
| Intermodal | intermodal.com is CSX's rail product; no shipbroker careers page found. | No careers page. |
| Minerva Bunkering | /careers is 404 and the site resets the connection on retry. | Unreachable. |
| Redington | Now part of Gallagher; ajg.com sits behind an Incapsula bot challenge. | Blocked (bot challenge). |
| XPS Pensions | Vacancies load by JavaScript from a Webitrent portal. | No feed. |

## Added on 2026-12-16 (evening routine)

The wishlist had no new rows. Backlog rows taken in order: Finalyse through Broadridge (Tiers 6, 7 and 8; Tiers 1 to 5 were empty and Tier 3 stays dropped). 2 rows were already in the registry and did not use a slot (Triton Debt Opportunities, which hires through Triton Partners, and Mercer, whose careers page is careers.marsh.com, entry Marsh McLennan). Plain HTTP only. "Postings" is the size of the board where it was counted (approximate, from the endpoint); "In scope" is what survived the scope filter and was stored. 40 new candidates were appended to the backlog (39 rows were left after processing).

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Kyriba | workday | `kyriba` / wd5 / `Kyriba-Careers` | n/a (429 on facet probe) | 2 | Treasury software vendor; board linked from kyriba.com/company/careers. |
| Kearney | workday | `kearney` / wd504 / `External` | 139 | 26 | Whole board, no facet needed. |
| Wise | smartrecruiters | `wise` | 329 | 7 | Wise plc. The Greenhouse board "wise" is an unrelated US firm. |
| Adyen | greenhouse | `adyen` | 230 | 0 | Amsterdam, San Francisco, London among others; nothing matched the finance scope today. |
| Worldline | sitemap (SuccessFactors) | `jobs.worldline.com/sitemap.xml`, target-city slugs only | 203 | 5 | Mostly Eastern Europe and India; city is the first word of the slug. |
| Beazley | custom (`jibe`) | `careers.beazley.com` | n/a | 6 | iCIMS/Jibe API; the sitemap is access denied. |
| Capco | greenhouse | `capco` | 662 | 11 | London, Milan, Zurich, Glasgow among the stored rows. |
| Zanders | sitemap (RSS) | `careers.zandersgroup.com/jobs.rss` | n/a | 3 | Teamtailor career site. |
| Sia Partners | sitemap (listing) | `/en/opportunities?page=0..4` | ~100 | 8 | Drupal listing, job pages opened; mostly French consulting roles. |
| Charles River Associates | greenhouse | `charlesriverassociates` | 91 | 6 | London and Paris rows kept. |
| Broadridge | workday | `broadridge` / wd5 / `Careers` | 52 | 52 | Job-detail calls hit 429 several times during the run and were retried; the run itself succeeded. Re-check the location filter if the count looks too high. |

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Finalyse | Vacancies page renders no job list and links no ATS. | No feed. |
| Sciens Capital | Site fails TLS certificate verification from plain clients. | Unreachable. |
| Kharis Capital | Static 2001-era home page, /careers is 404. | No careers page. |
| Revolut | revolut.com answers 403; no public board under the name. | Blocked (403). |
| Hiscox | hiscox.com answers 403; careers.hiscox.com gives 502. | Blocked (403). |
| Oxera | Teamtailor board (oxera.teamtailor.com) with an empty jobs.rss today. | No vacancies; switch to sitemap with `rss_url` when roles appear. |
| Lane Clark & Peacock | careers.lcp.com sitemap lists only content pages; vacancy search is client-rendered. | No feed. |
| Simon-Kucher | Cornerstone OnDemand portal (simon-kucher.csod.com), JavaScript only. | No feed. |
| Arthur D. Little | Marketing careers pages only, no vacancy list or ATS link. | No vacancy list. |

## Added on 2026-12-17 (evening routine)

The wishlist had no new rows. Backlog rows taken in order: Allen & Company through Addax Energy (Tiers 2, 4 and 5; Tier 1 had only Allen & Company and Tier 3 stays dropped). None was already in the registry. Plain HTTP only. "Postings" is the size of the board where it was counted; "In scope" is what survived the scope filter and was stored. 40 new candidates were appended to the backlog.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Aksia | greenhouse | `aksia` | 15 | 1 | London investment role kept; rest New York / Athens. |
| Crestline Investors | custom (`bamboohr`) | `crestline` | 5 | 1 | Mostly Fort Worth. |
| Patrizia | sitemap (listing) | `/en/careers/jobs/` | 19 | 2 | TYPO3 listing, first office per role (Workday behind it); job pages not opened. |
| DTCC | custom (`oracle`) | `ebxr.fa.us2.oraclecloud.com` / CX_1 | ~405 | 0 | Almost all US; nothing in the target countries today. |
| Ampol | smartrecruiters | `ampol` | 121 | 44 | Australia / New Zealand retailer; locations mostly out of geography, kept rows are those the scope filter could not place. |

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Allen & Company | no public careers page | No feed / no careers page |
| Capiton | static career page, no job list | No feed / no careers page |
| Cobepa | no careers page | No feed / no careers page |
| Vam Partners | no careers page | No feed / no careers page |
| Lunar Capital | no careers page, site unreachable | Blocked |
| Tristan Capital Partners | no careers page (404) | No feed / no careers page |
| LaSalle Investment Management | no careers page (404) | No feed / no careers page |
| Kennet Partners | no careers page (404) | No feed / no careers page |
| Argentex | blocked/empty response | Blocked |
| Quantlab | 403 to plain clients | Blocked |
| Aquatic Capital | blocked/empty response | Blocked |
| Euromobiliare | site answers 503 | Blocked |
| Ginkgo Trading | JavaScript-loaded careers page | No feed / no careers page |
| ICIS | blocked/empty response | Blocked |
| Addax Energy | site unreachable | Blocked |

## Added on 2026-12-18 (evening routine)

The wishlist had no new rows. Backlog rows taken in order from Hamilton Lane Advisors through Datasite: 20 new employers plus 23 rows that were already in the registry (Hamilton Lane, Fenchurch Advisory, Canaccord Genuity, Aon, Kroll, Inflexion, LDC, ICG, Investec x2, LSEG, Equita, Peel Hunt, Redburn, Mitsui & Co, Statkraft, Vattenfall, Mabanaft, Federated Hermes, Marshall Wace, Systematica, Azimut, Janus Henderson). Plain HTTP only. "Postings" is the size of the board where it was counted; "In scope" is what survived the scope filter and was stored. 40 new candidates were appended to the backlog (the registry is nearly saturated, so candidates are smaller names).

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Datasite | workday | `datasite` / wd1 / `datasite` | 6 | 6 | Linked from datasite.com careers page; London, Paris, Milan sales roles. |
| ISS Market Intelligence | workday | `issgovernance` / wd1 / `ISScareers` | 53 | 2 | Whole ISS STOXX board. Workday answered 429 for a few seconds before succeeding. |
| Lloyd's Market Association | custom (`bamboohr`) | `lmalloyds` | 2 | 1 | London; one speculative application row dropped by scope. |
| KfW | sitemap | `jobs.kfw.de/sitemap.xml`, pattern `ac=jobad` | ~80 | 0 | JSON-LD on job pages; mostly Frankfurt so nothing in scope yet; 18 pages still to open next run. |
| Brandes | sitemap (listing) | `brandes.com/careers`, pattern `/careers/details/` | 3 | 0 | San Diego manager; the three roles are US IT/data. |

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Vernon Partners | stub site (114 bytes), no careers page | No feed / no careers page |
| Oakley Advisory | TLS verification failure / 502 | Blocked |
| Arrowpoint Advisory | Cloudflare browser challenge on careers page | Blocked |
| Jamieson Corporate Finance | WordPress site, no careers page | No feed / no careers page |
| Rede Partners | static join-the-team page, no job list | No feed / no careers page |
| BME Group | grupobme.es resets the connection; bolsasymercados.es has no careers link | Blocked |
| Hauck Aufhaeuser Lampe | now Bethmann HAL, careers go to karriere.abnamro.de | No feed / no careers page |
| Orsted Trading | sitemap behind Azure WAF, JavaScript job search | Blocked |
| AM Best | Radware bot challenge | Blocked |
| Chatham Financial | 403 to plain clients | Blocked |
| Gravis Capital | connection reset | Blocked |
| Anthilia Capital Partners | "Lavora con noi" page with no job list | No feed / no careers page |
| Zenith Investment Partners | no careers page found | No feed / no careers page |
| Fondaco SGR | TLS failure | Blocked |
| Preqin | careers 404; part of BlackRock, whose Workday board is already scanned | No feed / no careers page |

## Added on 2026-12-19 (evening routine)

The wishlist had no new rows. Backlog rows taken in order from Bowers Advisory through Zeta Capital Partners: 20 new employers plus 2 rows already in the registry (Greenhill & Co, now part of Mizuho, covered by Mizuho EMEA; Idinvest Partners, now Eurazeo). Plain HTTP only. The queue still holds 73 rows, so no new candidates were appended.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Wafra Capital | custom (`wordpress`) | `wafra.com/wp-json/wp/v2`, type `positions` | 0 | 0 | Careers page has an empty "Open Positions" block; Cloudflare challenges curl but httpx passes. |

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Bowers Advisory | no careers page | No feed / no careers page |
| Tamesis Partners | no careers page | No feed / no careers page |
| Ion Pacific | placeholder careers page, applications by email | No feed / no careers page |
| Whitman Howard | 502 through the proxy, no careers page | Blocked |
| Dow Schofield Watts | parked domain, no careers page | No feed / no careers page |
| Valuescope | parked domain, no careers page | No feed / no careers page |
| finnCap Group | now Cavendish; one inline role, no feed | No feed / no careers page |
| Mooreland Partners | 502 through the proxy, no careers page | Blocked |
| Hamilton Bradshaw | no careers page | No feed / no careers page |
| Cairn Financial Advisers | 502 through the proxy, no careers page | Blocked |
| Shard Capital | 403 to plain clients | Blocked |
| Ambrian Capital | 502 through the proxy, no careers page | Blocked |
| Leumi ABL Corporate Finance | empty page to plain clients, no careers page | Blocked |
| Crédit Mutuel Equity | no careers page | No feed / no careers page |
| Cathay Capital | no careers page | No feed / no careers page |
| Abenex Capital | no careers page | No feed / no careers page |
| Horizon Capital Partners | parked domain, no careers page | No feed / no careers page |
| Isomer Capital | no careers page | No feed / no careers page |
| Zeta Capital Partners | no careers page | No feed / no careers page |

## Added on 2026-12-20 (evening routine)

The wishlist had no new rows. Backlog rows taken in order from Fremman Capital through Finastra: 20 new employers plus 3 rows already in the registry (Danske Markets, covered by Danske Bank; Autorité des marchés financiers; Jupiter Fund Management, covered by Jupiter Asset Management). Plain HTTP only. Only 50 rows were left in the queue, so 40 new candidates were appended (tiers 1, 2, 4, 5, 6, 7). Finastra's Workday site answered 429 to the job-detail requests several times (retries succeeded for 8 in-scope roles); watch it on the next run.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Council of Europe Development Bank | sitemap | `jobs.coebank.org/sitemap.xml`, pattern `/job/` | ~15 | 1 | SuccessFactors career site, Paris. |
| Verisk Maplecroft | custom (`oracle`) | `fa-ewmy-saasfaprod1.fa.ocs.oraclecloud.com`, site `CX_1` | ~100 | 4 | Whole Verisk board (Maplecroft is a business unit); scope filter does the rest. |
| Brunswick Group | greenhouse | `brunswickgroup` | 39 | 1 | Linked from the careers page. |
| FGS Global | greenhouse | `fgsglobal` | 22 | 2 | Includes the 2027 graduate programme, London. |
| Finastra | workday | `finastra` / `wd3` / `FINC` | 115 | 8 | Worldwide board, no facet. |

Posting counts for the sitemap and Oracle rows are estimates from the 291 total rows seen (16 in scope, 275 out of scope) minus the three exact counts.

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Fremman Capital | connection dropped, no careers page seen | Blocked |
| Invest Securities | redirects to all-invest.com, no job list or ATS link | No feed / no careers page |
| Gilbert Dupont | connection reset | Blocked |
| Sparta Commodities | 403 to plain clients | Blocked |
| Monecor London | placeholder page, no careers page | No feed / no careers page |
| Bomin Group | TLS verification fails, no careers page | Blocked |
| Nordic Investment Bank | Reachmee job list loaded in the browser | JavaScript-only portal |
| Mediolanum Gestione Fondi | no careers link on the site | No feed / no careers page |
| Kryalos SGR | TLS verification fails | Blocked |
| Heptagon Capital | no careers page | No feed / no careers page |
| Sanlam Investments | no careers page on the UK site | No feed / no careers page |
| Findlay Park Partners | no careers page | No feed / no careers page |
| Seilern Investment Management | 502 through the proxy | Blocked |
| Strategy& | PwC per-territory Phenom portals (DE only on its own host); UK covered by PwC UK | No feed / no careers page |
| Novantas | now Curinos; join-us page has no job list | No feed / no careers page |

## Added on 2026-12-21 (evening routine)

The wishlist had no new rows. Backlog rows taken in order from Ambromobiliare through AIG Europe: 20 new employers plus 6 rows already in the registry (Tikehau Ace Capital = Tikehau Capital; Phillips 66 International Trading = Phillips 66 (UK); Cepsa Trading = Moeve (Cepsa) Trading; MOL Trading = MOL Group; Saras Trading = Saras; Chubb Europe = Chubb). Plain HTTP only. 64 rows remain in the queue, so no new candidates were appended. The AIG Workday site answered 429 repeatedly (the adapter's retries succeeded); watch it on the next run. Postings = what the run log printed after the scope filter; "Total" adds the rows dropped as out of scope.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Golding Capital Partners | sitemap (listing) | `recruiting.goldingcapital.com/stellenangebote.html` | 7 total | 2 | Server-rendered German job portal, mostly Munich. |
| Iccrea Banca | custom (`oracle`) | `fa-exnq-saasfaprod1.fa.ocs.oraclecloud.com`, site `CX_1` | 10 total | 7 | Gruppo BCC Iccrea Oracle HCM site. |
| Hera Group | custom (`oracle`) | `hdbj.fa.em2.oraclecloud.com`, site `CX_1` | 91 total | 76 | Open-positions page redirects here; stands for Hera Trading. |
| Kroll Bond Rating Agency | greenhouse | `krollbondratingagency` | 68 | 0 | All roles outside the target countries today. |
| AIG Europe | workday | `aig` / wd1 / `aig` | ~367 total | 54 | Worldwide AIG board, no Europe-specific site. |

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Ambromobiliare | WordPress site, no careers page | No feed / no careers page |
| Italmobiliare | no careers page (all URLs 404) | No feed / no careers page |
| Investitori Associati | TLS verification fails | Blocked |
| Core Equity Holdings | TLS / proxy error | Blocked |
| Orlando Italy | 502 through the proxy | Blocked |
| Orfeo Capital | TLS hostname mismatch | Blocked |
| Spectrum Markets | 502 and expired TLS certificate | Blocked |
| BNL | no careers page; BNP Paribas group portal | No feed / no careers page |
| Invest Banca | no careers page | No feed / no careers page |
| Websim | no careers link on the site | No feed / no careers page |
| Eneco | JavaScript vacancy search, Netherlands only | JavaScript-only portal |
| A2A | Oracle HCM site found (`hdeh.fa.em3`, `CX_1`), REST API blocked by WAF (403) | Blocked |
| Iren | ASP.NET candidate portal, no feed | JavaScript-only portal |
| Valero Energy | Taleo career sections, no public feed | No feed / no careers page |
| Axesor | careers page answers HTTP 500 | Blocked |

## Added on 2026-12-22 (evening routine)

The wishlist had no new rows. Backlog rows taken in order from Mapfre through Management Solutions (tiers 6, 7 and the start of 8): 20 new employers plus 5 rows already in the registry (Partner Re = PartnerRe; QBE Europe = QBE; La Francaise = La Française; UBP = Union Bancaire Privée; Zanders Treasury = Zanders). Plain HTTP only. After processing 39 rows were left (under 60), so 40 new candidates were appended to tiers 1, 2, 4, 5, 6, 7 and 8 (tier 3 stays dropped); 79 rows are now queued. Postings = what the run left after the scope filter ("In scope"); "Total" is the raw board size where measured by curl. Everest Re's Workday job pages answered 429 several times (adapter retries kept 20 rows); watch it on the next run.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Mapfre | sitemap (SuccessFactors) | `jobs.mapfre.com/sitemap.xml`, Madrid and target-city slugs | ~120 total | 8 | Mostly Spain, Latin America and US; no target-city role today, Madrid head office kept. |
| UnipolSai | custom (`oracle`) | `hdix.fa.em3.oraclecloud.com`, site `CX_1` | n/a | 56 | Unipol group Oracle HCM site, mostly Italy. |
| Brit Insurance | sitemap (listing) | britpeople.my.salesforce-sites.com fRecruit list | ~4 total | 1 | Salesforce recruitment portal, server-rendered list. |
| Everest Re | workday | `everestre` / wd5 / `careers` | 69 | 20 | London underwriting and US roles. |
| Axis Capital | workday | `axiscapital` / wd1 / `axiscareers` | 65 | 12 | Global board. |
| Temenos | workday | `temenos` / wd103 / `Temenoscareers` | 43 | 1 | Banking-software vendor. |
| Quantexa | ashby | `quantexa` | n/a | 2 | London-led analytics software firm. |
| Elixirr | sitemap (JSON-LD) | `elixirr.com/en-gb/vacancies-sitemap.xml` | n/a | 4 | London consultancy. |
| Begbies Traynor | sitemap (listing) | `btguk.com/careers/all-vacancies` | ~11 total | 3 | Own site; UK insolvency and forensics roles. |

Totals for the nine live sources: 107 rows kept, 323 dropped as out of scope.

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| CNP Assurances | Talent-Soft portal (cnp-recrute.talent-soft.com), list is server-rendered but job pages have no location or JSON-LD | No feed |
| Covea | 502 through the proxy, no careers page reached | Blocked |
| FM Global | fm.com answers 502 through the proxy | Blocked |
| St James's Place | Cornerstone (csod) JavaScript career site | JavaScript-only portal |
| Fundamentum Asset Management | parked domain (.co.uk), .com answers 522 | No feed / no careers page |
| Nomisma | page states no open positions | No feed / no careers page |
| Cooper Parry | no vacancy list or ATS link in the HTML | No feed / no careers page |
| Baker Tilly | connection reset for plain clients | Blocked |
| Moore Kingston Smith | TLS hostname mismatch | Blocked |
| Wavestone | per-country softgarden sites (Germany feed exists, out of geography), no FR/UK/LU/CH feed | No feed |
| Management Solutions | editorial careers pages, no vacancy list | No feed / no careers page |

## Added on 2026-12-23 (evening routine)

The wishlist had no new rows. Backlog rows taken in order from BDT & MSD Partners through Brown Brothers Harriman (tiers 1, 2, 4): 20 new employers plus 1 row already in the registry (BlueBay Asset Management: hires on the RBC portal, entry RBC; it did not use a slot, so Computershare was the 20th). Plain HTTP only. After processing 58 rows were left (under 60), so 40 new candidates were appended to tiers 2, 4, 7 and 8 (tier 3 stays dropped); 98 rows are now queued. "Postings" = rows the run kept after the scope filter ("In scope"); raw size is given in Notes where known.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Solomon Partners | greenhouse | board `solomonpartnersprofessionals` | 3 | 0 | Board embedded on the experienced-professionals page; all 3 roles are New York / US. |
| CaixaBank | sitemap (SuccessFactors) | `caixabankcareers.com/sitemap.xml`, target-city and Madrid slugs | ~147 total | 0 | Almost all Spanish branch roles; 36 pages opened, all out of scope. |
| DekaBank | sitemap (SuccessFactors) | `karriere.deka.de/sitemap.xml`, Senningerberg/Luxembourg/London/Paris/Zurich/Frankfurt slugs | ~103 total | 0 | 40 pages opened, none in scope; 29 left for the next run (Frankfurt head office, Senningerberg IT roles). |
| Aareal Bank | sitemap (listing only) | `aareal-bank.com/en/careers/jobs-and-application/jobs` | 18 on list | 10 | Own TYPO3 list, title and location from the listing (`fetch_pages: false`); Wiesbaden-led. |

Totals for the four live sources: 10 rows kept, 79 dropped as out of scope.

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| BDT & MSD Partners | /careers answers 404, no careers page | No feed / no careers page |
| Union Square Advisors | JavaScript redirect to a parked lander | No feed / no careers page |
| Menzies LLP | Pinpoint (menzies.pinpointhq.com/postings.json, ~79 UK roles) but no Pinpoint adapter yet | Needs adapter (add a `pinpoint` kind when a second employer uses it) |
| PKF Littlejohn | opportunities.pkf-l.com answers 202 with empty body | Blocked / no feed |
| Twenty Four Asset Management | no careers page | No feed / no careers page |
| Charme Capital Partners | expired TLS certificate | Blocked |
| Pamplona Capital Management | connection reset for plain clients | Blocked |
| TA Associates | Getro portfolio job board | JavaScript-only portal |
| Summit Partners | Getro portfolio job board | JavaScript-only portal |
| Insight Partners | Getro portfolio job board | JavaScript-only portal |
| Allied Irish Banks | 403 to non-browser clients | Blocked |
| Banco Sabadell | no careers portal reachable (timeouts, 502) | Blocked |
| Nord/LB | editorial careers pages, no vacancy list | No feed |
| WH Ireland | connection reset for plain clients | Blocked |
| Brown Brothers Harriman | Workday tenant exists (429) but site name not public | No feed |
| Computershare | careers.computershare.com resets plain clients | Blocked |

## Added on 2026-12-24 (evening routine)

The wishlist had no new rows. Backlog rows taken in order from Bridgepoint Credit through Navios Maritime (tiers 2, 4, 5): 20 new employers plus 5 rows already in the registry that did not use a slot (Bridgepoint Credit, Angelo Gordon = TPG, CBRE Investment Management, Savills Investment Management, Hauck Aufhäuser Lampe). Plain HTTP only. 73 rows remain queued, so no replenishment. "Postings" = rows the run kept after the scope filter ("In scope"); raw size is given in Notes where known.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Banque Cantonale Vaudoise | sitemap (SuccessFactors) | `jobs.bcv.ch/sitemap.xml` | ~36 | 27 | Vaud branches and Lausanne head office; no location in the pages, kept by default. |
| St. Galler Kantonalbank | sitemap (listing) | `sgkb.ch/de/ueber-uns/karriere/stellenangebote` | 7 | 7 | Own server-rendered list, mostly retail banking in eastern Switzerland. |
| Luzerner Kantonalbank | sitemap (listing) | Prospective career centre 660 | 5 | 5 | Includes Junior Execution Händler and Investment Consultant roles. |
| Valiant Bank | sitemap (listing) | Prospective career centre `jobs.valiant.ch` | ~10 | 9 | Bern-based retail and advisory roles. |
| Hypothekarbank Lenzburg | sitemap (listing) | rexx portal `jobs.hbl.ch/stellenangebote.html` | 6 | 3 | Retail roles in Aargau. |
| Südzucker | sitemap (d.vinci) | `suedzucker-gruppe.dvinci-easy.com/sitemap.xml` | ~93 | 8 | 40 pages opened, rest on next runs; German plant and apprentice roles, low relevance. |
| Tate & Lyle | sitemap (Phenom) | `careers.tateandlyle.com/sitemap.xml` | ~108 | 0 | 40 pages opened, none in scope; 33 left for the next run. |

Totals for the seven live sources: 59 rows kept, 87 dropped as out of scope on the first run.

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Sound Point Capital | Careers page is text with an email contact | No feed / no vacancies |
| Cevian Capital | Careers page lists email contacts per office | No feed / no vacancies |
| Round Hill Capital | roundhill.com/careers is a Jamaican hotel; manager's careers page not found | No feed / no careers page |
| GLP Capital Partners | 502 Bad Gateway to plain clients | Blocked |
| Banque Cantonale de Genève | Careers link only in the JavaScript menu, bcge.ch/fr/carrieres 404 | No feed |
| Basler Kantonalbank | Job page answers 503 (WAF) | Blocked |
| PostFinance | SuccessFactors sitemap covers all of Swiss Post (~300 roles), PostFinance cannot be isolated; search is JavaScript | No feed |
| Permanent TSB | 403 (Akamai) to non-browser clients | Blocked |
| Maerki Baumann | Stellenangebote page has no vacancy list or ATS link | No feed / no vacancies |
| Fnality International | Jobs on jobs.deel.com/fnality, JavaScript-only; www host fails TLS handshake | JavaScript-only portal |
| Baton Systems | 502 Bad Gateway to plain clients | Blocked |
| Hellenic Petroleum | Now HELLENiQ ENERGY; editorial career pages, no vacancy list | No feed |
| Navios Maritime | /careers answers 404, no ATS link | No feed / no careers page |

## Added on 2026-12-25 (evening routine)

The wishlist had no new rows. Backlog rows taken in order from Deutsche Bundesbank through Accenture Finance (tiers 6, 7, 8): 20 new employers plus 5 rows already in the registry that did not use a slot (State Street Global Advisors = State Street, Lombard Odier Investment Managers = Lombard Odier, La Banque Postale Asset Management = La Banque Postale, MUFG Investor Services = MUFG, Alvarez Capital = Alvarez & Marsal). Plain HTTP only. Only 55 rows were left in the tiers afterwards, so the backlog was topped up with 13 new candidates in tiers 1, 2, 4 and 5 (68 rows queued; fewer than the 40 asked for because most obvious names are already in the registry or processed). "Postings" = rows kept after the scope filter; raw size is in Notes.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Waystone | custom (`bamboohr`) | subdomain `waystone` | 7 | 7 | 66 roles raw (fund administration and governance); no posting date. |
| Allianz SE | custom (`phenom`) | `careers.allianz.com`, lang `en_global` | 351 | 351 | Global Phenom board (about 1,500 roles raw); the scope filter drops roles outside the six countries. |
| Accenture Finance | workday | `accenture` / wd103 / `AccentureCareers` + `locationCountry` facet | 189 | 189 | 655 roles after the country facet, of 2000+ worldwide; the Workday host answered 429 a few times, retries succeeded. |

Totals for the three live sources: 547 rows kept, 1,686 dropped as out of scope on the first run (all three sources together).

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Deutsche Bundesbank | Editorial career pages, no vacancy list or ATS link; German roles | No feed |
| De Nederlandsche Bank | 403 to non-browser clients | Blocked |
| Norges Bank | Careers page has no vacancy list or ATS link; Norway only | No feed |
| Sveriges Riksbank | JavaScript vacancy page; Stockholm only | JavaScript-only portal |
| Talanx | Careers page with no ATS link; jobs sit on subsidiary sites | No feed |
| Helvetia | Careers page 504, jobs.helvetia.ch 502 | Blocked |
| Admiral Group | 403 to non-browser clients, careers subdomain 502 | Blocked |
| Direct Line Group | Acquired by Aviva; old careers site down | No careers page |
| Aberforth Partners | No careers page | No feed / no vacancies |
| APG Asset Management | WordPress vacancy site with readable sitemap, but Dutch-only roles outside target cities | Out of geography |
| PGGM | 403 / connection reset | Blocked |
| Swisscanto | Part of Zürcher Kantonalbank, no careers page of its own | No careers page |
| Carne Group | Editorial careers page, no ATS link | No feed |
| Seven Investment Management | No careers page | No feed / no vacancies |
| Cantab Capital Partners | Domain now a sale page | No careers page |
| Hymans Robertson | Vacancies on hymans.current-vacancies.com, loaded by JavaScript | JavaScript-only portal |
| SimCorp | Careers page 404, careers.simcorp.com 502 | No feed |

## Added on 2026-12-26 (evening routine)

The wishlist had no new rows. Backlog rows taken in order from Duff & Phelps through Marakon (tiers 1, 2, 4, 8): 20 new employers plus 18 rows already in the registry that did not use a slot (Duff & Phelps = Kroll, Grant Thornton Advisory = Grant Thornton, Hawkpoint = Hawkpoint Partners, Mazars Financial Advisory = Forvis Mazars, Intermediate Capital Group = ICG, Oaktree Capital, Ardian Credit = Ardian, Adveq = Schroders, Tullett Prebon = TP ICAP, Bourse de Luxembourg = Luxembourg Stock Exchange, Tradition, Mizuho Securities = Mizuho EMEA, Nomura International = Nomura, Daiwa Capital Markets, Sumitomo Mitsui Banking Corporation = SMBC Group EMEA, Winterflood, Orlen Trading = Orlen, Clearstream Services = Clearstream). Plain HTTP only. The backlog was topped up with 20 new candidates only (50 rows queued, short of the 60 target): the registry now holds 1,200+ employers and almost every well-known name is already in it. "Postings" = rows kept after the scope filter; raw size is in Notes.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Alpha FMC | greenhouse | board `alphafmcroles` | 3 | 3 | 61 roles raw; London and New York consulting. |
| Fiserv | custom (`phenom`) | `careers.fiserv.com`, lang `en_us`, six-country filter | 9 | 9 | Payments and fintech; few finance roles. |
| Cenkos | sitemap (listing only) | cavendish.com/current-vacancies | 1 | 1 | Cenkos merged into Cavendish; title only, no JSON-LD. |
| Frontier Economics | workday | `frontiereconomics` / wd3 / `Frontier_Economics_Careers` | 3 | 3 | 12 roles raw; Workday answered 429 several times, retries succeeded. |
| Zeb Consulting | sitemap | zeb-career.com/en/sitemap.xml | 1 | 1 | 21 job pages raw, mostly Germany. |
| Wolters Kluwer | workday | `wk` / wd3 / `External` | 26 | 26 | 463 roles raw worldwide, no country facet available. |

Totals for the six live sources: 43 rows kept, 566 dropped as out of scope on the first run.

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Oakhill Capital | oakhillcapital.co.uk 502, .com TLS error; no careers page | Blocked / no careers page |
| Exane | exane.com times out; now BNP Paribas Exane | No feed |
| Linedata | Careers page 502, /careers/join-us 404 | No feed |
| Sapiens | 403 to non-browser clients | Blocked |
| Bearingpoint | Careers page 503, careers subdomain 502 | Blocked |
| Smith Square Partners | 403 to non-browser clients | Blocked |
| Opus Corporate Finance | Careers page has no vacancy list or ATS link | No feed / no vacancies |
| Oxford Economics | 403 to non-browser clients | Blocked |
| Cornerstone Research | iCIMS portals answer 502 to plain HTTP; mostly US roles | JavaScript-only portal |
| Analysis Group | iCIMS portals answer 502 to plain HTTP; mostly US roles | JavaScript-only portal |
| Sopra Banking Software | Careers page 404, no ATS link | No feed |
| Avaloq | 403, careers subdomain 502 | Blocked |
| GTreasury | Now Ripple Treasury; careers page has no feed | No feed |
| Marakon | Part of CRA; no vacancy list or ATS link | No feed |

## Added on 2026-12-27 (evening routine)

The wishlist had no new rows. Backlog rows taken in order from Mid Capital Partners through Cartesian (tiers 2, 4, 5, 6, 7, 8): 20 new employers plus 1 row already in the registry that did not use a slot (Wisequity = Wise Equity). Plain HTTP only. The backlog was topped up with 40 new candidates (69 rows queued). "Postings" = rows stored after the run; "In scope" = rows with a target-city location (the others have no city resolved, mostly Nordic or Baltic roles); 63 further rows were dropped by the scope filter.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Swedbank | sitemap (RSS) | jobs.swedbank.com/jobs.rss | 46 | 0 | Teamtailor; ~75 roles, almost all Sweden and the Baltics. |
| BayernLB | sitemap | jobs.bayernlb.de/sitemap.xml | 1 | 0 | SuccessFactors; ~27 jobs, Munich and Nuremberg. |
| Foyer | sitemap (listing only) | groupe.foyer.lu/en/jobs/vacant-positions | 4 | 0 | Server-rendered cards, first page only; Luxembourg insurer. |
| Irish Life Investment Managers | sitemap | life-careers.com/sitemap.xml, `irishlife` board | 1 | 1 | SuccessFactors shared with Canada Life; whole of Irish Life, Dublin. |
| Meeschaert | sitemap (listing only) | meeschaert.com/nos-offres-demploi/ | 2 | 2 | Flatchr offers listed server-side on the WordPress page; Paris. |

Totals for the five live sources: 54 rows kept, 3 in a target city, 63 dropped as out of scope on the first run.

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Mid Capital Partners | 502 through the proxy; no careers page | Blocked / no careers page |
| Alcedo | WordPress site, no careers page | No careers page |
| Peninsula Capital | Connection reset by plain clients | Blocked |
| Tethys Invest | Connection reset by plain clients | Blocked |
| Sygnum | careers-portal page lists jobs with JavaScript, no ATS link | JavaScript-only portal |
| Banque Transatlantique | No careers page found | No careers page |
| Raiffeisen Luxembourg | allaboutyourcareer.raiffeisen.lu is a JavaScript app | JavaScript-only portal |
| Fexco | 520 to plain clients | Blocked |
| JERA Global Markets | Expired TLS certificate | Blocked |
| La Luxembourgeoise | Connection reset by plain clients | Blocked |
| Cardif Lux Vie | No vacancy list or ATS link | No feed |
| Vescore | Connection reset by plain clients | Blocked |
| Hottinger | 502 through the proxy | Blocked |
| Value Partners | Angular shell, no job list in HTML | JavaScript-only portal |
| Cartesian | WordPress careers pages, openings behind external links | No feed |

## Added on 2026-12-28 (evening routine)

The wishlist had no new rows. Backlog rows taken in order from Sun European Partners through Downing (tiers 2, 4, 6, 7): 20 new employers plus 8 rows already in the registry that did not use a slot (Goodbody Stockbrokers = Goodbody, Cantor Fitzgerald Ireland = Cantor Fitzgerald, Permira Credit = Permira, Equita SIM = Equita, Bellevue Asset Management = Bellevue Group, Banca Euromobiliare = Euromobiliare, Banque Degroof Petercam = Degroof Petercam, Banca Popolare di Sondrio = BPER Banca, whose portal popso.it now redirects to). Plain HTTP only. The backlog was topped up with 37 new candidates (the registry already holds most obvious names; 78 rows queued). "Postings" = rows stored after the run (the scope filter drops the rest); "In scope" = rows with a target-city location.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Cembra Money Bank | sitemap | careers.cembra.ch/sitemap.xml, `/jobs/<id>/` pages | 5 | 5 | Softgarden; JSON-LD on job pages, language duplicates collapse. Zurich. |
| Migros Bank | sitemap (listing + pages) | jobs.migros.ch Migros Bank "offene Stellen" page | 10 | 2 | Group jobs portal; only the Migros Bank listing is read (16 rows dropped by scope across the batch). |
| Invitalia | custom (`intervieweb`) | invitalia.intervieweb.it/annunci.php `feed_url` | 0 | 0 | Feed answers an empty list today (no open calls); will fill when Invitalia posts. |
| Downing | sitemap (listing only) | downing.co.uk/careers | 0 | 0 | Webflow list, 3 roles (London investment manager, two Glasgow renewables roles) all dropped by scope. |

Totals for the four live sources: 15 rows kept, 7 in a target city.

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Sun European Partners | Empty HTML document served to plain clients | Blocked / no careers page |
| Access Capital Partners | Domain redirects to a domain marketplace (403) | No careers page |
| Partech | /careers answers 404, no ATS link | No careers page |
| Turenne Capital | Offers live on Welcome to the Jungle (not scraped) | External job board |
| August Equity | WordPress site, no careers page | No careers page |
| Christofferson Robb & Company | No careers page | No careers page |
| Banca Sistema | careers.bancasistema.it/jobs.php only reloads with JavaScript | JavaScript-only portal |
| BFF Bank | Angular page, no job list in HTML | JavaScript-only portal |
| Banco Desio | Spontaneous-application page only | No feed |
| Banca Passadore | TLS hostname mismatch | Blocked |
| Directa SIM | Server disconnects plain clients | Blocked |
| VP Bank | Abacus Umantis self-service portal | No feed |
| SACE | 403 to plain clients | Blocked |
| Simest | CDP group SuccessFactors JavaScript portal | JavaScript-only portal |
| Cardano | cardano.com redirects to Mercer | No careers page |
| Dalton Strategic Partnership | 502 through the proxy | Blocked |

## Added on 2026-12-29 (evening routine)

The wishlist had no new rows. Backlog rows taken in order from Mazarine Advisory through Sonatrach (tiers 1, 2, 4, 5): 20 new employers, none already in the registry. Plain HTTP only. The backlog was topped up with 18 new candidates (the registry already holds almost every obvious name I tried, so the 40 target could not be met honestly; 76 rows queued). "Postings" = rows stored after the run (the scope filter drops the rest); "In scope" = rows with a target-city location.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Archimed | workable | account `archimed` | 4 | 0 | Healthcare PE, Lyon; careers page embeds the Workable board. Stored roles are in Lyon/remote France; 22 rows dropped by scope. |

Totals for the one live source: 4 rows kept, 0 in a target city.

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Mazarine Advisory | No careers page found; candidate domains answer 502 | No careers page |
| Aelios Finance | aelios.com resets plain clients, aelios-finance.fr 502 | Blocked |
| Cappitall | JavaScript redirect to a parking lander | No careers page |
| Sodica Corporate Finance | No careers link, /careers 404 | No careers page |
| Ciclad | WordPress site, no careers page | No careers page |
| Lion Capital | WordPress site, /careers 404 | No careers page |
| Igneo Infrastructure Partners | igneo.com redirects to an unrelated domain; igneoinfra.com 502 | Blocked / no careers page |
| Elaia Partners | Offers on Welcome to the Jungle (welcomekit) | External job board |
| Banca Consulia | Now Banca Finint; positions page points to finint.com (502) | Blocked |
| Banca Zarattini | 502 through the proxy | Blocked |
| Banca del Fucino | Page states no open positions, spontaneous form only | No feed |
| Banca Valsabbina | Spontaneous-application form only | No feed |
| Banca Widiba | Merged into MPS; no careers page | No careers page |
| Banca Patrimoni Sella | JavaScript bot-challenge redirect | Blocked |
| Banque Eurofin | 502, no careers page found | Blocked |
| Banque Richelieu | Recruitment page lists no offers, spontaneous form only | No feed |
| Banque Delubac | Listing links 12 offer pages that all answer 404 to plain clients (tried the sitemap adapter, discarded) | Blocked |
| Vertom Group | Vacancies rendered by a React app | JavaScript-only portal |
| Sonatrach | No careers page on the site | No careers page |

## Added on 2026-12-30 (evening routine)

The wishlist had no new rows. Backlog rows taken in order from Moelis & Company Valuation through Tavistock Partners (tiers 1, 4, 5, 6, 7): 37 rows processed, of which 17 were already in the registry (same employer under another name or hiring on a group portal already tracked) and 20 were new entries. Plain HTTP only. The backlog was topped up with 11 new candidates; the registry already holds almost every obvious name, so the 40 target could not be met honestly (50 rows queued). "Postings" = rows stored after the run (the scope filter drops the rest); "In scope" = stored rows in one of the six target countries.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Howden Re | workday | `hyperiongrp` / wd3 / `hyperion_external` | 86 | 34 | Howden Group board (~276 worldwide, 146 rows dropped by scope); detail fetches hit HTTP 429 retries but completed. |
| Bolloré Energy | sitemap | `https://jobs.bollore-energy.com/fr/sitemap.xml`, pattern `/fr/annonce/` | 14 | 14 | Nuxt careers site, JSON-LD on job pages; French depot and technical roles. |
| Ardonagh | sitemap (RSS) | `https://careers.ardonagh.com/jobs.rss` | 3 | 0 | Teamtailor feed for Ardonagh Europe (6 openings; 3 kept). |

Totals for the three live sources: 103 postings kept, 48 in a target country.

Already in registry (not counted in the 20): Moelis & Company Valuation (Moelis), Stifel Europe and Keefe Bruyette & Woods (Stifel), Numis Securities (Deutsche Numis, Deutsche Bank), Davy Group (Davy), Zurich Cantonal Bank (Zürcher Kantonalbank), Raiffeisen Schweiz (Raiffeisen Switzerland), Tradition Energy (Tradition), Gunvor Group (Gunvor), Bunge Geneva (Bunge), Alpiq Trading (Alpiq), Guy Carpenter (Marsh McLennan), Fidelis Insurance (Pelagos Insurance Capital), LCH Group (LCH, LSEG portal), AMF France (AMF), Man Numeric (Man Group), Mediobanca SGR (Mediobanca; assumed to hire through the group portal, not verified).

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Globalscope | globalscope.com is a parked lander; globalscope.it answers 502 | No careers page |
| Thurgauer Kantonalbank | Vacancies in an Abacus job-portal app (JavaScript, unreachable) | JavaScript-only portal |
| Graubündner Kantonalbank | Editorial employer pages; vacancy list rendered by script | No feed |
| Axia Energia | 502 through the proxy | Blocked |
| Sinopec Trading Europe | Connection reset for plain clients | Blocked |
| Miller Insurance | 403 to plain clients | Blocked |
| Ascot Underwriting | 403 to plain clients | Blocked |
| Conduit Re | 502 through the proxy | Blocked |
| Lockton Re | careers.lockton.com is a Phenom site but the `/widgets` API answers 404 (tried the `phenom` kind, discarded) | No feed |
| Hedge Invest | Parked-domain lander | No careers page |
| Zenit SGR | 502 through the proxy | Blocked |
| Symphonia SGR | WordPress site, no careers page | No careers page |
| Quaero Capital | 3-URL sitemap, no careers page | No careers page |
| Mandarine Gestion | No careers page at the usual paths | No careers page |
| Tocqueville Finance | TLS error for plain clients | Blocked |
| Heronbridge | 3-URL sitemap, no careers page | No careers page |
| Tavistock Partners | Redirects to tavistockinvestments.com, no vacancy list | No careers page |

## Added on 2026-12-31 (evening routine)

The wishlist had no new rows. Backlog rows taken in order from Triago through Broadstone (tiers 2, 4, 5, 7, 8): 28 rows processed, of which 8 were already in the registry (same employer under another name or hiring on a group portal already tracked) and 20 were new entries. Plain HTTP only. The backlog was topped up with 12 new candidates; the registry already holds almost every obvious name, so the 40 target could not be met honestly (34 rows queued). "Postings" = rows stored after the run (the scope filter drops the rest); "In scope" = stored rows in one of the six target countries.

Code change: the RSS/Atom parser in `src/radar/adapters/sitemap.py` now accepts `<entry xml:base=...>` blocks and reads `Location:` lines from Atom `<content>` (needed for the tal.net feed). Existing tests pass.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Analysys Mason | smartrecruiters | `AnalysysMason1` | 8 | 6 | Board has 47 postings, 39 dropped by scope. |
| LEK Consulting | sitemap (Atom feed) | `https://lek.tal.net/vx/mobile-0/appcentre-1/brand-2/candidate/jobboard/vacancy/1/feed`, `fetch_pages: false` | 6 | 6 | Eploy/tal.net Europe board, 28 openings, 22 out of scope. |
| Crédit Mutuel Arkéa | sitemap (index page) | `https://recrutement.arkea.com/offre-de-emploi/liste-toutes-offres.aspx?all=1`, pattern `/offre-de-emploi/emploi-` | 9 | 0 | Locations are not exposed in the page, so the country is blank on every row; mostly Brittany-based roles. |

Totals for the three live sources: 23 postings kept, 12 in a target country.

Already in registry (not counted in the 20): FundRock (Apex Group portal), Alix Partners (AlixPartners), Huron Consulting (Huron), Accuracy Consulting (Accuracy), Stout Risius Ross (Stout), Ernst Young Parthenon (EY), Houlihan Lokey Financial Advisory (Houlihan Lokey), NERA Economic Consulting (Marsh McLennan portal).

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Triago | triago.com redirects to hl.com, a 212-byte stub | No careers page |
| CDP Venture Capital | Careers page points to LinkedIn; xjobs is a start-up board, not the SGR's own roles | No careers page |
| Banque Syz | /careers and /en/careers answer 404 | No careers page |
| Banque Palatine | TLS handshake failure for plain clients | Blocked |
| Louvre Banque Privée | Arkéa group; no own list (see Crédit Mutuel Arkéa) | No careers page |
| Berner Kantonalbank | Vacancy list rendered by script; berneykb.ch 502 | JavaScript-only portal |
| Banque Havilland | Connection reset | Blocked |
| Golden Ocean Group | 502 through the proxy | Blocked |
| Hauck Aufhäuser Lampe Luxembourg | Redirects to Bethmann Bank site, no Luxembourg list | No careers page |
| RBB Economics | Only a spontaneous-application form | No vacancy list |
| Europe Economics | 429 to plain clients | Blocked |
| London Economics | Careers URLs 404, no vacancy type in the WordPress API | No careers page |
| Dealogic | ION Group job search rendered by script | JavaScript-only portal |
| Mergermarket | ION Group job search rendered by script | JavaScript-only portal |
| Pitchbook | 403 to plain clients | Blocked |
| Efficio | No vacancy list; SmartRecruiters, Greenhouse, Lever, Workable slugs found nothing | No feed |
| Broadstone | Salesforce Sites recruit page | No feed |

## Added on 2027-01-01 (evening routine)

The wishlist had no new rows. Backlog rows taken in order from Allsop through Hoist Finance (tiers 1, 2, 4, 5, 8): 21 rows processed, of which 1 was already in the registry (St Galler Kantonalbank, registered as "St. Galler Kantonalbank") and 20 were new entries. Plain HTTP only. The backlog was topped up with 40 new candidates (the registry already holds almost every obvious name; tiers 6 and 7 found no unregistered candidates, and tier 3 stays closed). "Postings" = rows stored after the run (the scope filter drops the rest); "In scope" = stored rows in one of the six target countries.

| Company | ATS | Config | Postings | In scope | Notes |
|---|---|---|---|---|---|
| Vistra | sitemap | `https://careers.vistra.com/sitemap.xml`, job slug must name London, Luxembourg, Dublin, Paris, Milan, Zurich or Geneva, `url_location_regex` | 0 | 0 | SuccessFactors site, 129 jobs worldwide, mostly Asia. Two target-city pages (Finance Director Luxembourg, Dublin Manager Company Secretarial) were opened and both dropped by the scope filter. |
| Intrum | workday | `intrum` / `wd3` / `External` | 15 | 0 | Board linked from intrum.com/about-us/career; 50 postings seen, 35 dropped by scope; the 15 kept are Nordic or other non-target countries. |

Totals for the two live sources: 15 postings kept, 0 in a target country.

Already in registry (not counted in the 20): St Galler Kantonalbank.

Manual (no feed reachable without a browser, or no public vacancies):

| Company | What was found | Difficulty |
|---|---|---|
| Allsop | 503 to plain clients | Blocked |
| Ocean Tomo | 403 to plain clients | Blocked |
| Amber Infrastructure | Careers page has no vacancy list or ATS link | No feed |
| Cube Infrastructure | Static WordPress careers page, no vacancies listed | No vacancy list |
| Starwood Capital | Open-positions page rendered by script | JavaScript-only portal |
| Tishman Speyer | 403 to plain clients | Blocked |
| Hines | 403 to plain clients | Blocked |
| Bank Cler | No vacancy list on the careers pages | No feed |
| Banque Cantonale du Valais | Careers URLs answer 404 | No careers page |
| Navigator Gas | Emply portal rendered by script | JavaScript-only portal |
| Vortexa | Workable account `vortexa-ltd`, but the Workable API answered 429 on every attempt; the run returned 0 postings for a board that visibly has jobs | Rate-limited, retry later |
| Intertrust Group | 403 to plain clients | Blocked |
| TMF Group | Avature portal, ~147 roles worldwide, listing carries no location | No location in listing |
| Link Group | Now MUFG Pension & Market Services; Oracle HCM site shared with MUFG | Group portal |
| Praxis IFM | Teamtailor widget loaded by script with an embedded key | No public feed |
| Prelios | PeopleHR job board rendered by script | JavaScript-only portal |
| doValue | Redirect loop / 502 to plain clients | Blocked |
| Hoist Finance | Country career pages show no vacancy list | No feed |
