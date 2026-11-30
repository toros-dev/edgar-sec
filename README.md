<div align="center">
    <img src="https://raw.githubusercontent.com/toros-dev/edgar-sec/main/assets/exported/edgar-sec_banner.png" alt="edgar-sec Logo">
</div>

## A typed Python client for the SEC EDGAR API: filing histories and XBRL facts as dataclasses, sync and async, inside the SEC's rate limit.

|                  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **CI / Quality** | [![Build](https://github.com/toros-dev/edgar-sec/actions/workflows/main.yml/badge.svg)](https://github.com/toros-dev/edgar-sec/actions/workflows/main.yml) [![Analyze](https://github.com/toros-dev/edgar-sec/actions/workflows/analyze.yml/badge.svg)](https://github.com/toros-dev/edgar-sec/actions/workflows/analyze.yml) [![Tests](https://github.com/toros-dev/edgar-sec/actions/workflows/test.yml/badge.svg)](https://github.com/toros-dev/edgar-sec/actions/workflows/test.yml) [![Docs](https://github.com/toros-dev/edgar-sec/actions/workflows/docs.yml/badge.svg)](https://toros-dev.github.io/edgar-sec/) [![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff) |
| **Security**     | [![CodeQL](https://github.com/toros-dev/edgar-sec/actions/workflows/codeql.yml/badge.svg)](https://github.com/toros-dev/edgar-sec/actions/workflows/codeql.yml) [![Best Practices](https://www.bestpractices.dev/projects/10210/badge)](https://www.bestpractices.dev/projects/10210) [![Socket](https://socket.dev/api/badge/pypi/package/edgar-sec/2.0.1?artifact_id=tar-gz)](https://socket.dev/pypi/package/edgar-sec/overview/2.0.1/tar-gz)                                                                                                                                                                                                                                                                                                                                     |
| **Coverage**     | [![Coverage](https://codecov.io/gh/nikhilxsunder/edgar-sec/graph/badge.svg?token=RDI3Q99UJB)](https://codecov.io/gh/nikhilxsunder/edgar-sec)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Packaging**    | [![uv](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/uv/main/assets/badge/v0.json)](https://github.com/astral-sh/uv) [![Hatch project](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/pypa/hatch/master/docs/assets/badge/v0.json)](https://github.com/pypa/hatch)                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| **Distribution** | [![PyPI](https://img.shields.io/pypi/v/edgar-sec.svg)](https://pypi.org/project/edgar-sec/) [![Python Versions](https://img.shields.io/pypi/pyversions/edgar-sec.svg)](https://pypi.org/project/edgar-sec/) [![Conda-Forge](https://img.shields.io/conda/vn/conda-forge/edgar-sec.svg)](https://anaconda.org/conda-forge/edgar-sec)                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **License**      | [![License](https://img.shields.io/github/license/toros-dev/edgar-sec.svg)](https://github.com/toros-dev/edgar-sec/blob/main/LICENSE)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| **Usage**        | [![PyPI Downloads](https://static.pepy.tech/badge/edgar-sec)](https://pepy.tech/projects/edgar-sec) [![Conda Downloads](https://img.shields.io/conda/dn/conda-forge/edgar-sec.svg)](https://anaconda.org/conda-forge/edgar-sec)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |

> **Stable, with a rebuild planned.** edgar-sec is at `2.0.1`, and this README describes that release. The maintainers are planning a rebuild of the package; until it ships, the API below is the one to write against.

## What it is

edgar-sec is a small, typed client for the SEC's EDGAR data API. It covers the four JSON endpoints the SEC publishes at `data.sec.gov`, returns each response as a dataclass with named, annotated fields, offers every call in a synchronous and an asynchronous form on one client, and spaces its requests to stay within the SEC's limit of ten per second. It does not interpret what it fetches: a fact comes back as the SEC reported it, with its tag, period, form and accession number.

| Method                | SEC endpoint                                             | Returns             | Contents                                                                                                |
| --------------------- | -------------------------------------------------------- | ------------------- | ------------------------------------------------------------------------------------------------------- |
| `get_submissions`     | `/submissions/CIK##########.json`                        | `SubmissionHistory` | Entity profile (name, tickers, SIC, addresses, former names) and its filings, each a `Filing`           |
| `get_company_concept` | `/api/xbrl/companyconcept/CIK…/{taxonomy}/{tag}.json`    | `CompanyConcept`    | Every disclosure of one XBRL concept by one company, each a `UnitDisclosure`                            |
| `get_company_facts`   | `/api/xbrl/companyfacts/CIK….json`                       | `CompanyFacts`      | Every XBRL concept a company has reported, grouped by taxonomy (`TaxonomyFacts`, `TaxonomyDisclosures`) |
| `get_frames`          | `/api/xbrl/frames/{taxonomy}/{tag}/{unit}/{period}.json` | `Frame`             | One concept for one calendar period across all filers, each a `FrameDisclosure`                         |

The same four methods are on `EdgarAPI().Async` as coroutines. `EdgarHelpers` holds the period and CIK utilities the client uses, in sync and async forms.

edgar-sec is the transport layer of a small stack:

| Package                                                             | Role                                                | Relation to edgar-sec                                   |
| ------------------------------------------------------------------- | --------------------------------------------------- | ------------------------------------------------------- |
| `edgar-sec`                                                         | Transport: requests, rate limiting, typed responses | This package                                            |
| [`toros`](https://github.com/toros-dev/toros)                       | Representation: point-in-time financial statements  | Reads the `CompanyFacts` objects edgar-sec returns      |
| [`cultivars-data`](https://github.com/nikhilxsunder/cultivars-data) | Data layer of cultivars                             | Installs edgar-sec alongside its other provider clients |

edgar-sec requires `httpx`, `tenacity`, `cachetools` and `asyncache`, and nothing else.

## Installation

Requires Python 3.9 or later.

```bash
pip install edgar-sec
```

From conda-forge:

```bash
conda install -c conda-forge edgar-sec
```

With `uv`:

```bash
uv add edgar-sec
```

The package ships a `py.typed` marker. The `types` extra adds the stub packages its dependencies need under `mypy`:

```bash
pip install "edgar-sec[types]"
```

## Quick start

The SEC's API takes no key. Companies are identified by their Central Index Key (CIK), passed as a string; a CIK shorter than ten digits is zero-padded for you.

### One concept for one company

```python
import edgar_sec as ed

edgar = ed.EdgarAPI()

concept = edgar.get_company_concept(
    taxonomy="us-gaap",
    tag="AccountsPayableCurrent",
    central_index_key="0000320193",        # Apple Inc.
)
concept.entity_name, concept.label          # who reported it, and the taxonomy's label for the tag

latest = concept.units[-1]                  # a UnitDisclosure
latest.val, latest.units, latest.end        # the value, its unit of measure, the period end
latest.form, latest.filed, latest.accn      # the form, filing date and accession number it came from
```

### Everything a company has reported

```python
facts = edgar.get_company_facts(central_index_key="0000320193")

for taxonomy in facts.facts:                # one TaxonomyFacts per taxonomy: us-gaap, dei, ...
    print(taxonomy.taxonomy, len(taxonomy.disclosures))

us_gaap = next(t for t in facts.facts if t.taxonomy == "us-gaap")
first = us_gaap.disclosures[0]              # a TaxonomyDisclosures: one concept
first.name, first.label, len(first.units)   # its tag, its label, and how many times it was reported
```

### A filing history

```python
history = edgar.get_submissions(central_index_key="0000320193")

history.name, history.tickers, history.sic_description, history.fiscal_year_end

annual = [f for f in history.filings if f.form == "10-K"]
annual[0].accession_number, annual[0].filing_date, annual[0].report_date, annual[0].primary_document
```

### One concept across all filers

```python
frame = edgar.get_frames(
    taxonomy="us-gaap",
    tag="AccountsPayableCurrent",
    unit="USD",
    period="CY2019Q1",                      # also accepts "YYYY-MM-DD" or a datetime
    instantaneous=True,                     # a balance at a point in time; requests the CY2019Q1I frame
)
frame.label, frame.pts                      # the concept's label and the number of filers in the frame

for d in frame.disclosures[:3]:             # FrameDisclosure
    print(d.entity_name, d.val, d.end, d.accn)
```

A frame aligns each filer's fiscal period to the nearest calendar period, so the facts in one frame do not all share the same exact dates.

### Async

`EdgarAPI().Async` has the same methods as coroutines and shares the parent client's cache and rate limit, so concurrent calls are still spaced to ten per second:

```python
import asyncio
import edgar_sec as ed


async def main() -> None:
    edgar = ed.EdgarAPI().Async
    facts, history = await asyncio.gather(
        edgar.get_company_facts(central_index_key="0000320193"),
        edgar.get_submissions(central_index_key="0000320193"),
    )
    print(facts.entity_name, len(history.filings))


asyncio.run(main())
```

### Caching

```python
edgar = ed.EdgarAPI(cache_mode=True, cache_size=256)
```

With `cache_mode=True` a repeated request for the same endpoint is answered from an in-memory first-in, first-out cache of `cache_size` responses and does not reach the SEC. The cache lives on the client and is gone when the client is.

## Design

Three commitments run through the package and are worth knowing before you read any docstring.

**Every response is a typed record.** No method returns a raw dictionary. Each endpoint has a dataclass for its response and for the records inside it, with annotated fields named after what they hold (`accession_number`, `filing_date`, `val`, `accn`), built by a `to_object` classmethod with a `to_object_async` twin.

**Sync and async are one surface.** Every public method exists in both forms with the same name, arguments and return type. The asynchronous client is an attribute of the synchronous one and shares its configuration, cache and limiter, so moving a script from one to the other changes one line.

**The client keeps you inside the SEC's limits.** Requests are spaced to at most ten per second, the ceiling the SEC publishes, without configuration. A request that fails is retried twice more at one-second intervals; if the third attempt fails, the call raises `tenacity.RetryError` wrapping the underlying `httpx` error.

## Documentation

- <https://toros-dev.github.io/edgar-sec/>

The documentation site is being rewritten. Where it disagrees with this README, the README is current.

## Development

```bash
git clone https://github.com/toros-dev/edgar-sec.git
cd edgar-sec
uv sync --all-groups
uv run pytest                               # unit and property-based tests
uv run ruff check . && uv run ruff format --check .
uv run mypy src
uv run make -C docs html                    # documentation
```

Contributions are welcome; see [CONTRIBUTING.md](https://github.com/toros-dev/edgar-sec/blob/main/CONTRIBUTING.md) for the conventions and [SECURITY.md](https://github.com/toros-dev/edgar-sec/blob/main/SECURITY.md) for reporting vulnerabilities.

## Citation

If edgar-sec contributes to published work, cite the repository:

```bibtex
@software{sunder_edgar_sec,
  author  = {Sunder, Nikhil},
  title   = {edgar-sec: A typed Python client for the SEC EDGAR API},
  year    = {2026},
  url     = {https://github.com/toros-dev/edgar-sec}
}
```

## License

MIT. See [LICENSE](https://github.com/toros-dev/edgar-sec/blob/main/LICENSE). Releases up to and including `2.0.1` were published under AGPL-3.0-or-later.
