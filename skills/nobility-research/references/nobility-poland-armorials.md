# Polish-Lithuanian nobility: printed works and databases

Contents: rules · which work for what · volume lookup · search and open a page · reading an entry · legitimation lists and
books · databases. All links and ranges checked Dec 2026. Access: **script** (curl/WebFetch), **browser**, **library**.

## Rules
- A surname in an armorial proves nothing about a given person: burghers and peasants bore the same names (AGAD's own
  warning, `https://agad.gov.pl/?page_id=912`). Link your person by parish, village, parents and dates, then cite a
  document.
- Armorials are finding aids. Take each court-book or file citation from them and check it (status stays `lead` until then).
- Not independent: Uruski often copies Boniecki, marked "(Bon.)". Wittyg (1908 preface): Boniecki rests largely on papers
  families supplied, Uruski mainly on the Heroldia archive in Petersburg, whose Russian spelling confuses names, above all
  G/H.
- Legitimation pedigrees can be invented. Boniecki's T.1 preface warns they often differ from reality. The Heroldia also met
  forgeries (changed names and dates, a part of a village turned into a whole one; Sęczys 2018 introduction).

## Which work for what
| Work | Good for | Limits | Access |
|---|---|---|---|
| Boniecki, *Herbarz polski*, T.1-16 (1899-1913) | A-Mak, all lands; documented filiations with citations | stops at MAKOMASCY | script |
| Uruski, *Rodzina*, T.1-15 (1904-1931) | A-Rz; legitimations in Kingdom, Galicia, Russia | short, derivative in places | script |
| Niesiecki, Bobrowicz ed. (1839-46) | whole alphabet, offices up to 18th c. | legends; copies older heralds | script |
| Paprocki 1578/1584, Okolski 1641, Kojałowicz (ed. 1897) | early bearers of arms (Kojałowicz: Lithuania) | origin legends | script |
| Wielądko, *Heraldyka* (1792-98) | late 18th c. families | not assessed | browser (Polona) |
| Żychliński, *Złota księga*, 31 yearbooks from 1879 | 19th c. gentry, mostly landed | family-supplied; check all | browser |
| *Spis szlachty Kr. Polskiego* 1851 + *Dodatek II* 1854 | legitimised in Kingdom: name, father, arms, book number | no village | script |
| Sęczys, *Szlachta wylegitymowana 1836-1861* (2000, 2007) | Kingdom, from AGAD files; often the proving document | see below | library |
| Sęczys, Augustów-Lublin-Radom supplement (2018) | the same from AP Białystok, Lublin, Kielce files | see below | script (PDF) |
| *Poczet szlachty galicyjskiej i bukowińskiej* (1857) | Austrian partition: first entrants and registered descendants | no story | script |
| Kapica Milewski, *Herbarz* (Kraków 1870) | Podlasie; notes from an archivist at Brańsk; adds to Niesiecki | extracts | browser |
| Wittyg, *Nieznana szlachta* (1908) | petty families and arms missing elsewhere | brief | script |
| Ostrowski, *Księga herbowa* (1897-1906) | which surname used which arms | arms only, incomplete | script |
| Borkowski, *Spis nazwisk szlachty* (1887) | quick "is the name listed" index | proves nothing | browser |
| Żernicki, *Der polnische Adel* (1900) | German-language index, Prussian side | not assessed | script |
| M. Woliński, *Herbarz szlachty ziemi łukowskiej* (2011, 2014) | petty nobility of Łuków land | unfinished series | library |
| Konarski, *Szlachta kalwińska* 1936; *Armorial... titrée* 1958 | Calvinists (source notes); titled families | niche | library |

Links: Spis 1851
`https://archive.org/details/spis-szlachty-krolestwa-polskiego-z-dodaniem-krotkiej-informacyi-o-dowodach-szlachectwa` (one
asterisk = nobility acquired under the law of 1836, two = old and new; OCR poor, browse the letter). Dodatek II
`https://polona.pl/item-view/e8b63702-4508-4a06-bae6-883538a448b6` (Dodatek I not found). Sęczys 2018 PDF
`https://archiwa.gov.pl/wp-content/uploads/2022/03/Szlachta_guberni_augustowskiej_PDF.pdf`. Kapica
`https://polona.pl/item-view/3e98d595-e551-475a-bafd-16809d39ab6a`. Other archive.org ids: `poczetszlachtyg00unkngoog`,
`nieznanaszlacht00wittgoog`, `der-polnische-adel-1900`, `wijuk-kojalowicz-compedium-1897`, `herbyrycerstwap00turogoog`
(Paprocki 1858 ed.), `10635849bsb` (Okolski vol. 1), `ksiega-herbowa-rodow-polskich.-cz.-1-juliusz-ostrowski.`

## Volume lookup
**Boniecki**, `https://archive.org/details/bc.radom.pl.53-NNNN`; text
`https://archive.org/download/bc.radom.pl.53-NNNN/53-NNNN_djvu.txt` (the file name drops `bc.radom.pl.`).
| T / NNNN | range | T / NNNN | range |
|---|---|---|---|
| 1 / 2633 | A - Boniccy | 9 / 2707 | Jelscy - Kęstowiczowie |
| 2 / 2634 | Bonieccy - Chmieleńscy | 10 / 2721 | Kęstowscy - Komorowscy |
| 3 / 2635 | Chmielewscy - Czeszykowie | 11 / 2730 | Komorowscy - Kotowski |
| 4 / 2661 | Czetwertyńscy - Dowiakowscy | 12 / 2732 | Kotulińscy - Krzemieniewscy |
| 5 / 2663 | Dowkintowie - Gąsińscy | 13 / 2734 | Krzemieńscy - Lasoccy |
| 6 / 2664 | Gąsiorowscy - Grabowniccy | 14 / 2763 | Lasoccy - Lityńscy |
| 7 / 2668 | Grabowscy - Hulkiewiczowie | 15 / 2764 | Liwscy - Łopuscy |
| 8 / 2705 | Humbertowie - Jelniccy | 16 / 2765 | Łopuszańscy - Makomascy (end) |

Supplement 2766 (*Uzupełnienia i sprostowania*) adds only to A - Borejkowie.

**Uruski**, `https://polona.pl/item-view/<id>`; text with `library_search.py text <url> --pages a-b` (skill
`digital-library-search`).
| T, range, id | T, range, id |
|---|---|
| 1 A-Broniewicz `9f7a0d61-efd6-4879-88b9-157824005e42` | 9 Lew-Łożyński `b410dc1e-dbd9-4ccb-ab9d-5753a8ca7185` |
| 2 Broniewski-Czekoński `a42f7579-1bda-4b16-b2c6-d8039d0cfa3a` | 10 Łuba-Mieczyski `faa61e3c-0a94-4025-a4a3-ceee49e170d2` |
| 3 Czeladka-Eywild `cf05cf62-7d2d-4662-8ccb-0e985622f611` | 11 Miedecki-Mzurowski `f3c0d79d-5f0c-412a-ab0f-991516ed4c1c` |
| 4 Fabecki-Groer `149e0f61-e1df-4261-98f5-bec759cc3add` | 12 Nabelski-Orliński `ea059128-d4e2-409c-93ae-af348c78e2b2` |
| 5 Groff-Jarzyński `4ad14d67-014e-4ee6-b02e-59c8af505348` | 13 Orło-Pijanowski `eb623ee1-c06d-40ff-a415-cc3d1ba16ec0` |
| 6 Jasiecki-Kliński `7620e37e-f814-495d-9798-0639ce2e1d19` | 14 Pikarski-Pryźgint `91f7e5b4-6115-4c24-a209-2352789432b7` |
| 7 Klisz-Koźmiński `b1902fc5-327d-4817-9de4-c44307e173b1` | 15 Przanowski-Rzyszko `24e04f97-0353-4fe9-a762-307f33eb5585` |
| 8 Koźniewski-Leutner `04193d40-9e85-4555-a07e-1fff6b544605` | T.12 has no text layer: read page images |

No S-Z. Włodarski's *Uzupełnienia* (1932-38) also cover later letters: Cz.1 `b2637c85-e9db-4332-a022-b385bb7ec3d2`, Cz.2
`49af2b8a-7b0c-4a1d-911b-d58c7e5fa68f`, Cz.3 `2e215a32-61be-4834-9b18-3feb166182ef`, Cz.4
`88bc893e-4d17-4bd6-923c-32641dabf1ee`, Cz.6 `a1fb44b8-411c-4f92-815d-ff671985b520` (Cz.5 not seen).

**Niesiecki**, `https://archive.org/details/herbarzpolskipowNNniesuoft` (text `.../download/<id>/<id>_djvu.txt`): 01 preface
and office lists, no families · 02 A-B · 03 C-D · 04 E-J · 05 K · 06 L-N · 07 O-P · 08 R-S · 09 T-W · 10 Z (and addenda).

## Search a surname or village and open the page
Search the stem without the ending, so plurals (-SCY, -CCY, -OWIE) and cases match. Run it once per volume, for the surname
and again for each village or parish. The hit with the most matches is usually the article. In zsh, wrap in `timeout 200 zsh
-c`.
```bash
armfind() {   # armfind <archive.org id> <stem>, e.g. armfind bc.radom.pl.53-2730 Kowal ; run in an empty folder
  for k in _hocr_searchtext.txt.gz _hocr_pageindex.json.gz _scandata.xml; do
    [ -f "$1$k" ] && continue
    f=$(curl -s -m 60 "https://archive.org/metadata/$1" | grep -o "\"name\":\"[^\"]*$k\"" | cut -d'"' -f4)
    curl -sfL -m 120 -o "$1$k" "https://archive.org/download/$1/$f"; sleep 1
  done
  timeout 60 python3 -I - "$1" "$2" <<'PY'
import gzip, json, re, sys
item, stem = sys.argv[1], sys.argv[2].lower()
t = gzip.open(item + '_hocr_searchtext.txt.gz', 'rt', encoding='utf-8').read()
pages = json.load(gzip.open(item + '_hocr_pageindex.json.gz'))
hidden = {int(n) for n, b in re.findall(r'<page leafNum="(\d+)">(.*?)</page>', open(item + '_scandata.xml').read(), re.S)
          if '>false</addToAccessFormats>' in b}      # leaves that /page/nN does not count
alike = ['lł1', 'eęc', 'aą', 'oó0', 'sś5', 'zźż', 'cće', 'nń', 'wvm', 'ij1']
def letter(c):
    return '[%s]' % ''.join(sorted({c}.union(*[g for g in alike if c in g[:2]])))
pat = r'[\s.\-]{0,3}'.join(map(letter, stem))      # also letterspaced or hyphenated words
for leaf, (a, b, *_) in enumerate(pages):
    m = list(re.finditer(pat, t[a:b], re.I))
    if m and leaf not in hidden:
        n = leaf - sum(h < leaf for h in hidden)
        ctx = t[a:b][max(0, m[0].start() - 20):m[0].end() + 60].replace('\n', ' ')
        print(f'n{n} x{len(m)} https://archive.org/details/{item}/page/n{n} | {ctx}')
PY
}
```
Image of a hit: `https://archive.org/download/<id>/page/n<N>_w1800.jpg`. Read the image before quoting; OCR misreads names
and digits (Niesiecki K can read as H). Cite the printed page number, not n.

## Reading an entry
- "h. X" = of arms X (same arms ≠ same family). "z/de Village" = nest estate. *Przydomek* = byname separating families that
  share a village surname: search it too. "leg.", "wylegitymowany", "dowiódł szlachectwa" = proved nobility before an
  office: note where and when. Boniecki puts non-nobles and foreigners in [ ].
- Full source lists: Boniecki T.1 "Spis źródeł i użytych skróceń" (pp. VI-IX); Uruski T.1 "Spis źródeł i skróceń" (scans
  26-27).
- **Gr.** = grodzki court books, **Z./Ziem.** = ziemski, **Zap./Wyr. Tryb. Lub./Piotr.** = Crown Tribunal entries/judgments,
  **M. / Metr. Kor.** = Crown (and Masovian) Metrica, **ML / Metr. Lit.** = Lithuanian Metrica, **Kancl.**, **Sig.** =
  chancery books, Sigillata, **V.L.** = Volumina Legum, **AGZ** = printed *Akta grodzkie i ziemskie* (Lviv), **A. b. Her.**
  = files of the former Heroldia of the Kingdom, **Ks. poborowe** = tax registers, **DW / Don. Vars.** = Warsaw *donationum*
  books.
- Galicia: **Quat.** (Quaterniones) with volume and folio, often after a legitimation date; **A./Akta Leg(it). Galic.** =
  legitimation files; **A. Wydz. Stan. galic.** = Galician Estates Department; **A. Lwow. For. Nob.** = Lviv nobles' court.
  "M. D. Wąs." is frequent in Boniecki: probably material from Dunin-Wąsowicz (not verified).
- Turning a citation into a request: write down court + town, record type, book number, folio or page, year and persons.
  Then find which archive holds that court's series (szukajwarchiwach.gov.pl; AGAD for the Metrica; TsDIAL Lviv for
  Ruthenian and Galician books, its fond 9 is the Lviv grod court; Lithuanian and Ukrainian lands: archives in Vilnius,
  Minsk, Kyiv). Old citation numbers may differ from today's signatures: ask for a concordance. Many Masovian and Podlasie
  court books burned at AGAD in 1944, so check survival before promising a copy.

## Legitimation lists and files
- Kingdom: Spis 1851 → Sęczys (both works) → the file. Absence does not mean not noble: proof was costly and many never
  applied.
- AGAD Heroldia fonds 219, inventory `https://agad.gov.pl/inwentarze/hero219x.xml` (script): 26 units left, most files
  burned in 1944; unit 18 is an alphabetical index to the lost files (persons legitimised, says AGAD), in Russian alphabet order.
- Refused or deprived, **Warsaw gubernia only**: `https://www.agad.gov.pl/niewylegitymowani/niewylegitymowani.html` (script;
  lists `nname.xml` = proof insufficient, `name.xml` = nobility lost by sentence; source fonds 423, units 269-274).

## Databases
| Resource | Holds, use, limits | Access |
|---|---|---|
| `https://tekidworzaczka.bk.pan.pl` | Teki Dworzaczka: court-book regests and genealogies, Greater Poland, 15th-18th c.; not complete | browser (TLS error to scripts) |
| `https://www.sejm-wielki.pl` | descendants and kin of the Great Sejm members, surname index; verify against sources | free, script |
| `https://wielcy.pl` | Minakowska's large elite genealogy, with full-text Boniecki and Niesiecki editions | paid (79 zł a year, 390 zł lifetime) |
| `https://www.ipsb.nina.gov.pl` | Polish Biographical Dictionary, scholarly lives with sources; only notable people | script (home page), browser |
| `https://www.slownik.ihpan.edu.pl` | historical-geographical dictionary, medieval: villages and their owners, some regions only | free, script |
| *Urzędnicy dawnej Rzeczypospolitej* (series) | verifies that a claimed office holder existed; volumes by land | library; RCIN, KPBC in browser |
| `http://www.pther.org/PDF/biblioteka.html` | free PDFs, incl. *Rocznik Polskiego Tow. Heraldycznego*, new series | script (http) |
| *Miesięcznik Heraldyczny* (1908-39) | articles and corrections to armorials; runs split across digital libraries (Radom, UMCS, WBC) | browser |

For a title, office or village claim, prefer a dated office list or court entry over any armorial or compiled tree. Tree
sites (sejm-wielki, wielcy) give `lead`-level facts until a cited document is seen.
