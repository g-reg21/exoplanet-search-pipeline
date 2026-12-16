# Pipeline for exoplanet search

A step-by-step Jupyter notebook that provides the instructions to search for exoplanets using the transit method. It builds on the lightkurve library, that provides functionality for searching, processing and analyzing data gathered by the Kepler and the TESS space telescopes. While not particularly ambitious, this notebook serves as an introduction to the vast world of exoplanet search.

## How it works

Follow the step by step instructions provided in the notebook, that go in more detail about the science behind the graphs and the data you build in the searching process. You will need to choose a target star autonomously and provide the code identifiers to lightkurve's searching functions. To do this easily you can use the MAST portal (see resources below), that provides advanced search functionality. After that you just need to run the various steps and play around with some parameters to understand how the data works!

## Installation

```bash
git clone https://github.com/g-reg21/facial-emotion-to-abstract-art.git
cd facial-emotion-to-abstract-art

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
```

## Resources

MAST portal: https://mast.stsci.edu/portal/Mashup/Clients/Mast/Portal.html

## License

Released under the [MIT License](LICENSE).
