# NTU-API_Documentation

## TODOs and Pending Subjects

***Documents***

- GET /tickets/{id}/attendees/{id}/document_attendees
    - type `SIGNED_CONTRACT` associated to `signature_status`, `deposit_status` and `signed_at` ? 
        - Need to understand? 
        - Is it a reliable way to determine the fact that a contract/agreement has been signed? 
    - also supposing that `step` is the ticket's step at which the document was added?    
    - and realizing that documents can be uploaded through the API but not downloaded? Is this by design?

***Lifecycle***
    - Undocumented lifecycle attributes: `advantages_completed`, `advantages_validated`

***Not Yet Covered***

- `additional_costs`

## Tools 

### PDF generation

For the time being, easiest way to share the doc is to provide a .pdf.

Pending a more integrated solution, such as associating the Swagger to the .md in some way.

#### Pandoc

- Pandoc: https://pandoc.org/installing.html
- Pandoc tips: https://dev.to/hardyweb/building-a-pdf-from-markdown-with-pandoc-images-code-blocks-toc-and-mermaid-5f8j
- Mac: https://github.com/jimlinntu/BasicTex-Installation-Guide-on-macOS
    - Install BasicTeX on Mac with Homebrew using brew install --cask basictex
- Fonts: DejaVu, Noto, Libertinus, and Fira, using Mona Sans as the best alternative
- Tips: Pandoc may fail to recognize lists when using its default Markdown reader because it requires a blank line before a list. Use -f commonmark

***Check install***

```bash
⭢  which pdflatex
/Library/TeX/texbin/pdflatex
⭢  which pandoc
/usr/local/bin/pandoc
```
***Pandoc YAML meta-data***

> Meta-date defines information used by Pandoc to generate the pdf.

***In the document***

`\newpage` on a single line to force a page break 

***In the header***
- title 
- version 
- date 
- fontsize

```yaml
---
title: "NTU API Documentation V1.0"
date: "2026-12-18"
documentclass: scrartcl
fontsize: 13pt
header-includes:
  - \usepackage{float}
---
```

***Generation commands***

- Aptos `mainfont` variation
```bash
pandoc NTU-API_overview.md -o NTU-API_overview.pdf \
    --toc --toc-depth=4 \
    -V mainfont="Aptos Sans" \
    -V geometry:"top=1.5cm, bottom=2.5cm, left=2cm, right=2cm"
```

- Mona `sansfont` variation 
```bash
NTU-API_Documentation > pandoc NTU-API_overview.md -o NTU-API_overview.pdf \
    --toc --toc-depth=4 \
    -V sansfont="Mona Sans" \
    -V geometry:"top=1.5cm, bottom=2.5cm, left=2cm, right=2cm"    
```
