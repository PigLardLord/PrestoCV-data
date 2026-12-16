# PrestoCV data

Open data used by [PrestoCV](https://github.com/PigLardLord/PrestoCV), a CV maker for iPhone and iPad: the lists of laws and mandatory trainings a trade's CV may name, and the prepared CVs of each trade that the app fills with the facts a person gives.

Nothing here is about a real person. A prepared CV holds no facts of its own: every name, date, employer and place comes from the person who uses the app.

## Contents

- `norms/`: for each market (it-IT, de-DE, en-GB, en-IE, es-ES, fr-FR, pt-PT), dated lists of the laws, regulations and legally required trainings that the prepared CVs may cite. Each entry holds an identifier, the official title, the official page and the date it was read; never the text of a law.
- `trades/`: the prepared CVs of each trade and market, with the origin of each line. Added once they pass their checks and the maintainer's reading.

The code that writes and checks these files is in the PrestoCV repository (`TradeCVs/`, `Tools/TradeCVTool/`).

## Licence

The data in this repository is licensed under the [Creative Commons Attribution 4.0 International licence](LICENSE) (CC BY 4.0).

Sources keep their own terms:
- Official titles and links of laws come from the official legislation portal of each market, named in each list file.
- Trade descriptions draw on ESCO (European Commission, CC BY 4.0), O*NET (U.S. Department of Labor, Employment and Training Administration, CC BY 4.0) and ROME (France Travail, Licence Ouverte 2.0).

PrestoCV's name and icon are not licensed.
