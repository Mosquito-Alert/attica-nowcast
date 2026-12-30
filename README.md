# Attica mosquito nowcast

Daily estimates of the activity of *Aedes* mosquitoes in Attica, for the region as a whole,
from the smart traps of the Benaki Phytopathological Institute and the weather. The site,
[labs.mosquitoalert.com/attica-nowcast](https://labs.mosquitoalert.com/attica-nowcast/), shows them as charts. This
repository holds the site's code; every estimate it has published is in
[Mosquito-Alert/attica-nowcast-data](https://github.com/Mosquito-Alert/attica-nowcast-data), with a description of
each file. The site is a preview: it is still being built, and its pages and wording may change.

The estimates come from the smart-trap model of the article *Nowcasting, Hindcasting, and Forecasting Urban Vector
Mosquitoes for Public Health Decision-Making* (Palmer et al., [preprint](https://doi.org/10.64898/2026.12.19.775505)), developed for Barcelona, fitted again every
morning to the Institute's traps with the ERA5-Land weather record of the Athens basin.

## Licence

The site's own code is under the GNU General Public License v3.0 (`LICENSE`); the data, in
[Mosquito-Alert/attica-nowcast-data](https://github.com/Mosquito-Alert/attica-nowcast-data), are under the
[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) licence. The
libraries in `assets/vendor/` keep their own licences (the files beside them): d3 and Observable Plot (ISC), Leaflet
(BSD 2-Clause).

## How to cite

Palmer JRB, Eritja R, Sanpera-Calbet I, Montalvo T, Encarnação J, Michaelakis A, Molina I, Bartumeus F.
Nowcasting, Hindcasting, and Forecasting Urban Vector Mosquitoes for Public Health Decision-Making. Preprint, bioRxiv: [doi:10.64898/2026.12.19.775505](https://doi.org/10.64898/2026.12.19.775505).
Code: [doi:10.5281/zenodo.24609858](https://doi.org/10.5281/zenodo.24609858).

## Funding

This project has received funding from the European Research Council (ERC) under the European Union’s Horizon 2020
research and innovation programme (Grant agreement No. 853271), and from the European Union's Horizon Europe
programme (E4Warning, 101086640). The content of this website represents the views of the author only and is his
sole responsibility. The European Commission does not accept any responsibility for the use that may be made of the
information it contains.
