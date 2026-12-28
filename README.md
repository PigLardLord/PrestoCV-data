# PrestoCV data

Open data used by [PrestoCV](https://github.com/PigLardLord/PrestoCV), a CV maker for iPhone and iPad: the lists of laws and mandatory trainings a trade's CV may name, and the phrase bank: the ready lines of each trade that a person may tick into their CV and edit.

Nothing here is about a real person. A line of the bank holds no employer, name, date, certificate or licence: those come only from the person who uses the app.

## Contents

- `norms/`: for each market (it-IT, de-DE, en-GB, en-IE, es-ES, fr-FR, pt-PT), dated lists of the laws, regulations and legally required trainings that the prepared CVs may cite. Each entry holds an identifier, the official title, the official page and the date it was read; never the text of a law.
- `bank/`: the phrase bank, one file per market and part, `<market>.<part>.json`. The `curated` part holds lines written for the bank; the `open` part, still to come, will hold the lines of the open sources below. A trade has its names, its ESCO occupations, the legal qualifications the app may ask about and the ids of its lines, the most common first; a line has its section (`profile`, `duty`, `skill`), one to three wordings and its source (`prestocv` when written for the bank). `qualificationNames` gives, for a legal qualification, the words a CV shows once the person has said they hold it. `{years|anno|anni}` is the place of the person's own number of years. The curated lines were drafted with a language model and checked by the project.

The code that writes and checks these files is in the PrestoCV repository (`TradeCVs/`, `Tools/TradeCVTool/`).

## Licence

The data in this repository is licensed under the [Creative Commons Attribution 4.0 International licence](LICENSE) (CC BY 4.0).

Sources keep their own terms:
- Official titles and links of laws come from the official legislation portal of each market, named in each list file.
- Trade descriptions draw on ESCO (European Commission, CC BY 4.0), O*NET (U.S. Department of Labor, Employment and Training Administration, CC BY 4.0) and ROME (France Travail, Licence Ouverte 2.0).

PrestoCV's name and icon are not licensed.
