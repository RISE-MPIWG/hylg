# hylg: fetching the MPIWG – Harvard-Yenching rare local gazetteers from RISE

[![DOI](https://zenodo.org/badge/211085514.svg)](https://zenodo.org/badge/latestdoi/211085514)

> **Project status: retired.** The [RISE & SHINE project](https://www.mpiwg-berlin.mpg.de/research/projects/rise-and-shine-research-infrastructure-study-eurasia) at the Max Planck Institute for the History of Science (MPIWG) has ended. This repository is kept for reference and is no longer maintained: issues and pull requests will not be answered. The hosted RISE services at `rise.mpiwg-berlin.mpg.de` may no longer be available.

The file `FetchTextFromRISE.py` was first composed by [Calvin Yeh](https://www.mpiwg-berlin.mpg.de/users/cyeh) and contains the Python code for fetching the texts in RISE's **MPIWG - 哈佛燕京** collection. You can also modify it to fetch other texts made available via RISE, once you familiarize yourself with the [SHINE API](https://github.com/RISE-MPIWG/.github/blob/main/profile/README.md#the-shine-api) protocol.

The script needs Python 3 and `requests` (`pip install -r requirements.txt`). It downloads from the RISE server at `rise.mpiwg-berlin.mpg.de`. Since the project has been retired, that server may no longer be available. Check the MPIWG project page linked below for other ways to access the collection.

## Data license

This collection of rare Chinese local gazetteers is made available under the [CC BY-NC-ND 4.0 International](https://creativecommons.org/licenses/by-nc-nd/4.0/) license by the Max Planck Institute for the History of Science. More information about this collection can be found [here](https://www.mpiwg-berlin.mpg.de/research/projects/rare-local-gazetteers-harvard-yenching-library-open-access-collection); if you make use of the texts, please cite this webpage accordingly.

These texts contain some tags from the digitization process (such as `<char>`, `<tb>`, `<ls>`, and `<pb>`). You can find out what they represent from [here](https://github.com/SeanyWang/despecs).

## License

The code in this repository (`FetchTextFromRISE.py`) is released under the [MIT License](LICENSE). Copyright (c) 2019-2020 Max Planck Institute for the History of Science.

The MIT License covers only the code. The **texts** it downloads remain under CC BY-NC-ND 4.0, as described above.
