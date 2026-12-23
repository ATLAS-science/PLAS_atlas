# PLAS Authors Atlas

**Open the atlas: https://atlas-science.github.io/PLAS_atlas/**

A map of the people of **PLAS, the Workshop on Programming Languages and Analysis for Security**: a workshop on safe programs: how a programming language can stop a program from giving away secrets.

- Every circle is a person who took part in PLAS.
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at PLAS.
Type a name or a word of a title in the search box.

## Where it was held

PLAS has its own organizers. It met with PLDI from 2006 to 2013, with ECOOP (a European conference on programming) in 2014 and 2015, and with CCS (a conference on computer security) from 2016 to 2020.

| Host | Conference | Years in this atlas |
|---|---|---|
| PLDI | The ACM SIGPLAN Conference on Programming Language Design and Implementation | 2006, 2007, 2008, 2009, 2010, 2011, 2012, 2013 |
| ECOOP | The European Conference on Object-Oriented Programming | 2014, 2015 |
| CCS | The ACM Conference on Computer and Communications Security | 2016, 2017, 2018, 2019, 2020 |

## Where the data come from

- The papers and the names of the chairs come from dblp (https://dblp.org/db/conf/pldi/, https://dblp.org/db/conf/ecoop/ and https://dblp.org/db/conf/ccs/). Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- **Not complete yet**: the invited talks without a paper, the chairs of 2017, and the meetings after 2020.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
