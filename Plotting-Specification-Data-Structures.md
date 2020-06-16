This page includes documentation for how the internal data structure represent the different plot types, plot groups, and scenarios. Unless you are working on the internal code, it is unlikely you will care about this.

The first value represents the default value if it is not specified.

## Data structure of `ui`

Master data structure controlling all plotting.

Currently, this is manually created in R. Will be updating so this is created by processing yaml.

```
ui
    $process_data
        $sys_cond_data: boolean
        $pe_data: boolean
        $csd_data: boolean
        $crss_short_cond_data: boolean
    $folders
        $i_folder: string
        $CRSSDIR: string
        $crss_month: string
        $pdf_name: string
        $extra_label: "" | string
    $defaults
        $ic_dim_number: 5
        $legend_wrap: 20
        $color_label: "Scenario"
        $end_year: 2060
        $start_year: 2019
    $scenarios
        $scens
            $`scenario A`: string (folder path)
            $`scenario B`:
            ...
        $ic_list
            $`scenario A`: c(int, int) | string (path to MTOM elevation input)
            $`scenario B`:
            ...
        $ic_month: c("scenario A" = "19-Dec", "scenario B" = "19-Dec"
    $plot_group (see below)
    $ind_plots (see below)
    $scen_tree (see below)
```

## Data structure of `plot_group`

All entries to the groups are optional, i.e., `simple_5yr` does not have to be specified. The entries to the plot type are required.

```
plot_group
    $`group A`
        $plot_scenarios: c("scen 1", "scen 2")
        $std_comparison
            $create: TRUE
            $years = 2020:2060
        $csd_ann
            $create: TRUE
            $years = 2020:2060
        $cloud
             $create: TRUE
             $scen_names = c("scen 1" = "favorite scenario", "scen 2" = "bad scenario")
             $title_append = "from January 2020 (observed) CRSS"
             $caption = NULL | string
        $heat
             $create: TRUE
             $scen_names = c("scen 1" = "favorite scenario", "scen 2" = "bad scenario")
             $title = "Jan 2020 CRSS"
             $caption = NULL | string
             $years = 2020:2026
        $simple_5yr
            $create: TRUE
            $scen_names: c("scen 1" = "favorite scenario", "scen 2" = "bad scenario")
            $footnote: NA | string
            $years: 2020:2024
```


## Data structure of `ind_plots`

Created so that any plots that create one plot for one scenario can be looped through for any/all scenarios that require that plot.

```
ind_plots
    $std_ind_figures
        $`scenario 1`
            $options
                $ann_text: NULL | string
                $end_year: NULL | 2010
                $legend_wrap: 20 | int
                $color_label: "Scenario" | string
        $`scenario 2`
            ...
    $std_ind_tables
        $`scenario 1`
             $TRUE
    $mead_pe_scatter
        $`scenario 1`
            $year: int
            $model: string
            $ann_text: "scenario 1" | string
            $add_threshold_stats: TRUE | boolean
    $shortage_conditions
        $`scenario A`
            $model: "CRSS" | "MTOM"
            $year: int
            $color_var: "mwdIcs" | "WYRelease" (only "WYRelease" if model == "MTOM") 
            $subtitle: string
            $segment_locs: c(num, num, num, num)
            $annotation_loc: c(num, num, num, num)
       $`scenario B`
       ...
```

## Data structure of `scen_tree`

I think this is created based on the original specification of each scenario in the R code. May be able to remove this from UI.

See the output of 
```
 create_scenario(
      "Jan 2020 - IG ST",
      scen_folders = "2020/Scenario/Jan2020_2020,ISM1988_2018,2007Dems,IG_DCP,Most", 
      ic = c(3608.74, 1090.49), 
      start_year = 2020,
      std_ind_tables = FALSE,
      std_ind_figures = TRUE,
      mead_pe_scatter = list(
        year = 2020,
        # peScatterData should be set to either MTOM or CRSS
        # if relying on combined run, then this is likely MTOM; if using a CRSS only 
        # run, then likely set to CRSS
        model = 'CRSS'
      ),
      
      shortage_conditions = list(
        # string should be either CRSS or MTOM
        model = "CRSS", 
        # year is used in the plot labeling. This is typically the first year
        # of the MTOM run, e.g., 2017 for a January 2017 MTOM run, or the year before
        # the first year of shortage for a CRSS run, i.e., it uses the December elev.
        # at MEad for that year, and the OND release from that year from Powell
        year = 2020,
        color_var = "mwdIcs",
        subtitle = "Results from the August 2018 CRSS run, based on projected December 31, 2018 conditions from the August 2018 24-Month Study.",
        # specify the segment start and stop c(xstart, xend, ystart, yend)
        segment_locs = c(16.9, 14.5, 1055, 1056.4),
        # specify the annotation location: c(x, y)
        annotation_loc = c(2, 1075)
      )
```