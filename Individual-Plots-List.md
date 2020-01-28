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
        
    $shortage_conditions
        $`scenario 1`
            $year: int
            $model: string
```