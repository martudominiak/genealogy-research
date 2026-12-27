# Russian Imperial army records (to 1917)

Contents: which source for whom · soldiers 1914-1917 · officers: printed lists · officers: databases · orders and newspapers ·
service file in RGVIA · reading an entry · traps. Checked December 2026.

Until 1915 men from Congress Poland, Lithuania, Belarus and Ukraine were conscripted into this army, and many Polish gentry and townsmen
became officers. Ids in `code` are catalogue entries (`record_sources.py --show <id>`). Soviet army 1939-45: `sources-east.md`.
Men who joined the Polish Army after 1918 also have a file in Warsaw: `sources-poland-military.md`.

| Who | Start with | Then |
|---|---|---|
| Private or NCO, 1914-1917 | `ru-svrt-1914` | `ru-gwar` (user), regiment and village in the parish books |
| Officer, about 1897-1913 | `ru-nlr-seniority` | `ru-ria1914`, `ru-yandex-archive` (index `mass_media`) |
| Officer, 1900-1917 | `ru-ria1914` | seniority lists, orders of 1914-1917 |
| General | `ru-rusgeneral` | the lists it cites |
| Officer of the 18th century | `ru-rgvia` officer-list database | RGVIA fond 489 |
| Private before 1914 | little by name online | conscription lists in the Polish state archive; RGVIA |

## Soldiers 1914-1917: SVRT database (`ru-svrt-1914`)

1914.svrt.ru: 1.34 million entries, free, no login, answers to a script. Built by volunteers mainly from the printed loss lists of the lower ranks
(killed, wounded, missing), plus St George crosses and the journal "Разведчик". It is not complete.
- An entry gives rank, religion, marital status, event and date, **governorate, county and gmina or village**, and a link to the
  page of the printed list. That often names the home gmina of a man known only by surname.
- `surname` alone matches exactly (Ковальский: 371); `Ковальск*` works; `?` as a wildcard does not. `pg=2` pages, 20 rows each.
- **Search by place without a surname**: `?place=Белжице` returned 48 men of one gmina. Good for finding relatives and spelling variants.
- Congress Poland is written "Варшавское ген.-губ., Люблинская губ., ..." and is missing from the `province` menu: use `place` instead.
- Modern spelling only: Ковальский, not Ковальскій.
- Patronymics are cut short ("Мих.", "Кирил."). "Missing" often meant captured: check the Red Cross prisoner archive for 1914-1918, grandeguerre.icrc.org (opens; search not tested).

`ru-gwar` (Ministry of Defence, gwar.mil.ru) has scanned loss cards, awards and hospital records. Its certificate is not trusted by
ordinary browsers, and ria1914.info says its links open only in Yandex Browser. Hand the user the link; do not switch off certificate checks.

## Officers: printed seniority lists (`ru-nlr-seniority`)

"Список ... по старшинству": yearly official lists of captains, lieutenant colonels, colonels and generals. The National Library of Russia has
them scanned with searchable text, free and without login. **The best single source for an officer**: one entry gives the
full birth date, religion, schools, every promotion, regiments, posts, campaigns and orders.

1. Find the volume below, by rank and year.
2. Search in it: `https://vivaldi.nlr.ru/<id>/search?query=<surname>` returns JSON with scan numbers. Usually the first hit is the
   index and a later one is the entry.
3. Open the scan: `https://vivaldi.nlr.ru/<id>/page/<scan>/image/1000` (JPEG). Cite the printed page and the scan number; they differ.

| Rank | Volumes (date of the list: id) |
|---|---|
| Army infantry captains | 1897 `ab000000113`, 1898 `ab000000221`, 1899 `ab000000420`, 1900 `ab000000421`, 1901 part 1 `ab000000206`, 1902 part 1 `ab000000207`, 1903 part 1 `ab000000208`, 1904 part 1 `ab000000209`, 1905 part 1 `ab000000213` |
| Lieutenant colonels | Sep 1906 `ab000000393`, Mar 1907 `ab000000414`, Sep 1907 `ab000000413`, Mar 1908 `ab000000437`, Sep 1908 `ab000000392`, 1909 `ab000000133`, 1910 `ab000000184` |
| Colonels | 1912 `bv000020391`, 1913 `bv000020390` |

- Example: Józef Dowbor-Muśnicki (Довборъ-Мусницкій) is in the colonels of 1912, printed p. 792, scan 856.
- **Use the old spelling with the final ъ** (`Довборъ` finds him, `Довбор` finds nothing). The scanned text has errors, so also try a stem or one half of
  a double name. In the 1913 volume the search finds only his index line: take the printed page from the index and count on to the scan.
- Other ranks and years (cavalry captains, colonels 1893-1916): `newspaper_search.py --portals nlr --query '<surname in old spelling>'`
  (skill `newspaper-archive-search`). The NLR catalogue also searches inside these books and lists the volumes; also try the title.
- An officer appears only while holding that rank. Follow him through the lists: captains, then lieutenant colonels, then colonels.
- No scanned lists of generals for 1914-1916 were found at NLR.

## Officers: databases

- `ru-ria1914` (ria1914.info): volunteer wiki with 107,000 personal cards and 60,000 photographs of officers of 1900-1917, regiment and school
  rosters, and typed-up orders. A browser opens it; scripts get a JavaScript check. Search "Фамилия Имя Отчество" in modern spelling. Cards
  name their sources and may give birthplace, estate, family and portrait. Regiment pages help with a man known only by unit.
- `ru-rusgeneral` (rusgeneral.ru): generals, with a source after each fact ([ПС 1913], [РИ-64/1906]). Family fields are often empty.
- Both are compilations: **probable** until you have read the list or order they cite.
- `ru-rgvia`: the archive's own free database of officer lists of the 18th century (rgvia.com/nsa/officer_lists).
- cavalier.rusarchives.ru: holders of the Order and Weapon of St George in WWI, linked from RGVIA (not tested; gave no data to a script).
- medalirus.ru: portraits and medals. Its rules close the search to scripts: the user searches.

## Orders, newspapers, address books

- `ru-yandex-archive`: search text in three indexes, `index=archive` (handwritten registers), `mass_media` (periodicals, incl. "Русский инвалид",
  the army daily with promotions, transfers, awards and retirements), `books` (address books, regimental histories). **Search all three.**
  - Words are ANDed; inflected and old forms are matched. The snippet follows your words: add a neighbouring word from the snippet to read further along the page.
  - Full scans need a Yandex login (user). A snippet is machine-read text: at most probable.
- `ru-shpl` (ГПИБ, elib.shpl.ru): orders of military districts and armies 1914-1917, Provisional Government orders of 1917, "Вся Москва",
  seniority lists of the 19th century. Its rules close the search to scripts, so give the user the link. A space means OR: put names in quotes. Search with and without ъ.
- Garrison towns: the governorate's yearbook ("Памятная книжка", "Адрес-календарь") lists the regiment's officers with home addresses.

## Service file in RGVIA (`ru-rgvia`)

The Russian State Military History Archive in Moscow holds the service records (послужной список): birth, social origin, parents' property, wife and
children, which the printed lists leave out. Officers' records are mainly in **fond 409** (reported); earlier rolls (формулярные списки) in fond 489.
- Current site: **rgvia.com** (opens from Poland). The old address rgvarchive.ru and the inventories at online.archives.ru timed out.
- Requests are paid and go through the form at rgvia.com/thematic-request. The user sends them. Give full name with patronymic, birth date, religion, last
  rank and regiment, all from the printed list. Payment and post from abroad were not tested.
- Look first at the place of service: regimental and Catholic parish registers there have his marriage and children (Moscow: `sources-east.md`).

## Reading an entry

| Abbreviation | Meaning |
|---|---|
| Род.; Вѣроисп. | born; religion (рим.-кат., еванг.-лют., еванг.-реф., прав.) |
| Въ сл. вст. | entered service |
| Пр., Подпр., Пор., Ш.-К., Кап., Подпк., Полк. | praporshchik, sub-lieutenant, lieutenant, staff captain, captain, lieutenant colonel, colonel |
| Получ. образ.; юнк. уч. | education; junker school |
| Камп. | campaigns, e.g. 904-905 for the war with Japan |
| С. Ст., с. А., с. Вл. | orders of St Stanislaus, St Anne, St Vladimir, with class; "м." or "меч." = with swords |

- Years drop the first digit: "864" is 1864. The date beside the surname is seniority in the present rank.
- Dates are **Old Style**: add 12 days in the 19th century, 13 from 1 March 1900. A birth date copied from a Polish register may already be New Style:
  compare with the baptism before converting.
- If neighbours on the page have "Камп." and he does not, he probably took no part in a war. Check this in two volumes; it disproves many family legends.

## Traps

- **Names**: the patronymic comes from the father's Russian name (Krzysztof = Христофорович, Wawrzyniec = Лаврентьевич) and one clerk may use a similar one
  (Христианович). Given names shift too (Людвиг, Людовик). Try each surname with ей/ай, х/г, and with and without ъ.
- **Identity**: tie the officer to the family by birth date plus patronymic, not by surname.
- **Religion can change**: Dowbor-Muśnicki is listed as Reformed; his ria1914 card says he left Catholicism for his career.
- **Rank can go down**: promotion to the next rank often came with retirement, and a man recalled in 1914 could return in the lower one.
- Regiment names say nothing about where a unit stood. Check the garrison for that year.
- Search-engine snippets from these sites are leads until the page is opened.
