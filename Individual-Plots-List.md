## Data structure of `ind_plots`

The first value represents the default value if it is not specified.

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