In order to perform inference, we use the probabilistic programming language called Stan. The beauty of this programming language is its ability to quickly iterate through various models without having to change much code. Stan code compiles to executables, thus no additional installations are necessary. To perform inference on the data that was process using ADVI (Auto-differentiation Variational Inference) simply run:

`./models/[lineup_size]/[lineup_executable] variational data file=[rdump_file_path]`

For example, for a 2man lineup:

`./models/2man/linup_2man variational data file=data/2man_datafile_rdump.data`

The R-dump file was generated in the previous section using the processing script for the respective line up size. The output of this will be a CSV file which will be parsed and processed in the next section.