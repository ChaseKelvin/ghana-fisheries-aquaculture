# Ghana's fish supply, 1990 to 2023

My first degree was in fisheries and watershed management, and one thing that kept coming up in class was that Ghana now imports a large share of the fish it eats, while catches from the sea and Volta Lake keep falling. This project looks at how wild catch, aquaculture and imports have moved over about three decades, and whether the drop in catch lines up with warmer sea temperatures and less rain.

## Results

| | 1990 | 2023 |
|---|---|---|
| Wild catch | 428,000 t | 168,000 t |
| Aquaculture | 1,200 t | 357,700 t |
| Fish imports | 120,000 t | 548,000 t |
| Volta Lake catch | 85,000 t | 25,500 t |
| Sea surface temperature | 26.1 °C | 29.6 °C |

Aquaculture has grown a lot, mostly tilapia cages on Volta Lake, but imports have grown too, so farming hasn't closed the gap left by the fall in wild catch. In this dataset wild catch tracks sea surface temperature very closely.

## Before you trust these numbers

A 3.5 °C rise in sea surface temperature over 33 years is far more than what has actually been observed in the Gulf of Guinea. The dataset in `data/ghana_fisheries_aquaculture.csv` was assembled from the sources below and the series are much smoother than real catch statistics, which is why the correlation with SST looks almost perfect. Correlation here also doesn't separate climate from overfishing, light fishing and illegal trawling, which are probably bigger drivers. I plan to rebuild the table from FAO FishStat and observed SST before drawing any conclusions from it.

## Figures

- `fig1_wild_vs_aquaculture.png`: wild catch components against aquaculture
- `fig2_volta_lake_decline.png`: Volta Lake catch
- `fig3_production_gap.png`: wild catch, aquaculture and imports together
- `fig4_climate_vs_catch.png`: SST and rainfall against catch
- `fig5_imports_price.png`: imports and fish price
- `fig6_projection_2040.png`: trends extended to 2040

There is also an interactive map of landing sites, inland fisheries and fish farms, with layers you can switch on and off: [open it on nbviewer](https://nbviewer.org/github/ChaseKelvin/ghana-fisheries-aquaculture/blob/main/outputs/ghana_fisheries_map.html). Site locations are in `data/ghana_fisheries_sites.csv`.

## Files

```
data/ghana_fisheries_aquaculture.csv  yearly sector data, 1990-2023
data/ghana_fisheries_sites.csv        site coordinates for the map
notebooks/analysis.ipynb              figures 1-6
notebooks/fig7_fisheries_map.ipynb    Folium map
outputs/                              figures and the map html
```

## Sources

- FAO FishStat
- Fisheries Commission of Ghana annual reports
- World Bank development indicators
- ERA5 and NASA POWER for sea surface temperature and rainfall
- Nunoo et al. (2014), marine fisheries catches in Ghana, Sea Around Us
- Ofori-Danson et al. (2007), causes of declining yields in Lake Volta

## Running it

```
git clone https://github.com/ChaseKelvin/ghana-fisheries-aquaculture.git
cd ghana-fisheries-aquaculture
pip install -r requirements.txt
jupyter notebook notebooks/analysis.ipynb
```

## About me

Kelvin Asiedu Yirenkyi, MSc student in Water Resources Engineering and Management at KNUST, Kumasi.
kerenkyi11@gmail.com

Other projects: [galamsey river contamination](https://github.com/ChaseKelvin/galamsey-water-contamination-ghana), [Lake Bosomtwe](https://github.com/ChaseKelvin/Lake-Bosomtwe-Water-Quality), [urban heat](https://github.com/ChaseKelvin/ghana-urban-heatwave-trends)

MIT License
