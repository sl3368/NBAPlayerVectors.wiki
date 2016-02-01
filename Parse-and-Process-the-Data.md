Once the data has been downloaded as many CSV files, they must be converted into a format which can be used for inference. The first task is simply scraping the necessary data from CSV files, a simple script has been written to do this. The next step is processing the data into a format which can be used for inference. 

##Parsing CSVs

To get the downloaded CSVs into a Python friendly data format, run the `lineup_csv_parser.py` script. The script is intended to combine the data from multiple download folders. If the same output file is passed to the script, the new data will be aggregated to the previously processed data. To run:

`python lineup_csv_parser.py [download_folder] [output_file]` 

An example of how to use to combine all the data:

`python scripts/lineup_csv_parser.py data/2015/3man/first_folder 2015_3man_data.save`
`python scripts/lineup_csv_parser.py data/2015/3man/second_folder 2015_3man_data.save`

The resulting output file would have the data of both folders.

##Processing for Inference
To then convert into a format for Stan models to run, use the script for respective line up sizes (i.e. 2man, 3man, 4man). For example:

`python scripts/2man/2man_convert_dataobject.py data/2015/2man/2015_2man_data.save [output_path] [rdump_path] [K_vec_length]`

The `[rdump_path]` is the location which should be easily accessible, so that it can be run using the inference code. `[K_vec_length]` is the latent player vectors length. This is a hyperparameter