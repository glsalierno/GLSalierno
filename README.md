# Gabriel Leonardo Salierno

I build research tools for chemical hazard screening, FTIR interpretation, and solvent selection at the Toxics Use Reduction Institute (TURI), UMass Lowell. My work brings together green chemistry, chemical engineering, and computational modeling.

Landing page: [GLSalierno site](https://glsalierno.github.io/GLSalierno/) (published from `site/` once GitHub Pages is enabled).

## Start with what you want to do

| I want to… | Start here |
| --- | --- |
| Look up a chemical's identifiers, properties, and reported hazards | [Quick Hazard Assessment](https://github.com/glsalierno/quick-hazard-assessment-app). [Open the hosted app](https://quick-hazard-assessment-app.streamlit.app) (Streamlit sign-in may be required) and try acetone, CAS `67-64-1`. This is a screening tool, not a compliance determination. |
| Interpret an FTIR spectrum and see the evidence behind an assignment | [SpectraReason](https://github.com/glsalierno/SpectraReason). [Download the example HTML report](https://github.com/glsalierno/SpectraReason/blob/main/reports/reference_snapshots/front/REPORT.html) and open it in a browser, or [generate your first report](https://github.com/glsalierno/SpectraReason#quickstart-with-ml). |
| Prepare inputs for Hansen solubility parameter calculations | Start with [CAS numbers](https://github.com/glsalierno/cas-to-HSPiP_data) or [chemical names](https://github.com/glsalierno/name-to-HSPiP_data). The workflows use PubChem and require HSPiP to calculate the parameters. |

## More research utilities

- [TURI Safe Chem DB](https://github.com/glsalierno/turi-safe-chem-db): Screen chemical hazards and find data for comparing safer solvents, including automatic TURI hazard score screening (six science categories, 0-10, overall = max).
- [Live Solvent Assess](https://github.com/glsalierno/live-solvent-assess): Evaluate solvent safety and performance from a CAS number.
- [eppur-fluctuat](https://github.com/glsalierno/eppur-fluctuat): Research workflows for protein–ligand docking and QSAR.
- [PubChem toxicology retriever](https://github.com/glsalierno/pubchem-toxinfo-cas-retriever): Retrieve reported toxicology asynchronously by CAS number.
- [PubChem flash-point retriever](https://github.com/glsalierno/pubchem-flashpoint-retriever): Retrieve reported flash points by CAS number.
- [ASKCOS combustion estimator](https://github.com/glsalierno/askcos-combustion-estimator): Estimate combustion properties for research and screening.

## Reuse and citation

Check the repository README for inputs, dependencies, and scope. If you use a tool in research, cite the version you ran: use the versioned Zenodo record where available, or record the release tag and commit. Consult the repository's license before redistributing code or data.

<details>
<summary>Previously listed software citations</summary>

- Salierno, G. L. (2026). cas-to-chem-data: A tool for retrieving chemical data from CAS numbers (Version 1.0.0). Zenodo. https://doi.org/10.5281/zenodo.18475382
- Salierno, G. L. (2026). askcos-combustion-estimator: Semi-empirical combustion property estimation (Version 1.0.0). Zenodo. https://doi.org/10.5281/zenodo.18475328
- Salierno, G. L. (2026). name-to-HSPiP_data: Chemical name to HSPiP data converter (Version 1.0.0). Zenodo. https://doi.org/10.5281/zenodo.18475390
- Salierno, G. L. (2026). pubchem-flashpoint-retriever: PubChem flashpoint data extraction tool (Version 1.0.0). Zenodo. https://doi.org/10.5281/zenodo.18475367
- Salierno, G. L. (2026). cas-to-HSPiP_data: CAS number to HSPiP data converter (Version 1.0.0). Zenodo. https://doi.org/10.5281/zenodo.18475399

</details>

## Research and contact

My broader interests include transport phenomena, chemometrics, heterogeneous catalysis, and safer chemical technologies. If you're testing a tool, a small public example and the release or commit help me reproduce what you see.

[ORCID](https://orcid.org/0000-0002-2903-0575) · [Google Scholar](https://scholar.google.com/citations?user=gSArq_8AAAAJ&hl=es) · [ResearchGate](https://www.researchgate.net/profile/Gabriel-Salierno)
