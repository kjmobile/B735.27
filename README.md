# BA 735 · Lab notebooks (Spring 2027)

Each week has two notebooks with the same numbers as the slides: **Full** (data, figures, models) and **Short** (model lines only).
The data are read by URL, so nothing else has to be downloaded.

## Setup

1. Install [Git](https://git-scm.com/downloads) and Python 3.12 (for example [Miniconda](https://docs.anaconda.com/miniconda/)).
2. In a terminal:
   ```
   git clone https://github.com/kjmobile/B735.27.git
   cd B735.27
   conda create -n ba735 python=3.12
   conda activate ba735
   pip install -r requirements.txt
   jupyter lab
   ```
3. For session 13 (neural networks), also run `pip install -r requirements-nn.txt`. On an Intel Mac, where this does not install,
   use the notebook's Open in Colab button instead.
