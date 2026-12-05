# SmartPothole: Submission Documents (SE 331, Section 42_H1)

Submitted to **Dipta Dipayan Kar**. Deadline: 9 December 2026, 11:59 PM. Presentation: 10 December.

| # | Requirement (from the board) | Word | PDF |
|---|---|---|---|
| 1 | SRS large doc (as lab report) + code of main features | `SRS_Lab_Report_42_H1_05_022_682_628.docx` | `SRS_Lab_Report_42_H1_05_022_682_628.pdf` |
| 2 | Project proposal | `Project_Proposal_42_H1_05_022_682_628.docx` | `Project_Proposal_42_H1_05_022_682_628.pdf` |
| 3 | Only code part + short descriptions | `Code_Documentation_42_H1_05_022_682_628.docx` | `Code_Documentation_42_H1_05_022_682_628.pdf` |
| 4 | Diagrams and workflows | `Diagrams_and_Workflows_42_H1_05_022_682_628.docx` | `Diagrams_and_Workflows_42_H1_05_022_682_628.pdf` |
| 5 | Group discussion doc | `Group_Discussion_42_H1_05_022_682_628.docx` | `Group_Discussion_42_H1_05_022_682_628.pdf` |
| 6 | Presentation slides (project pushed to Git, fork included) | `Presentation_Slides_42_H1_05_022_682_628.pptx` | `Presentation_Slides_42_H1_05_022_682_628.pdf` |

Files are named `DocName_Section_GroupNo_IDs` (last 3 digits of each member ID). Documents 1 to 4 carry the DIU "Project Assignment Report" cover sheet; the group discussion carries the "Project Report" cover sheet.

## Team
- Mohammad Ali Nayeem (232-35-022), Team Lead: did all of the work (AI/ML, Android, web frontend, Firebase backend, testing, deployment, documents and slides)
- Mubashir Alam (232-35-682), Member: attended the group discussion only
- Nayem Miah (232-35-628), Member: attended the group discussion only

## Links
- Source code: https://github.com/kazinayeem/smart-road-ai
- Android APK: https://shorturl.at/2Ssjl
- Web dashboard: https://smartpothole-ai.vercel.app
- Project video: https://shorturl.at/wMhFc
- Demo video (YouTube): https://youtu.be/4Cp7OcaJe8g

## Rebuilding
All documents are generated from `build/` (Python 3, `python-docx`, `python-pptx`, `matplotlib`, Google Chrome for PDF).
Code listings are read directly from the repository, so they always match the current code.
The slides are built from the team's own deck (`build/reference_presentation.pptx`): `slides.py` adds the DIU title details, a Team slide, a Links slide with QR codes and the credit line, switches fonts to Arial, and `pptx_to_pdf.py` draws the PDF.

```bash
cd documentation/submission/build
python3 diagrams.py
for f in doc_srs doc_proposal doc_code doc_diagrams doc_discussion slides; do python3 $f.py; done
```

Team details and course info are in `build/render.py` (`TEAM`, `COURSE`).
