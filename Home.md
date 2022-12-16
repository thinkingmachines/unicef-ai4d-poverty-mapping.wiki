# Unicef AI4D Poverty Mapping Wiki
> working notes on AI4D Poverty Mapping project

## Links

* [DHS](dhs.md)
* [OSM](osm.md)
* [Ookla](ookla.md)


## Scripts

* DHS Preprocessing - convert source dhs data in stata (.DTA) and shape files (for geotagging) into csv and geojson files
   - module: [povertymapping.dhs_data_proc](https://github.com/thinkingmachines/unicef-ai4d-poverty-mapping/blob/main/povertymapping/dhs_data_proc.py)
   - notebooks: 
      - [test (uses test data)](https://github.com/thinkingmachines/unicef-ai4d-poverty-mapping/blob/main/test-notebooks/explore_dhs.ipynb)
      - [ph (Philippines)](https://github.com/thinkingmachines/unicef-ai4d-poverty-mapping/blob/main/test-notebooks/explore_ph_dhs.ipynb)
      - [tl (Timor Leste)](https://github.com/thinkingmachines/unicef-ai4d-poverty-mapping/blob/main/test-notebooks/explore_tl_dhs.ipynb)
      - [kh (Cambodia)](https://github.com/thinkingmachines/unicef-ai4d-poverty-mapping/blob/main/test-notebooks/explore_kh_dhs.ipynb)
      - [mm (Myanmar)](https://github.com/thinkingmachines/unicef-ai4d-poverty-mapping/blob/main/test-notebooks/explore_mm_dhs.ipynb)
     
* Ookla Preprocessing - filter and feature extraction from downloaded global OOkla to csv files per country 
   - module: [povertymapping.ookla_data_proc](https://github.com/thinkingmachines/unicef-ai4d-poverty-mapping/blob/main/povertymapping/ookla_data_proc.py)
   - notebooks:
      - [test (use test data)](https://github.com/thinkingmachines/unicef-ai4d-poverty-mapping/blob/main/test-notebooks/explore_ookla.ipynb)
      - [ph (Philippines)](https://github.com/thinkingmachines/unicef-ai4d-poverty-mapping/blob/main/test-notebooks/explore_ph_ookla.ipynb)
      - [tl (Timor Leste)](https://github.com/thinkingmachines/unicef-ai4d-poverty-mapping/blob/main/test-notebooks/explore_tl_ookla.ipynb)
      - [kh (Cambodia)](https://github.com/thinkingmachines/unicef-ai4d-poverty-mapping/blob/main/test-notebooks/explore_kh_ookla.ipynb)
      - [mm (Myanmar)](https://github.com/thinkingmachines/unicef-ai4d-poverty-mapping/blob/main/test-notebooks/explore_mm_ookla.ipynb)
      
    
* OSM - feature extraction from downloaded from per country
   - module: [povertymapping.osm_data_proc](https://github.com/thinkingmachines/unicef-ai4d-poverty-mapping/blob/main/povertymapping/osm_data_proc.py)
   - notebooks:
      - [test (using test data)](https://github.com/thinkingmachines/unicef-ai4d-poverty-mapping/blob/main/test-notebooks/explore_osm.ipynb)
      - [ph (Philippines)](https://github.com/thinkingmachines/unicef-ai4d-poverty-mapping/blob/main/test-notebooks/explore_ph_osm.ipynb)

* Nightlights - splitting into per country from downloaded global ntlights data and feature extraction from each country
   - notebooks:
     - [ph (Philippines)](https://github.com/thinkingmachines/unicef-ai4d-poverty-mapping/blob/main/test-notebooks/explore_ph_viirs.ipynb)
* Prepare Train/ Prepare Train test - merging, and filtering of predicted labels and features
   - module: [poverty_mapping.process_train_test](https://github.com/thinkingmachines/unicef-ai4d-poverty-mapping/blob/main/povertymapping/process_train_test.py)
   - notebooks:
      - [prepare train (Philippines)](https://github.com/thinkingmachines/unicef-ai4d-poverty-mapping/blob/main/test-notebooks/ph_prepare_train.ipynb)

      - [process train test (test data)](https://github.com/thinkingmachines/unicef-ai4d-poverty-mapping/blob/main/test-notebooks/explore_process_train_test.ipynb) 
      - [process train test (Philippines)](https://github.com/thinkingmachines/unicef-ai4d-poverty-mapping/blob/main/test-notebooks/explore_ph_process_train_test.ipynb)
* Model Training/Model Evaluation
   - notebooks:
      - [train (Philippines)](https://github.com/thinkingmachines/unicef-ai4d-poverty-mapping/blob/main/test-notebooks/ph_train.ipynb)
      - [evaluate (Philippines)](https://github.com/thinkingmachines/unicef-ai4d-poverty-mapping/blob/main/test-notebooks/ph_evaluate.ipynb)