# BASE-Import
Verfügbare Felder:
* Titel - dctitle
* DOI - dcdoi
* Autoren - dccreator + dcperson
* ~Autoren der Institution~
* Größere Einheit - dcsource
* Verlag - dcpublisher
* Publikationsdatum - dcdate | dcyear
* Sprache - dclang
* Link - dclink
* ~Förderer~
* Publikationstyp - dctypenorm | dctype
* ~OA-Kategorie~
* ~Vertrag~
* Lizenz - dcrightsnorm
* ~Rechnungsinformation~
* Status - 0
* ~Herausgeber~
* ~Abstract~
* ~Zitationsangabe~
* ~Seitenzahl~
* ~Peer-Review~

# Crossref-Import
Verfügbare Felder:
* Titel - title
* DOI - doi
* Autoren - author
* Autoren der Institution - author (with testing affiliation tags)
* Größere Einheit - container-title + issn
* Verlag - publisher
* Publikationsdatum - published-online + published-print + approved + accepted
* Sprache - language
* Link - URL
* Förderer - funder
* Publikationstyp - type
* ~OA-Kategorie~
* ~Vertrag~
* Lizenz - license
* ~Rechnungsinformation~
* Status - 1
* ~Herausgeber~
* Abstract - abstract
* ~Zitationsangabe~
* Seitenzahl - page (only with "x-y")
* ~Peer-Review~

# OpenAccessMonitor-Import
Verfügbare Felder:
* ~Titel~
* DOI - doi
* ~Autoren~
* ~Autoren der Institution~
* Größere Einheit - journal.title + issns
* Verlag - publisher.name
* Publikationsdatum - published-date
* ~Sprache~
* ~Link~
* ~Förderer~
* ~Publikationstyp~
* OA-Kategorie - oa_color
* ~Vertrag~
* Lizenz - license
* ~Rechnungsinformation~
* Status - 0
* ~Herausgeber~
* ~Abstract~
* ~Zitationsangabe~
* ~Seitenzahl~
* ~Peer-Review~

# OpenAlex-Import
Verfügbare Felder:
* Titel - title
* DOI - doi
* Autoren - authorships.author.display_name
* Autoren der Institution - authorships.orcid + display_name + is_corresponding (based on institution ID in config)
* Größere Einheit - primary_location.source.display_name
* Verlag - primary_location.source.host_organization_name
* Publikationsdatum - publication_date | publication_year
* Sprache - language
* Link - primary_location.landing_page_url
* Förderer - grants.funder_display_name
* Publikationstyp - type (depending on primary_location.source.type)
* OA-Kategorie - open_access.oa_status (diamond if apc_list.value = 0)
* ~Vertrag~
* Lizenz - license
* Rechnungsinformation - (apc_paid|apc_list).value + currency
* Status - 1
* ~Herausgeber~
* ~Abstract~ 
* Zitationsangabe - biblio (string is constructed)
* Seitenzahl - biblio.last_page - biblio.first_page + 1
* ~Peer-Review~

# PubMed-Import
Verfügbare Felder:
* Titel - Article.ArticleTitle
* DOI - Article.ELocationID (if EIdType is doi)
* Autoren - Article.AuthorList.Author
* Autoren der Institution - Article.AuthorList.Author (with testing affiliation tags)
* Größere Einheit - Article.Journal.Title + ISSN
* ~Verlag~
* Publikationsdatum - Article.ArticleDate | Article.Journal.JournalIssue.PubDate
* Sprache - Article.Language
* ~Link~
* ~Förderer~
* Publikationstyp - Article.PublicationTypeList.PublicationType
* ~OA-Kategorie~
* ~Vertrag~
* ~Lizenz~
* ~Rechnungsinformation~
* Status - 1
* ~Herausgeber~
* Abstract - Article.Abstract.AbstractText
* ~Zitationsangabe~
* ~Seitenzahl~
* ~Peer-Review~