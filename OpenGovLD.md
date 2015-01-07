# OpenGovLD

[OpenGovLD](https://github.com/OpenGovLD/specs/) is a specification developed in the [Open Government Community Group of the W3C](http://www.w3.org/community/opengov/).

This page is to become a compilation of material which _might_ help implementing OpenGovLD exports for ris-web and ris-scraper (https://github.com/okfde/ris-web/issues/6 and https://github.com/okfde/ris-scraper/issues/1) and imports (https://github.com/okfde/ris-web/issues/13). First complete implementations (as far as the data is available) are planned for Summer 2015 (maybe earlier, maybe later).

## Tasks

- handle media types (`application/ld+json`)
- modify `oparl_basic` in `oparl.py`. Then call something like "oparl_body_data" or "oparl_body_data_ld"
- refactor: automatic export conversions
- analyse ris-scraper, maybe a special "db"-class can be created to write such data dumps
- Test: export after import should be mostly identical

## Python libraries and tools

_mimerender_ is a Python module for RESTful HTTP Content Negotiation
https://github.com/martinblech/mimerender

_PyLD_ - JSON-LD processor written in Python
https://github.com/digitalbazaar/pyld

_RDFLib_ is a Python library for working with RDF, a simple yet powerful language for representing information. 
https://github.com/RDFLib/rdflib

_RDFLib-jsonld_ - JSON-LD parser and serializer plugins for RDFLib (Python 2.5+)
https://github.com/RDFLib/rdflib-jsonld