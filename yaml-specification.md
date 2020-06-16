Any yaml list items that are identified as "optional" can be left out of the yaml file. The default value that is described will used if it is not user specified.

## process_data

- **required**
- either boolean, or list of all four data files, where each of them is a boolean:
  - sys_cond_data
  - pe_data
  - csd_data
  - crss_short_cond_data

Example 1, process all four data sources:
```
process_data: TRUE
```

Example 2, process none of the data sources:
```
process_data: FALSE
```

Example 3, process 3 of 4 data sources:
```
process_data:
  sys_cond_data: TRUE
  pe_data: TRUE
  csd_data: TRUE
  crss_short_cond_data: FALSE
```
## folders

- **required**
- sequence of the following string scalars.
  - i_folder - required
    - this is the folder that includes all Scenario folders (see below). 
  - CRSSDIR - optional. Defaults to CRSS_DIR environment variable if not specified.
  - crss_month - required
  - pdf_name - required
  - extra_label - optional. Defaults to `''` if not specified.

`CRSSDIR`, `crss_month`, and `pdf_name` together control the output location and name. The code creates a results folder inside of `CRSSDIR` if it does not already exist, and then creates the `crss_month` folder inside of that folder. The `pdf_name` is stored in that folder, as are other folders containing temporary data and certain figures that are saved as png files. `extra_label` can be used to add extra text to the beginning of all saved files.

Example 1: 
```
folders:
  i_folder: "C:/alan/CRSS/Scenario"
  CRSSDIR: "C:/alan/CRSS/tmp_output"
  crss_month: "dev"
  pdf_name: 'ig_vs_na.pdf'
  extra_label: ""
```

This example will read in scenario data from C:/alan/CRSS/Scenario. It will store results in C:/alan/CRSS/tmp_output/results/dev, specifically C:/alan/CRSS/tmp_output/results/dev/ig_vs_na.pdf will contain most figures.

Example 2:

```
folders:
  i_folder: "C:/alan/CRSS/Scenario"
  crss_month: "dev"
  pdf_name: 'ig_vs_na.pdf'
  extra_label: ""
```

This example will read in scenario data from the same folder. However, it will use the CRSS_DIR environment variable to determine where the output will be saved to. If `Sys.getenv("CRSS_DIR")` returned C:/alan/CRSS/tmp_output, then it would work the same as example 1.

## global defaults

Can be overwritten by specifying any in the yaml. Defaults are listed here. 

- start_year - year that plots will start in. 
- end_year - year that plots will end in
- ic_dim_number - scenario folders are typically specified in "Model,Supply,Demand,Policy,InitialCondition,Other" format. Because some code specifically breaks out by initial conditions, we need to know which "dimension" corresponds to the initial conditions, where dimension is the number in the comma separated folder name. 
- legend_wrap - number of characters where legends will wrap at. setting to NULL will not wrap legend entries at all
- color_label - how to label the color scale on the plots' legends

```
defaults:
  - start_year: 2019
  - end_year: 2060
  - ic_dim_number: 5
  - legend_wrap: 20
  - color_label: "Scenario"
```

## scenarios

- required
- sequence of scenario sequences 

### scenario sequences

- required (at least 1)
- includes following required sequences
  - name - string scalar. This can also be an r expression wrapped in quotes. Ex: "\` r file.path('a', 'b')\`"
  - folder - string scalar or sequence. This can also be an r expression wrapped in quotes. Ex: "\`r RWDataPlyr::rw_scen_gen_names('DNF', 'CT', c('IG', 'NA'))\`"
  - ic - string scalar or sequence. string scalar should be file to initial condition data or it can be an r expression wrapped in quotes. Ex: "\`r file.path('a', 'b')\`". sequence has two entries. 
    - powell - float scalar
    - mead - float scalar
  - start_year - float scalar
- includes optional individual plot/table specifications

### scenario plot specifications

- all optional for each scenario. if not specified, they will not be created. Each can have a `create` entry set to `FALSE` to keep the info specified, but not create the plot. 
- std_ind_figures - boolean, or sequence. If entry is included at all, will assume TRUE if sequences below are specified. Otherwise, need to set it to FALSE. 
  - create - optional to be FALSE. 
  - ann_text - optional string scalar. If not specified, defaults to nothing. 
  - end_year - optional int scalar. If not specified, defaults to defaults end year. 
- std_ind_tables: boolean, optional. 
- shortage_conditions: sequence, optional. If specified, then all the following entries are required. 
  - model: CRSS or MTOM
  - year: int scalar
  - color_var: string scalar. If model is CRSS it can be "mwdIcs" or "WYRelease". If model is MTOM, it must be "WYRelease"
  - subtitle: string scalar
  - segment_locs - float sequence of four points. Specifies the [start_y, end_y, start_x, end_x] for the line drawn to annotate the figure
  - annotation_loc - float sequence of two points. Specifies the [x, y] location for annotation text to be drawn at. 
- pe_scatter - sequence, optional. If specified, then all the following entries are required
  - year: int scalar
  - model: CRSS or MTOM
  - ann_text: string scalar
  - add_threshold_stats: boolean scalar

### examples

```
scenarios:
  - name: Aug 2018 - IG
    folder: "2018/Aug2018_2019,DNF,2007Dems,IG,Most"
    ic:
      powell: 3618.56
      mead: 1089.40
    start_year: 2019
    std_ind_figures: 
      ann_text: Results from the August 2018 full hydrology run of CRSS
      end_year: 2036
    std_ind_tables: TRUE
    shortage_conditions:
      model: CRSS
      year: 2021
      color_var: mwdICS
      subtitle: Results from August 2018 CRSS
      segment_locs: [16.9, 14.5, 1055.0, 1056.4]
      annotation_loc: [2.0, 1075.0]
    pe_scatter:
      year: 2020
      model: CRSS
      ann_text: These are from the Aug 2018 run
      add_threshold_stats: TRUE
  - name: Aug 2018 - NA
    folder: "2018/Aug2018_2019,DNF,2007Dems,NA,Most"
    ic: {powell: 3618.56, mead: 1089.40}
    start_year: 2019
    - std_ind_figures: TRUE
  - name: "June 2019 w/ DCP"
    folder: "`r rw_scen_gen_names('2019/Jun2019_2020,ISM1988_2017,2007Dems,IG_DCP', paste0('Trace', 4:8), 'DCP_Cons')`"
    ic: "dmi/june_2019/MtomToCrss_Monthly.xlsx"
    start_year: 2020
```

## plot_group

- optional
- sequence of sequences if specified
- each entry begins with a plot group name:
  ```
  plot_groups:
    - august_vs_january:
      more stuff...
  ```
- each entry must have specified scenarios
  - scenarios - string sequence. scenario names here must match those specified in the `scenarios` sequence
- plot_colors - optional. Can control plot colors for all plots in plot group. If specified, string sequence with the same length as `plot_group[scenarios]`
- years - optional. Control start and end year for all plots in plot group. If specified, 2 int sequence
- plots - optional. String sequence specifying which plots to create (with all defaults/years/colors specified at the plot_group level).   
- the following optional plot types. If not specified, they default to not being created. 
  - std_comparison - optional, boolean or sequence
    - years - optional, 2 int sequence [start_year, end_year]
  - csd_ann - optional, boolean or sequence
    - years - optional, 2 int sequence [start_year, end_year]
  - heat - optional, sequence
    - scen_names: string sequence the same length as `plot_groups[scenarios]`
    - title: string scalar
    - years: 2 int sequence [start_year, end_year]
    - caption: NULL or string scalar
  - cloud - optional, sequence
    - scen_names: string sequence the same length as `plot_groups[scenarios]`
    - title_append: string scalar
    - years: 2 int sequence [start_year, end_year]
    - caption: NULL or string scalar
    - plot_colors: optional or string sequence. If specified, must be the same length as the `plot_groups[scenarios]`. Defaults to default the `plot_group[plot_colors]`, if specified, otherwise to ggplot color scheme

Examples:
```
plot_groups: 
    - aug2obs:
        scenarios: ["Aug 2018 - IG", "Aug 2018 - NA"]
        std_comparison: TRUE
        csd_ann:
          years: [2018, 2030]
        heat:
          scen_names: ["IG", "NA"]
          title: "Jan 2020 CRSS"
          years: [2019, 2026]
          caption: NULL
        cloud:
          scen_names: ["IG", "NA"]
          plot_colors: ["#F8766D", "#00BFC4"]
          title_append: from August 2018 CRSS
          caption: "This and that"
          years: [1999,2026]
    - aug2june:  
        scenarios: ["Aug 2018 - IG", "June 2019 w/ DCP"]
        scen_names: ["Aug 2018", "June 2019 DCP"]
        plot_colors: ["#F8766D", "#00BFC4"]
        years: [2018, 2036]
        caption: "Every plot gets this"
        plots: [std_comparison, heat]
```
