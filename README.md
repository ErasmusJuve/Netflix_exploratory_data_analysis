#
## Preparacion del entorno local 
```bash
# crear un entorno virtual
python3 -m virtualenv venv
# activacion del venv
sourve venv/bin/activate

# instalar librerias 
# Ojo puede isntalar muchas mas porque son necesarias, no te preocupes
pip install numpy pandas matplotlib jupyter seaborn

# crear la estructura del proyecto
analisis_datos_netflix/
├─ notebooks/
│   └─ netflix_analysis.ipynb
├─ data/
│   └─ netflix_titles.csv
└─ README.md

# descargar el dataset de https://www.kaggle.com/datasets/shivamb/netflix-shows

# Comenzar con el analisis
# indicado en el notebook notebooks/Netflix_exploratory_data_analysis.ipynb