# Changes, 2026-12-23

Every entry was checked against the regional registries: ARIN Whois-RWS (US and Canada), RIPE RDAP (Europe) and APNIC RDAP (Asia Pacific). The list went from 27 departments (15 US) to 151 (142 US): 81 US police agencies, 61 US sheriffs' offices and 9 agencies elsewhere.

## Format

- `Sources` now links to the registry record itself, replacing tcpiputils.com links.
- `Verified` (new) is the date the record was checked.
- `IP6` (new) holds IPv6 ranges in the same `[start, end]` form. Eleven entries have only `IP6`, so code that assumes `IP4` exists needs a guard.
- `Inferred` (new) is on every entry. `false` means the registry record names the agency and its state. `true` means the agency or its location was deduced for at least one range, and `Notes` says how.
- `Notes` (new) appears where a block is shared, inferred or registered at an unexpected address.
- `Description` now reads "Police and Sheriff Department IP Address Ranges".

Entries with `Inferred: true`:

| Entry | What was deduced |
|---|---|
| Boston Police Department | location, from the parent network |
| Seattle Police Department | location, from the parent network |
| Arkansas State Police | agency; the record says only "STATE POLICE BARRACKS", Little Rock |
| Green County Sheriff's Office (WI) | county; the record says "GR CO SHERIFF'S OFFICE", Monroe |
| San Diego County Sheriff's Office | two of its ranges, registered only as "SDSO" at the Sheriff's address |

Names are normalized (for example "SANTA ROSA SHERIFF" in Milton, FL is listed as Santa Rosa County Sheriff's Office). That alone does not set the flag.

## Corrected

| Entry | Was | Now | Evidence |
|---|---|---|---|
| Oakland | Oakland, California | Oakland, New Jersey | https://whois.arin.net/rest/customer/C08219817 |
| New York City | 206.212.184.0-206.212.191.255 | 206.212.128.0-206.212.191.255, plus two small ISP blocks | https://whois.arin.net/rest/org/NYCPD/nets |
| El Cajon | one range | added 205.167.244.0-205.167.245.255 | https://whois.arin.net/rest/org/ECPD/nets |
| Las Vegas Metro | one range | eight more | see `Sources` in the entry |
| US Capitol Police | one range | three more, plus IPv6 | https://whois.arin.net/rest/org/USCPU/nets |
| Albania State Police | country AU | country AL | https://rdap.db.ripe.net/ip/185.71.180.0 |
| Australian Federal Police | Melbourne | Canberra | https://rdap.apnic.net/ip/202.12.119.0 |

## Removed

| Entry | Range | Registry shows now | Evidence |
|---|---|---|---|
| Cook County Sheriffs Police | 198.185.211.0-255 | no registration; the org record holds no networks | https://whois.arin.net/rest/ip/198.185.211.0 |
| Los Gatos | 198.203.186.0-198.203.187.255 | no registration; the org record holds no networks | https://whois.arin.net/rest/ip/198.203.186.0 |
| Royal Canadian Mounted Police | 142.72.0.0/16, 142.235.0.0/16 | Shared Services Canada (government-wide IT). The RCMP may still use them, but the registry no longer says so | https://whois.arin.net/rest/ip/142.72.0.0, https://whois.arin.net/rest/ip/142.235.0.0 |
| Merseyside Police | 194.36.32.0-194.36.47.255 | split among new holders, including RTL Technology (Germany). Checked at .32.0 and .40.0 | https://rdap.db.ripe.net/ip/194.36.40.0 |
| North Yorkshire Police | 194.62.128.0-194.62.143.255 | split among new holders in the Netherlands and Ukraine. Checked at .128.0 and .136.0 | https://rdap.db.ripe.net/ip/194.62.128.0 |
| Victoria Police (one of two ranges) | 203.16.216.0-203.16.223.255 | no registration at .216.0. The other range is confirmed | https://rdap.apnic.net/ip/203.16.216.0 |

## How US departments were added

Started from every ARIN organization with "police" in its name: https://whois.arin.net/rest/orgs;name=*POLICE*

Skipped: credit unions, pension funds, unions, associations, suppliers, Louisiana police juries (these are parish governments), and departments whose record holds no networks (Abilene academy, Big Spring, Coppell, Douglass Township, Girard, Kingsville, Malden MO, Middlebury VT, Muscle Shoals, Orange Village, Port St. Lucie, Rialto, St. Louis, Waxahachie).

Also skipped as ambiguous:

- "AIRESPRING-LOS ANGELES POLICE" (12.14.109.32-63 and 12.14.109.112-127). The name looks cut off and the address is Van Nuys, so it could be the Los Angeles Police Federal Credit Union.
- "US CAPITOL POLICEYASMINE BADG", San Francisco.
- "TEXAS MUNICIPAL POLICE", Austin, probably an association.

## How sheriffs were added

Started from every ARIN organization with "sheriff" in its name: https://whois.arin.net/rest/orgs;name=*SHERIFF*

One office often has several ARIN records, so they are merged into one entry with every record in `Sources`. Broward has 38.

Not added because their records hold no networks: Monmouth County NJ, Ouachita, Plaquemines, Assumption and Calcasieu parishes LA, Pasco, Escambia, Gilchrist and Hernando counties FL, Shasta County CA, Waupaca County WI, Stewart County GA, Boone County IL, Cass County MO, Franklin County NC, Jefferson County CO, and Cook County IL.

Also skipped: sheriffs' associations, youth ranches, a risk management fund and suppliers.

## Known gaps

- ARIN also has hundreds of small blocks that ISPs assigned to police and sheriff customers. Its search stops at 256 results. Only NYPD, Boston and Seattle were added from that set.
- Departments on a city network, or registered without the word "police" or "sheriff", are not found by this method.
- Registration shows who a block is assigned to, not who is using it. Small ISP records can be years out of date.
