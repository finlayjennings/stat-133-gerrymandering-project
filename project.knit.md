---
title: Data Analysis and Gerrymandering of California 2024 Election Data
author: Finlay Jennings
format: dashboard
---

<!--
How this Dashboard is Organized

Each part of the project is a page of your dashboard: a line beginning with
a single #.

A dashboard runs its code cells from top to bottom, so the Results page can
only show objects that were created above it. Write the code for each part
in its cell just below this comment, save what you want to show (a plot, a
table, a number) as an object, and then print those objects on the pages.
These cells have `include: false`, so they run but show nothing. The cell
for Part 5 is marked `cache: true` because it is slow: it reruns only when
you change it or the code in the Part 2 cell (that's its `cache.extra`
line). If you change the files it reads, delete the `project_cache/`
folder so that it reruns.

How you lay out each page is up to you, using the rows, columns, cards, and
value boxes from the Dashboards lecture.

Each page with code ends with a line like `page-code part-2` in double
curly braces. It adds a Code button to the right end of the navbar: while
that page is showing, the button opens a window with the code from the
cell labeled `part-2`, so you can show it when you're asked how you
computed a result. Keep this line at the bottom of each page. If you
split a part's code across several cells, list all of their labels on it,
e.g. `page-code part-2 part-2b`. The button comes from the `_extensions/`
folder; leave that folder in your repo.

The Data Cleaning page shows all of this with a toy example from the
built-in `mpg` data set: its code is in the `part-2` cell, its plot is
printed on the page, and the Code button shows its code. Delete the
example once you've seen how it works.

Put every data file you download in `data/` (shapefiles in
`data/shapefiles/`), and save any cleaned data you write in `data/clean/`.
The `.gitignore` file keeps git from committing the downloads, which are
too large for GitHub, but commits `data/clean/`. A data file saved anywhere
else would be committed.

Commit and push project.qmd, project.html (your dashboard), the
project_files/ folder, the _extensions/ folder, and data/clean/.
-->














# Results

My results comparing the actual 2024 congressional results with the proposed results from the AB 604 data show that Democrats would have gained 3 more congressional seats if the AB 604 map was used, so 46 total instead of the actual number, 43. It also shows that the efficiency gap was larger, so there were more wasted votes (because Republicans were less represented). The mean-median score was also higher with the proposed map, so the means are higher than the medians on average, meaning a more partisan skew. Something to note is that we must assume is that all of the voters are distributed evenly throughout each precinct, becuase of the area-interpolation method. So, these results may differ from an actual election under the proposed map.

### Column

::: {.cell title='Comparison Table'}
::: {.cell-output-display}

```{=html}
<div id="yxyiwsxhyc" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>#yxyiwsxhyc table {
  font-family: system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#yxyiwsxhyc thead, #yxyiwsxhyc tbody, #yxyiwsxhyc tfoot, #yxyiwsxhyc tr, #yxyiwsxhyc td, #yxyiwsxhyc th {
  border-style: none;
}

#yxyiwsxhyc p {
  margin: 0;
  padding: 0;
}

#yxyiwsxhyc .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#yxyiwsxhyc .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#yxyiwsxhyc .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#yxyiwsxhyc .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#yxyiwsxhyc .gt_heading {
  background-color: #FFFFFF;
  text-align: center;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#yxyiwsxhyc .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#yxyiwsxhyc .gt_col_headings {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#yxyiwsxhyc .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#yxyiwsxhyc .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#yxyiwsxhyc .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#yxyiwsxhyc .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#yxyiwsxhyc .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#yxyiwsxhyc .gt_spanner_row {
  border-bottom-style: hidden;
}

#yxyiwsxhyc .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#yxyiwsxhyc .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}

#yxyiwsxhyc .gt_from_md > :first-child {
  margin-top: 0;
}

#yxyiwsxhyc .gt_from_md > :last-child {
  margin-bottom: 0;
}

#yxyiwsxhyc .gt_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#yxyiwsxhyc .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}

#yxyiwsxhyc .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#yxyiwsxhyc .gt_row_group_first td {
  border-top-width: 2px;
}

#yxyiwsxhyc .gt_row_group_first th {
  border-top-width: 2px;
}

#yxyiwsxhyc .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#yxyiwsxhyc .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#yxyiwsxhyc .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#yxyiwsxhyc .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#yxyiwsxhyc .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#yxyiwsxhyc .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#yxyiwsxhyc .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#yxyiwsxhyc .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}

#yxyiwsxhyc .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#yxyiwsxhyc .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#yxyiwsxhyc .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#yxyiwsxhyc .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#yxyiwsxhyc .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#yxyiwsxhyc .gt_left {
  text-align: left;
}

#yxyiwsxhyc .gt_center {
  text-align: center;
}

#yxyiwsxhyc .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#yxyiwsxhyc .gt_font_normal {
  font-weight: normal;
}

#yxyiwsxhyc .gt_font_bold {
  font-weight: bold;
}

#yxyiwsxhyc .gt_font_italic {
  font-style: italic;
}

#yxyiwsxhyc .gt_super {
  font-size: 65%;
}

#yxyiwsxhyc .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#yxyiwsxhyc .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#yxyiwsxhyc .gt_indent_1 {
  text-indent: 5px;
}

#yxyiwsxhyc .gt_indent_2 {
  text-indent: 10px;
}

#yxyiwsxhyc .gt_indent_3 {
  text-indent: 15px;
}

#yxyiwsxhyc .gt_indent_4 {
  text-indent: 20px;
}

#yxyiwsxhyc .gt_indent_5 {
  text-indent: 25px;
}

#yxyiwsxhyc .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#yxyiwsxhyc div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_heading">
      <td colspan="5" class="gt_heading gt_title gt_font_normal gt_bottom_border" style>2024 Election Comparison</td>
    </tr>
    
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" scope="col" id="map">Map</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="democratic_seats">Democratic Seats</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="republican_seats">Republican Seats</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="mean_median_score">Mean-Median</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="efficiency_gap">Efficiency Gap</th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="map" class="gt_row gt_left">Original 2024 Map</td>
<td headers="democratic_seats" class="gt_row gt_right">43</td>
<td headers="republican_seats" class="gt_row gt_right">9</td>
<td headers="mean_median_score" class="gt_row gt_right">−0.019</td>
<td headers="efficiency_gap" class="gt_row gt_right">0.127</td></tr>
    <tr><td headers="map" class="gt_row gt_left">AB 604 Map</td>
<td headers="democratic_seats" class="gt_row gt_right">46</td>
<td headers="republican_seats" class="gt_row gt_right">6</td>
<td headers="mean_median_score" class="gt_row gt_right">0.028</td>
<td headers="efficiency_gap" class="gt_row gt_right">0.178</td></tr>
  </tbody>
  
</table>
</div>
```

:::
:::




::: {.cell title='AB 604 Results'}
::: {.cell-output-display}
![](project_files/figure-html/unnamed-chunk-2-1.png){width=768}
:::
:::


### Column


::: {.cell title='Congressional Results'}
::: {.cell-output-display}
![](project_files/figure-html/unnamed-chunk-3-1.png){width=768}
:::
:::


{{< page-code part-6 >}}

# About the Data {scrolling="true"}

Prop 50 redrew congressional voting districts in California, using the AB 604 map. This map was drawn by Paul Mitchell, who heads a private firm that was hired by Democrats for the purpose of redrawing congressional districts. Historically, California used census data to redraw the congressional district lines, drawn by the independent California Citizens Redistricting Commission to reduce partisan bias. The California Secretary of State office provides resources about voting information, election results, and more. They use data from the Statewide Database, which has population data about all of the counties in California - it contains geographical data, SV and SR precincts, counties, etc.. It uses SR precincts to analyze election results and pinpoint where redistricting needs to happen. Census blocks are the smallest of geographical area, and many of them can be nested within a precinct. Precincts are nested within counties, and congressional districts can span and cut counties. Some SV precincts are duplicates of others, representing a different data group but still within the same precinct (as in, if someone voted that resides in another state). Limitations mentioned are that some of the precincts are masked for privacy, and one of the counties (Madera) does not match the actual number of votes. The SWDB creates SR precincts by consolidating geographic registration and voting precincts, whereas officials count votes by SV precinct. The database then associates the votes with the SR precincts. So, there may be some discrepencies in the geographical data. 

# Data Cleaning

To see what I needed to do with my data to clean it, I first looked at the length and width of the dataset, which was 25,245 rows and 76 columns. I then looked at the column types, and if there were any missing values, of which it said there was none. I also looked to see if there were any duplicate rows. I also looked to see how many distinct values were in each column and it looked accurate. I then took a summary of all the data and made sure it looked normal, with no outliers. One limitation is the inaccuracy of the county Madera, which may have incomplete results. However, instead of omitting it from my data entirely, I will just make a note of it in my findings. Finally, I removed all the columns that had no values in any of the rows (i.e. all zeros, NA, or ***). The final data frame has 56 columns and 25,245 rows. Another limitation was that district 37 had NPP instead of REP for their party 2, so I had to account for this in my calculations. Some rows also had two DEMs or two REPs, or the two were switched.

{{< page-code part-2 >}}

# Exploratory Analysis

### Column

Question 1: Do your precinct totals agree with the official district totals?
No, not all of them. Only 3 values matched exactly, where there were 96 districts that did not match. The largest discrepency was 526 votes. These discrepancies may be from precinct records with unavailable congressional vote counts (***) or other differences in how the datasets were compiled. Generally, they are similar but not exactly the same.


::: {.cell title='Do my precinct totals agree with the official district totals?'}
::: {.cell-output .cell-output-stdout}

```
# A tibble: 100 × 5
    CDDIST party official_votes precinct_votes difference
     <dbl> <chr>          <dbl>          <dbl>      <dbl>
  1      1 DEM           110636         110615        -21
  2      1 REP           208592         208536        -56
  3      2 DEM           272883         272703       -180
  4      2 REP           106734         106612       -122
  5      3 DEM           188067         188020        -47
  6      3 REP           234246         234094       -152
  7      4 DEM           227730         227586       -144
  8      4 REP           114950         114854        -96
  9      5 DEM           140919         140896        -23
 10      5 REP           227643         227591        -52
 11      6 DEM           165408         165403         -5
 12      6 REP           121664         121646        -18
 13      7 DEM           197429         197413        -16
 14      7 REP            98341          98328        -13
 15      8 DEM           201962         201851       -111
 16      8 REP            71068          70982        -86
 17      9 DEM           130183         130139        -44
 18      9 REP           121174         121119        -55
 19     10 DEM           242325         242122       -203
 20     10 REP           122219         122039       -180
 21     11 DEM           274796         274795         -1
 22     11 REP            64315          64315          0
 23     12 DEM           283025         283008        -17
 24     13 DEM           105554         105265       -289
 25     13 REP           105367         104841       -526
 26     14 DEM           187263         187205        -58
 27     14 REP            89125          89081        -44
 28     15 DEM           211648         211628        -20
 29     15 REP            77896          77883        -13
 30     16 DEM           308476         308400        -76
 31     17 DEM           172462         172444        -18
 32     17 REP            82415          82411         -4
 33     18 DEM           147674         147638        -36
 34     18 REP            80832          80790        -42
 35     19 DEM           252458         252379        -79
 36     19 REP           111862         111830        -32
 37     20 REP           288788         288627       -161
 38     21 DEM           102798         102764        -34
 39     21 REP            92733          92650        -83
 40     22 DEM            78023          77983        -40
 41     22 REP            89484          89322       -162
 42     23 DEM           105563         105329       -234
 43     23 REP           159286         158825       -461
 44     24 DEM           214724         214523       -201
 45     24 REP           127755         127602       -153
 46     25 DEM           137837         137683       -154
 47     25 REP           107194         107034       -160
 48     26 DEM           187393         187170       -223
 49     26 REP           146913         146669       -244
 50     27 DEM           154040         153989        -51
 51     27 REP           146050         145960        -90
 52     28 DEM           204489         204445        -44
 53     28 REP           110455         110382        -73
 54     29 DEM           146312         146305         -7
 55     29 REP            63374          63364        -10
 56     30 DEM           213100         213083        -17
 57     30 REP            98559          98540        -19
 58     31 DEM           148095         148021        -74
 59     31 REP            99856          99800        -56
 60     32 DEM           212934         212929         -5
 61     32 REP           108711         108707         -4
 62     33 DEM           137197         137098        -99
 63     33 REP            96078          95967       -111
 64     34 DEM           189414         189410         -4
 65     35 DEM           136413         136340        -73
 66     35 REP            97142          97088        -54
 67     36 DEM           246002         246000         -2
 68     36 REP           111985         111985          0
 69     37 DEM           160364         160364          0
 70     37 NPP            44450          44450          0
 71     38 DEM           165110         165096        -14
 72     38 REP           110818         110810         -8
 73     39 DEM           130191         130164        -27
 74     39 REP            99469          99446        -23
 75     40 DEM           171637         171577        -60
 76     40 REP           211998         211870       -128
 77     41 DEM           171229         171170        -59
 78     41 REP           183216         183091       -125
 79     42 DEM           159153         159148         -5
 80     42 REP            74410          74405         -5
 81     43 DEM           160080         160045        -35
 82     43 REP            53152          53132        -20
 83     44 DEM           164765         164751        -14
 84     44 REP            66087          66079         -8
 85     45 DEM           158264         158238        -26
 86     45 REP           157611         157582        -29
 87     46 DEM           134013         133979        -34
 88     46 REP            77279          77236        -43
 89     47 DEM           181721         181701        -20
 90     47 REP           171554         171505        -49
 91     48 DEM           146665         146601        -64
 92     48 REP           213625         213452       -173
 93     49 DEM           197397         197342        -55
 94     49 REP           180950         180894        -56
 95     50 DEM           231836         231765        -71
 96     50 REP           128859         128797        -62
 97     51 DEM           198835         198782        -53
 98     51 REP           128749         128720        -29
 99     52 DEM           172217         172208         -9
100     52 REP            87501          87492         -9
```


:::

::: {.cell-output-display}

```{=html}
<div id="ordxvdhkuq" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>#ordxvdhkuq table {
  font-family: system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#ordxvdhkuq thead, #ordxvdhkuq tbody, #ordxvdhkuq tfoot, #ordxvdhkuq tr, #ordxvdhkuq td, #ordxvdhkuq th {
  border-style: none;
}

#ordxvdhkuq p {
  margin: 0;
  padding: 0;
}

#ordxvdhkuq .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#ordxvdhkuq .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#ordxvdhkuq .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#ordxvdhkuq .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#ordxvdhkuq .gt_heading {
  background-color: #FFFFFF;
  text-align: center;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#ordxvdhkuq .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#ordxvdhkuq .gt_col_headings {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#ordxvdhkuq .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#ordxvdhkuq .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#ordxvdhkuq .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#ordxvdhkuq .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#ordxvdhkuq .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#ordxvdhkuq .gt_spanner_row {
  border-bottom-style: hidden;
}

#ordxvdhkuq .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#ordxvdhkuq .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}

#ordxvdhkuq .gt_from_md > :first-child {
  margin-top: 0;
}

#ordxvdhkuq .gt_from_md > :last-child {
  margin-bottom: 0;
}

#ordxvdhkuq .gt_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#ordxvdhkuq .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}

#ordxvdhkuq .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#ordxvdhkuq .gt_row_group_first td {
  border-top-width: 2px;
}

#ordxvdhkuq .gt_row_group_first th {
  border-top-width: 2px;
}

#ordxvdhkuq .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#ordxvdhkuq .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#ordxvdhkuq .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#ordxvdhkuq .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#ordxvdhkuq .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#ordxvdhkuq .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#ordxvdhkuq .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#ordxvdhkuq .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}

#ordxvdhkuq .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#ordxvdhkuq .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#ordxvdhkuq .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#ordxvdhkuq .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#ordxvdhkuq .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#ordxvdhkuq .gt_left {
  text-align: left;
}

#ordxvdhkuq .gt_center {
  text-align: center;
}

#ordxvdhkuq .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#ordxvdhkuq .gt_font_normal {
  font-weight: normal;
}

#ordxvdhkuq .gt_font_bold {
  font-weight: bold;
}

#ordxvdhkuq .gt_font_italic {
  font-style: italic;
}

#ordxvdhkuq .gt_super {
  font-size: 65%;
}

#ordxvdhkuq .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#ordxvdhkuq .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#ordxvdhkuq .gt_indent_1 {
  text-indent: 5px;
}

#ordxvdhkuq .gt_indent_2 {
  text-indent: 10px;
}

#ordxvdhkuq .gt_indent_3 {
  text-indent: 15px;
}

#ordxvdhkuq .gt_indent_4 {
  text-indent: 20px;
}

#ordxvdhkuq .gt_indent_5 {
  text-indent: 25px;
}

#ordxvdhkuq .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#ordxvdhkuq div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="CDDIST">CDDIST</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" scope="col" id="party">party</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="official_votes">official_votes</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="precinct_votes">precinct_votes</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="difference">difference</th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="CDDIST" class="gt_row gt_right">1</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">110636</td>
<td headers="precinct_votes" class="gt_row gt_right">110615</td>
<td headers="difference" class="gt_row gt_right">-21</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">1</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">208592</td>
<td headers="precinct_votes" class="gt_row gt_right">208536</td>
<td headers="difference" class="gt_row gt_right">-56</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">2</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">272883</td>
<td headers="precinct_votes" class="gt_row gt_right">272703</td>
<td headers="difference" class="gt_row gt_right">-180</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">2</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">106734</td>
<td headers="precinct_votes" class="gt_row gt_right">106612</td>
<td headers="difference" class="gt_row gt_right">-122</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">3</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">188067</td>
<td headers="precinct_votes" class="gt_row gt_right">188020</td>
<td headers="difference" class="gt_row gt_right">-47</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">3</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">234246</td>
<td headers="precinct_votes" class="gt_row gt_right">234094</td>
<td headers="difference" class="gt_row gt_right">-152</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">4</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">227730</td>
<td headers="precinct_votes" class="gt_row gt_right">227586</td>
<td headers="difference" class="gt_row gt_right">-144</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">4</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">114950</td>
<td headers="precinct_votes" class="gt_row gt_right">114854</td>
<td headers="difference" class="gt_row gt_right">-96</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">5</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">140919</td>
<td headers="precinct_votes" class="gt_row gt_right">140896</td>
<td headers="difference" class="gt_row gt_right">-23</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">5</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">227643</td>
<td headers="precinct_votes" class="gt_row gt_right">227591</td>
<td headers="difference" class="gt_row gt_right">-52</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">6</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">165408</td>
<td headers="precinct_votes" class="gt_row gt_right">165403</td>
<td headers="difference" class="gt_row gt_right">-5</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">6</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">121664</td>
<td headers="precinct_votes" class="gt_row gt_right">121646</td>
<td headers="difference" class="gt_row gt_right">-18</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">7</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">197429</td>
<td headers="precinct_votes" class="gt_row gt_right">197413</td>
<td headers="difference" class="gt_row gt_right">-16</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">7</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">98341</td>
<td headers="precinct_votes" class="gt_row gt_right">98328</td>
<td headers="difference" class="gt_row gt_right">-13</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">8</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">201962</td>
<td headers="precinct_votes" class="gt_row gt_right">201851</td>
<td headers="difference" class="gt_row gt_right">-111</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">8</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">71068</td>
<td headers="precinct_votes" class="gt_row gt_right">70982</td>
<td headers="difference" class="gt_row gt_right">-86</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">9</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">130183</td>
<td headers="precinct_votes" class="gt_row gt_right">130139</td>
<td headers="difference" class="gt_row gt_right">-44</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">9</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">121174</td>
<td headers="precinct_votes" class="gt_row gt_right">121119</td>
<td headers="difference" class="gt_row gt_right">-55</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">10</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">242325</td>
<td headers="precinct_votes" class="gt_row gt_right">242122</td>
<td headers="difference" class="gt_row gt_right">-203</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">10</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">122219</td>
<td headers="precinct_votes" class="gt_row gt_right">122039</td>
<td headers="difference" class="gt_row gt_right">-180</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">11</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">274796</td>
<td headers="precinct_votes" class="gt_row gt_right">274795</td>
<td headers="difference" class="gt_row gt_right">-1</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">11</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">64315</td>
<td headers="precinct_votes" class="gt_row gt_right">64315</td>
<td headers="difference" class="gt_row gt_right">0</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">12</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">283025</td>
<td headers="precinct_votes" class="gt_row gt_right">283008</td>
<td headers="difference" class="gt_row gt_right">-17</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">13</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">105554</td>
<td headers="precinct_votes" class="gt_row gt_right">105265</td>
<td headers="difference" class="gt_row gt_right">-289</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">13</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">105367</td>
<td headers="precinct_votes" class="gt_row gt_right">104841</td>
<td headers="difference" class="gt_row gt_right">-526</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">14</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">187263</td>
<td headers="precinct_votes" class="gt_row gt_right">187205</td>
<td headers="difference" class="gt_row gt_right">-58</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">14</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">89125</td>
<td headers="precinct_votes" class="gt_row gt_right">89081</td>
<td headers="difference" class="gt_row gt_right">-44</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">15</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">211648</td>
<td headers="precinct_votes" class="gt_row gt_right">211628</td>
<td headers="difference" class="gt_row gt_right">-20</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">15</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">77896</td>
<td headers="precinct_votes" class="gt_row gt_right">77883</td>
<td headers="difference" class="gt_row gt_right">-13</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">16</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">308476</td>
<td headers="precinct_votes" class="gt_row gt_right">308400</td>
<td headers="difference" class="gt_row gt_right">-76</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">17</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">172462</td>
<td headers="precinct_votes" class="gt_row gt_right">172444</td>
<td headers="difference" class="gt_row gt_right">-18</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">17</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">82415</td>
<td headers="precinct_votes" class="gt_row gt_right">82411</td>
<td headers="difference" class="gt_row gt_right">-4</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">18</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">147674</td>
<td headers="precinct_votes" class="gt_row gt_right">147638</td>
<td headers="difference" class="gt_row gt_right">-36</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">18</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">80832</td>
<td headers="precinct_votes" class="gt_row gt_right">80790</td>
<td headers="difference" class="gt_row gt_right">-42</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">19</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">252458</td>
<td headers="precinct_votes" class="gt_row gt_right">252379</td>
<td headers="difference" class="gt_row gt_right">-79</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">19</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">111862</td>
<td headers="precinct_votes" class="gt_row gt_right">111830</td>
<td headers="difference" class="gt_row gt_right">-32</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">20</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">288788</td>
<td headers="precinct_votes" class="gt_row gt_right">288627</td>
<td headers="difference" class="gt_row gt_right">-161</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">21</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">102798</td>
<td headers="precinct_votes" class="gt_row gt_right">102764</td>
<td headers="difference" class="gt_row gt_right">-34</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">21</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">92733</td>
<td headers="precinct_votes" class="gt_row gt_right">92650</td>
<td headers="difference" class="gt_row gt_right">-83</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">22</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">78023</td>
<td headers="precinct_votes" class="gt_row gt_right">77983</td>
<td headers="difference" class="gt_row gt_right">-40</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">22</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">89484</td>
<td headers="precinct_votes" class="gt_row gt_right">89322</td>
<td headers="difference" class="gt_row gt_right">-162</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">23</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">105563</td>
<td headers="precinct_votes" class="gt_row gt_right">105329</td>
<td headers="difference" class="gt_row gt_right">-234</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">23</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">159286</td>
<td headers="precinct_votes" class="gt_row gt_right">158825</td>
<td headers="difference" class="gt_row gt_right">-461</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">24</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">214724</td>
<td headers="precinct_votes" class="gt_row gt_right">214523</td>
<td headers="difference" class="gt_row gt_right">-201</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">24</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">127755</td>
<td headers="precinct_votes" class="gt_row gt_right">127602</td>
<td headers="difference" class="gt_row gt_right">-153</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">25</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">137837</td>
<td headers="precinct_votes" class="gt_row gt_right">137683</td>
<td headers="difference" class="gt_row gt_right">-154</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">25</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">107194</td>
<td headers="precinct_votes" class="gt_row gt_right">107034</td>
<td headers="difference" class="gt_row gt_right">-160</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">26</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">187393</td>
<td headers="precinct_votes" class="gt_row gt_right">187170</td>
<td headers="difference" class="gt_row gt_right">-223</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">26</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">146913</td>
<td headers="precinct_votes" class="gt_row gt_right">146669</td>
<td headers="difference" class="gt_row gt_right">-244</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">27</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">154040</td>
<td headers="precinct_votes" class="gt_row gt_right">153989</td>
<td headers="difference" class="gt_row gt_right">-51</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">27</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">146050</td>
<td headers="precinct_votes" class="gt_row gt_right">145960</td>
<td headers="difference" class="gt_row gt_right">-90</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">28</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">204489</td>
<td headers="precinct_votes" class="gt_row gt_right">204445</td>
<td headers="difference" class="gt_row gt_right">-44</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">28</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">110455</td>
<td headers="precinct_votes" class="gt_row gt_right">110382</td>
<td headers="difference" class="gt_row gt_right">-73</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">29</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">146312</td>
<td headers="precinct_votes" class="gt_row gt_right">146305</td>
<td headers="difference" class="gt_row gt_right">-7</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">29</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">63374</td>
<td headers="precinct_votes" class="gt_row gt_right">63364</td>
<td headers="difference" class="gt_row gt_right">-10</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">30</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">213100</td>
<td headers="precinct_votes" class="gt_row gt_right">213083</td>
<td headers="difference" class="gt_row gt_right">-17</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">30</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">98559</td>
<td headers="precinct_votes" class="gt_row gt_right">98540</td>
<td headers="difference" class="gt_row gt_right">-19</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">31</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">148095</td>
<td headers="precinct_votes" class="gt_row gt_right">148021</td>
<td headers="difference" class="gt_row gt_right">-74</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">31</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">99856</td>
<td headers="precinct_votes" class="gt_row gt_right">99800</td>
<td headers="difference" class="gt_row gt_right">-56</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">32</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">212934</td>
<td headers="precinct_votes" class="gt_row gt_right">212929</td>
<td headers="difference" class="gt_row gt_right">-5</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">32</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">108711</td>
<td headers="precinct_votes" class="gt_row gt_right">108707</td>
<td headers="difference" class="gt_row gt_right">-4</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">33</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">137197</td>
<td headers="precinct_votes" class="gt_row gt_right">137098</td>
<td headers="difference" class="gt_row gt_right">-99</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">33</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">96078</td>
<td headers="precinct_votes" class="gt_row gt_right">95967</td>
<td headers="difference" class="gt_row gt_right">-111</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">34</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">189414</td>
<td headers="precinct_votes" class="gt_row gt_right">189410</td>
<td headers="difference" class="gt_row gt_right">-4</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">35</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">136413</td>
<td headers="precinct_votes" class="gt_row gt_right">136340</td>
<td headers="difference" class="gt_row gt_right">-73</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">35</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">97142</td>
<td headers="precinct_votes" class="gt_row gt_right">97088</td>
<td headers="difference" class="gt_row gt_right">-54</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">36</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">246002</td>
<td headers="precinct_votes" class="gt_row gt_right">246000</td>
<td headers="difference" class="gt_row gt_right">-2</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">36</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">111985</td>
<td headers="precinct_votes" class="gt_row gt_right">111985</td>
<td headers="difference" class="gt_row gt_right">0</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">37</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">160364</td>
<td headers="precinct_votes" class="gt_row gt_right">160364</td>
<td headers="difference" class="gt_row gt_right">0</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">37</td>
<td headers="party" class="gt_row gt_left">NPP</td>
<td headers="official_votes" class="gt_row gt_right">44450</td>
<td headers="precinct_votes" class="gt_row gt_right">44450</td>
<td headers="difference" class="gt_row gt_right">0</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">38</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">165110</td>
<td headers="precinct_votes" class="gt_row gt_right">165096</td>
<td headers="difference" class="gt_row gt_right">-14</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">38</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">110818</td>
<td headers="precinct_votes" class="gt_row gt_right">110810</td>
<td headers="difference" class="gt_row gt_right">-8</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">39</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">130191</td>
<td headers="precinct_votes" class="gt_row gt_right">130164</td>
<td headers="difference" class="gt_row gt_right">-27</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">39</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">99469</td>
<td headers="precinct_votes" class="gt_row gt_right">99446</td>
<td headers="difference" class="gt_row gt_right">-23</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">40</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">171637</td>
<td headers="precinct_votes" class="gt_row gt_right">171577</td>
<td headers="difference" class="gt_row gt_right">-60</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">40</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">211998</td>
<td headers="precinct_votes" class="gt_row gt_right">211870</td>
<td headers="difference" class="gt_row gt_right">-128</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">41</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">171229</td>
<td headers="precinct_votes" class="gt_row gt_right">171170</td>
<td headers="difference" class="gt_row gt_right">-59</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">41</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">183216</td>
<td headers="precinct_votes" class="gt_row gt_right">183091</td>
<td headers="difference" class="gt_row gt_right">-125</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">42</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">159153</td>
<td headers="precinct_votes" class="gt_row gt_right">159148</td>
<td headers="difference" class="gt_row gt_right">-5</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">42</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">74410</td>
<td headers="precinct_votes" class="gt_row gt_right">74405</td>
<td headers="difference" class="gt_row gt_right">-5</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">43</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">160080</td>
<td headers="precinct_votes" class="gt_row gt_right">160045</td>
<td headers="difference" class="gt_row gt_right">-35</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">43</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">53152</td>
<td headers="precinct_votes" class="gt_row gt_right">53132</td>
<td headers="difference" class="gt_row gt_right">-20</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">44</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">164765</td>
<td headers="precinct_votes" class="gt_row gt_right">164751</td>
<td headers="difference" class="gt_row gt_right">-14</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">44</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">66087</td>
<td headers="precinct_votes" class="gt_row gt_right">66079</td>
<td headers="difference" class="gt_row gt_right">-8</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">45</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">158264</td>
<td headers="precinct_votes" class="gt_row gt_right">158238</td>
<td headers="difference" class="gt_row gt_right">-26</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">45</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">157611</td>
<td headers="precinct_votes" class="gt_row gt_right">157582</td>
<td headers="difference" class="gt_row gt_right">-29</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">46</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">134013</td>
<td headers="precinct_votes" class="gt_row gt_right">133979</td>
<td headers="difference" class="gt_row gt_right">-34</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">46</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">77279</td>
<td headers="precinct_votes" class="gt_row gt_right">77236</td>
<td headers="difference" class="gt_row gt_right">-43</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">47</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">181721</td>
<td headers="precinct_votes" class="gt_row gt_right">181701</td>
<td headers="difference" class="gt_row gt_right">-20</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">47</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">171554</td>
<td headers="precinct_votes" class="gt_row gt_right">171505</td>
<td headers="difference" class="gt_row gt_right">-49</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">48</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">146665</td>
<td headers="precinct_votes" class="gt_row gt_right">146601</td>
<td headers="difference" class="gt_row gt_right">-64</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">48</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">213625</td>
<td headers="precinct_votes" class="gt_row gt_right">213452</td>
<td headers="difference" class="gt_row gt_right">-173</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">49</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">197397</td>
<td headers="precinct_votes" class="gt_row gt_right">197342</td>
<td headers="difference" class="gt_row gt_right">-55</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">49</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">180950</td>
<td headers="precinct_votes" class="gt_row gt_right">180894</td>
<td headers="difference" class="gt_row gt_right">-56</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">50</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">231836</td>
<td headers="precinct_votes" class="gt_row gt_right">231765</td>
<td headers="difference" class="gt_row gt_right">-71</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">50</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">128859</td>
<td headers="precinct_votes" class="gt_row gt_right">128797</td>
<td headers="difference" class="gt_row gt_right">-62</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">51</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">198835</td>
<td headers="precinct_votes" class="gt_row gt_right">198782</td>
<td headers="difference" class="gt_row gt_right">-53</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">51</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">128749</td>
<td headers="precinct_votes" class="gt_row gt_right">128720</td>
<td headers="difference" class="gt_row gt_right">-29</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">52</td>
<td headers="party" class="gt_row gt_left">DEM</td>
<td headers="official_votes" class="gt_row gt_right">172217</td>
<td headers="precinct_votes" class="gt_row gt_right">172208</td>
<td headers="difference" class="gt_row gt_right">-9</td></tr>
    <tr><td headers="CDDIST" class="gt_row gt_right">52</td>
<td headers="party" class="gt_row gt_left">REP</td>
<td headers="official_votes" class="gt_row gt_right">87501</td>
<td headers="precinct_votes" class="gt_row gt_right">87492</td>
<td headers="difference" class="gt_row gt_right">-9</td></tr>
  </tbody>
  
</table>
</div>
```

:::
:::



### Column


Question 2: Which congressional districts had the closest races?
I printed the ten districts with the smallest margins. The smallest margin was district 13, with a difference of 187 votes. There is a steep ramp up, shown by the plot, where the tenth closest race was won by 30,643 votes.


::: {.cell title='Which congressional districts had the closest races?'}
::: {.cell-output-display}
![](project_files/figure-html/unnamed-chunk-5-1.png){width=768}
:::
:::


### Column

Question 3: How many congressional seats did each party win in 2024?
In 2024, Democrats gained 43 seats and Republicans had 9, with Democrats holding the majority seats by 34 seats.


::: {.cell title='How many congressional seats did each party win in 2024?'}
::: {.cell-output-display}
![](project_files/figure-html/unnamed-chunk-6-1.png){width=768}
:::
:::


{{< page-code part-3 >}}

# Partisan Advantage

These histograms and tables help show whether Democratic support was spread relatively evenly across districts or concentrated in certain districts. Districts with higher Democratic vote shares were more favorable to Democratic candidates, while districts with lower shares were more favorable to Republican candidates. The first table shows the congressional seats, separated by party: the Democrats had 43 and the Republicans had 9. The mean-median score was negative and small, so this means on average the medians are higher than the means by a small amount. The next histogram shows the Democratic vote share across all districts, with a mainly normal distribution and a peak at a approximately 0.6. 

### Column


::: {.cell}
::: {.cell-output-display}

```{=html}
<div id="ieooskeqvg" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>#ieooskeqvg table {
  font-family: system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#ieooskeqvg thead, #ieooskeqvg tbody, #ieooskeqvg tfoot, #ieooskeqvg tr, #ieooskeqvg td, #ieooskeqvg th {
  border-style: none;
}

#ieooskeqvg p {
  margin: 0;
  padding: 0;
}

#ieooskeqvg .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#ieooskeqvg .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#ieooskeqvg .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#ieooskeqvg .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#ieooskeqvg .gt_heading {
  background-color: #FFFFFF;
  text-align: center;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#ieooskeqvg .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#ieooskeqvg .gt_col_headings {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#ieooskeqvg .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#ieooskeqvg .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#ieooskeqvg .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#ieooskeqvg .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#ieooskeqvg .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#ieooskeqvg .gt_spanner_row {
  border-bottom-style: hidden;
}

#ieooskeqvg .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#ieooskeqvg .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}

#ieooskeqvg .gt_from_md > :first-child {
  margin-top: 0;
}

#ieooskeqvg .gt_from_md > :last-child {
  margin-bottom: 0;
}

#ieooskeqvg .gt_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#ieooskeqvg .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}

#ieooskeqvg .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#ieooskeqvg .gt_row_group_first td {
  border-top-width: 2px;
}

#ieooskeqvg .gt_row_group_first th {
  border-top-width: 2px;
}

#ieooskeqvg .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#ieooskeqvg .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#ieooskeqvg .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#ieooskeqvg .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#ieooskeqvg .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#ieooskeqvg .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#ieooskeqvg .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#ieooskeqvg .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}

#ieooskeqvg .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#ieooskeqvg .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#ieooskeqvg .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#ieooskeqvg .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#ieooskeqvg .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#ieooskeqvg .gt_left {
  text-align: left;
}

#ieooskeqvg .gt_center {
  text-align: center;
}

#ieooskeqvg .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#ieooskeqvg .gt_font_normal {
  font-weight: normal;
}

#ieooskeqvg .gt_font_bold {
  font-weight: bold;
}

#ieooskeqvg .gt_font_italic {
  font-style: italic;
}

#ieooskeqvg .gt_super {
  font-size: 65%;
}

#ieooskeqvg .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#ieooskeqvg .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#ieooskeqvg .gt_indent_1 {
  text-indent: 5px;
}

#ieooskeqvg .gt_indent_2 {
  text-indent: 10px;
}

#ieooskeqvg .gt_indent_3 {
  text-indent: 15px;
}

#ieooskeqvg .gt_indent_4 {
  text-indent: 20px;
}

#ieooskeqvg .gt_indent_5 {
  text-indent: 25px;
}

#ieooskeqvg .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#ieooskeqvg div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" scope="col" id="statistic">statistic</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" scope="col" id="value">value</th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="statistic" class="gt_row gt_left">Mean-Median Score</td>
<td headers="value" class="gt_row gt_center">-0.01532899</td></tr>
    <tr><td headers="statistic" class="gt_row gt_left">Efficiency Gap</td>
<td headers="value" class="gt_row gt_center">0.1041072</td></tr>
  </tbody>
  
</table>
</div>
```

:::
:::



::: {.cell}
::: {.cell-output-display}

```{=html}
<div id="vttvkvnwkr" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>#vttvkvnwkr table {
  font-family: system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#vttvkvnwkr thead, #vttvkvnwkr tbody, #vttvkvnwkr tfoot, #vttvkvnwkr tr, #vttvkvnwkr td, #vttvkvnwkr th {
  border-style: none;
}

#vttvkvnwkr p {
  margin: 0;
  padding: 0;
}

#vttvkvnwkr .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#vttvkvnwkr .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#vttvkvnwkr .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#vttvkvnwkr .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#vttvkvnwkr .gt_heading {
  background-color: #FFFFFF;
  text-align: center;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#vttvkvnwkr .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#vttvkvnwkr .gt_col_headings {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#vttvkvnwkr .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#vttvkvnwkr .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#vttvkvnwkr .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#vttvkvnwkr .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#vttvkvnwkr .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#vttvkvnwkr .gt_spanner_row {
  border-bottom-style: hidden;
}

#vttvkvnwkr .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#vttvkvnwkr .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}

#vttvkvnwkr .gt_from_md > :first-child {
  margin-top: 0;
}

#vttvkvnwkr .gt_from_md > :last-child {
  margin-bottom: 0;
}

#vttvkvnwkr .gt_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#vttvkvnwkr .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}

#vttvkvnwkr .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#vttvkvnwkr .gt_row_group_first td {
  border-top-width: 2px;
}

#vttvkvnwkr .gt_row_group_first th {
  border-top-width: 2px;
}

#vttvkvnwkr .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#vttvkvnwkr .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#vttvkvnwkr .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#vttvkvnwkr .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#vttvkvnwkr .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#vttvkvnwkr .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#vttvkvnwkr .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#vttvkvnwkr .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}

#vttvkvnwkr .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#vttvkvnwkr .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#vttvkvnwkr .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#vttvkvnwkr .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#vttvkvnwkr .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#vttvkvnwkr .gt_left {
  text-align: left;
}

#vttvkvnwkr .gt_center {
  text-align: center;
}

#vttvkvnwkr .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#vttvkvnwkr .gt_font_normal {
  font-weight: normal;
}

#vttvkvnwkr .gt_font_bold {
  font-weight: bold;
}

#vttvkvnwkr .gt_font_italic {
  font-style: italic;
}

#vttvkvnwkr .gt_super {
  font-size: 65%;
}

#vttvkvnwkr .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#vttvkvnwkr .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#vttvkvnwkr .gt_indent_1 {
  text-indent: 5px;
}

#vttvkvnwkr .gt_indent_2 {
  text-indent: 10px;
}

#vttvkvnwkr .gt_indent_3 {
  text-indent: 15px;
}

#vttvkvnwkr .gt_indent_4 {
  text-indent: 20px;
}

#vttvkvnwkr .gt_indent_5 {
  text-indent: 25px;
}

#vttvkvnwkr .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#vttvkvnwkr div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" scope="col" id="party">party</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="total_votes">total_votes</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="seats">seats</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="vote_share">vote_share</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="seat_share">seat_share</th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="party" class="gt_row gt_left">Democrat</td>
<td headers="total_votes" class="gt_row gt_right">8827947</td>
<td headers="seats" class="gt_row gt_right">43</td>
<td headers="vote_share" class="gt_row gt_right">0.604131744</td>
<td headers="seat_share" class="gt_row gt_right">0.8269231</td></tr>
    <tr><td headers="party" class="gt_row gt_left">Republican</td>
<td headers="total_votes" class="gt_row gt_right">5740222</td>
<td headers="seats" class="gt_row gt_right">9</td>
<td headers="vote_share" class="gt_row gt_right">0.392826365</td>
<td headers="seat_share" class="gt_row gt_right">0.1730769</td></tr>
    <tr><td headers="party" class="gt_row gt_left">NPP</td>
<td headers="total_votes" class="gt_row gt_right">44450</td>
<td headers="seats" class="gt_row gt_right">0</td>
<td headers="vote_share" class="gt_row gt_right">0.003041891</td>
<td headers="seat_share" class="gt_row gt_right">0.0000000</td></tr>
  </tbody>
  
</table>
</div>
```

:::
:::


### Column


::: {.cell}
::: {.cell-output-display}
![](project_files/figure-html/unnamed-chunk-9-1.png){width=768}
:::
:::


### Column


::: {.cell}
::: {.cell-output-display}
![](project_files/figure-html/unnamed-chunk-10-1.png){width=768}
:::
:::


{{< page-code part-4 >}}

# Re-running the 2024 Election: Area-weighted Interpolation

I used method A, which was area-weighted interpolation. I used the given code to first fix some of the geometries that were inconsistent. I then loaded the geometries of the proposed congressional map and checked for duplicate keys, and removed the 20 rows that were missing their SRPREC keys, and instead had NA values. I assumed the voters were distributed evenly throughout each precinct, so I estimated each party’s votes in a district by multiplying the precinct’s vote totals by the fraction of its area that overlapped that district. I also summed the estimated Democratic and Republican votes for each of the 52 proposed districts to determine the district's winner and vote margin. To see if I preserved every vote, I compared the total estimated votes across all districts with the original precinct vote totals; because some precinct vote counts were missing and were treated as zero (if they were ***), I needed to account for these missing values. Not all of the votes were kept because some were missing, and this table shows that theres are slight differences. It should be noted that the differences include decimals because when using area-weighted interpolation, this divides the vote shares evenly thorughout each precinct. Area-weighted interpolation can cause error because voters are not necessarily distributed evenly across precincts, but there is no way of knowing how they are distributed by simply looking at the given data.

### Column

::: {.cell}
::: {.cell-output-display}

```{=html}
<div id="kmsxodllmk" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>#kmsxodllmk table {
  font-family: system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#kmsxodllmk thead, #kmsxodllmk tbody, #kmsxodllmk tfoot, #kmsxodllmk tr, #kmsxodllmk td, #kmsxodllmk th {
  border-style: none;
}

#kmsxodllmk p {
  margin: 0;
  padding: 0;
}

#kmsxodllmk .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#kmsxodllmk .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#kmsxodllmk .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#kmsxodllmk .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#kmsxodllmk .gt_heading {
  background-color: #FFFFFF;
  text-align: center;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#kmsxodllmk .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#kmsxodllmk .gt_col_headings {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#kmsxodllmk .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#kmsxodllmk .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#kmsxodllmk .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#kmsxodllmk .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#kmsxodllmk .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#kmsxodllmk .gt_spanner_row {
  border-bottom-style: hidden;
}

#kmsxodllmk .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#kmsxodllmk .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}

#kmsxodllmk .gt_from_md > :first-child {
  margin-top: 0;
}

#kmsxodllmk .gt_from_md > :last-child {
  margin-bottom: 0;
}

#kmsxodllmk .gt_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#kmsxodllmk .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}

#kmsxodllmk .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#kmsxodllmk .gt_row_group_first td {
  border-top-width: 2px;
}

#kmsxodllmk .gt_row_group_first th {
  border-top-width: 2px;
}

#kmsxodllmk .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#kmsxodllmk .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#kmsxodllmk .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#kmsxodllmk .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#kmsxodllmk .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#kmsxodllmk .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#kmsxodllmk .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#kmsxodllmk .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}

#kmsxodllmk .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#kmsxodllmk .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#kmsxodllmk .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#kmsxodllmk .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#kmsxodllmk .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#kmsxodllmk .gt_left {
  text-align: left;
}

#kmsxodllmk .gt_center {
  text-align: center;
}

#kmsxodllmk .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#kmsxodllmk .gt_font_normal {
  font-weight: normal;
}

#kmsxodllmk .gt_font_bold {
  font-weight: bold;
}

#kmsxodllmk .gt_font_italic {
  font-style: italic;
}

#kmsxodllmk .gt_super {
  font-size: 65%;
}

#kmsxodllmk .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#kmsxodllmk .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#kmsxodllmk .gt_indent_1 {
  text-indent: 5px;
}

#kmsxodllmk .gt_indent_2 {
  text-indent: 10px;
}

#kmsxodllmk .gt_indent_3 {
  text-indent: 15px;
}

#kmsxodllmk .gt_indent_4 {
  text-indent: 20px;
}

#kmsxodllmk .gt_indent_5 {
  text-indent: 25px;
}

#kmsxodllmk .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#kmsxodllmk div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" scope="col" id="party">party</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="original_votes">original_votes</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="allocated_votes">allocated_votes</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="difference">difference</th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="party" class="gt_row gt_left">Democrat</td>
<td headers="original_votes" class="gt_row gt_right">9135503</td>
<td headers="allocated_votes" class="gt_row gt_right">9135500</td>
<td headers="difference" class="gt_row gt_right">-2.575991</td></tr>
    <tr><td headers="party" class="gt_row gt_left">Republican</td>
<td headers="original_votes" class="gt_row gt_right">5923972</td>
<td headers="allocated_votes" class="gt_row gt_right">5923971</td>
<td headers="difference" class="gt_row gt_right">-1.485363</td></tr>
  </tbody>
  
</table>
</div>
```

:::
:::


### Column

::: {.cell}
::: {.cell-output-display}

```{=html}
<div id="vrakhehaxu" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>#vrakhehaxu table {
  font-family: system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#vrakhehaxu thead, #vrakhehaxu tbody, #vrakhehaxu tfoot, #vrakhehaxu tr, #vrakhehaxu td, #vrakhehaxu th {
  border-style: none;
}

#vrakhehaxu p {
  margin: 0;
  padding: 0;
}

#vrakhehaxu .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#vrakhehaxu .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#vrakhehaxu .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#vrakhehaxu .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#vrakhehaxu .gt_heading {
  background-color: #FFFFFF;
  text-align: center;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#vrakhehaxu .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#vrakhehaxu .gt_col_headings {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#vrakhehaxu .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#vrakhehaxu .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#vrakhehaxu .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#vrakhehaxu .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#vrakhehaxu .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#vrakhehaxu .gt_spanner_row {
  border-bottom-style: hidden;
}

#vrakhehaxu .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#vrakhehaxu .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}

#vrakhehaxu .gt_from_md > :first-child {
  margin-top: 0;
}

#vrakhehaxu .gt_from_md > :last-child {
  margin-bottom: 0;
}

#vrakhehaxu .gt_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#vrakhehaxu .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}

#vrakhehaxu .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#vrakhehaxu .gt_row_group_first td {
  border-top-width: 2px;
}

#vrakhehaxu .gt_row_group_first th {
  border-top-width: 2px;
}

#vrakhehaxu .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#vrakhehaxu .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#vrakhehaxu .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#vrakhehaxu .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#vrakhehaxu .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#vrakhehaxu .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#vrakhehaxu .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#vrakhehaxu .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}

#vrakhehaxu .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#vrakhehaxu .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#vrakhehaxu .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#vrakhehaxu .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#vrakhehaxu .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#vrakhehaxu .gt_left {
  text-align: left;
}

#vrakhehaxu .gt_center {
  text-align: center;
}

#vrakhehaxu .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#vrakhehaxu .gt_font_normal {
  font-weight: normal;
}

#vrakhehaxu .gt_font_bold {
  font-weight: bold;
}

#vrakhehaxu .gt_font_italic {
  font-style: italic;
}

#vrakhehaxu .gt_super {
  font-size: 65%;
}

#vrakhehaxu .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#vrakhehaxu .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#vrakhehaxu .gt_indent_1 {
  text-indent: 5px;
}

#vrakhehaxu .gt_indent_2 {
  text-indent: 10px;
}

#vrakhehaxu .gt_indent_3 {
  text-indent: 15px;
}

#vrakhehaxu .gt_indent_4 {
  text-indent: 20px;
}

#vrakhehaxu .gt_indent_5 {
  text-indent: 25px;
}

#vrakhehaxu .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#vrakhehaxu div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="DISTRICT">DISTRICT</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="dem_votes">dem_votes</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="rep_votes">rep_votes</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="dem_share">dem_share</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" scope="col" id="winner">winner</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="margin">margin</th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="DISTRICT" class="gt_row gt_right">01</td>
<td headers="dem_votes" class="gt_row gt_right">182132.71</td>
<td headers="rep_votes" class="gt_row gt_right">1.502917e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.54789217</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">31841.051</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">02</td>
<td headers="dem_votes" class="gt_row gt_right">231719.45</td>
<td headers="rep_votes" class="gt_row gt_right">1.482908e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.60977155</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">83428.634</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">03</td>
<td headers="dem_votes" class="gt_row gt_right">190158.18</td>
<td headers="rep_votes" class="gt_row gt_right">1.647959e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.53572609</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">25362.242</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">04</td>
<td headers="dem_votes" class="gt_row gt_right">190078.21</td>
<td headers="rep_votes" class="gt_row gt_right">1.442456e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.56854526</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">45832.626</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">05</td>
<td headers="dem_votes" class="gt_row gt_right">117757.10</td>
<td headers="rep_votes" class="gt_row gt_right">2.261531e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.34240658</td>
<td headers="winner" class="gt_row gt_left">Republican</td>
<td headers="margin" class="gt_row gt_right">108395.952</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">06</td>
<td headers="dem_votes" class="gt_row gt_right">170483.98</td>
<td headers="rep_votes" class="gt_row gt_right">1.516811e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.52918206</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">18802.882</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">07</td>
<td headers="dem_votes" class="gt_row gt_right">188944.70</td>
<td headers="rep_votes" class="gt_row gt_right">1.438061e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.56782643</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">45138.596</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">08</td>
<td headers="dem_votes" class="gt_row gt_right">206370.39</td>
<td headers="rep_votes" class="gt_row gt_right">9.600162e+04</td>
<td headers="dem_share" class="gt_row gt_right">0.68250493</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">110368.765</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">09</td>
<td headers="dem_votes" class="gt_row gt_right">151255.36</td>
<td headers="rep_votes" class="gt_row gt_right">1.075815e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.58436563</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">43673.870</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">10</td>
<td headers="dem_votes" class="gt_row gt_right">241204.48</td>
<td headers="rep_votes" class="gt_row gt_right">1.221282e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.66386675</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">119076.285</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">11</td>
<td headers="dem_votes" class="gt_row gt_right">274784.69</td>
<td headers="rep_votes" class="gt_row gt_right">6.431193e+04</td>
<td headers="dem_share" class="gt_row gt_right">0.81034334</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">210472.758</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">12</td>
<td headers="dem_votes" class="gt_row gt_right">283002.95</td>
<td headers="rep_votes" class="gt_row gt_right">3.384314e+00</td>
<td headers="dem_share" class="gt_row gt_right">0.99998804</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">282999.567</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">13</td>
<td headers="dem_votes" class="gt_row gt_right">105848.35</td>
<td headers="rep_votes" class="gt_row gt_right">9.384363e+04</td>
<td headers="dem_share" class="gt_row gt_right">0.53005807</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">12004.713</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">14</td>
<td headers="dem_votes" class="gt_row gt_right">182999.86</td>
<td headers="rep_votes" class="gt_row gt_right">8.869225e+04</td>
<td headers="dem_share" class="gt_row gt_right">0.67355603</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">94307.612</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">15</td>
<td headers="dem_votes" class="gt_row gt_right">211640.31</td>
<td headers="rep_votes" class="gt_row gt_right">7.788151e+04</td>
<td headers="dem_share" class="gt_row gt_right">0.73099951</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">133758.798</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">16</td>
<td headers="dem_votes" class="gt_row gt_right">304225.73</td>
<td headers="rep_votes" class="gt_row gt_right">1.436568e+03</td>
<td headers="dem_share" class="gt_row gt_right">0.99530015</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">302789.161</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">17</td>
<td headers="dem_votes" class="gt_row gt_right">173955.73</td>
<td headers="rep_votes" class="gt_row gt_right">8.130741e+04</td>
<td headers="dem_share" class="gt_row gt_right">0.68147611</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">92648.325</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">18</td>
<td headers="dem_votes" class="gt_row gt_right">147839.04</td>
<td headers="rep_votes" class="gt_row gt_right">8.066329e+04</td>
<td headers="dem_share" class="gt_row gt_right">0.64699140</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">67175.757</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">19</td>
<td headers="dem_votes" class="gt_row gt_right">252395.58</td>
<td headers="rep_votes" class="gt_row gt_right">1.118219e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.69298039</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">140573.671</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">20</td>
<td headers="dem_votes" class="gt_row gt_right">19021.06</td>
<td headers="rep_votes" class="gt_row gt_right">2.702074e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.06576481</td>
<td headers="winner" class="gt_row gt_left">Republican</td>
<td headers="margin" class="gt_row gt_right">251186.350</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">21</td>
<td headers="dem_votes" class="gt_row gt_right">95634.28</td>
<td headers="rep_votes" class="gt_row gt_right">9.756941e+04</td>
<td headers="dem_share" class="gt_row gt_right">0.49499198</td>
<td headers="winner" class="gt_row gt_left">Republican</td>
<td headers="margin" class="gt_row gt_right">1935.136</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">22</td>
<td headers="dem_votes" class="gt_row gt_right">78865.35</td>
<td headers="rep_votes" class="gt_row gt_right">8.473883e+04</td>
<td headers="dem_share" class="gt_row gt_right">0.48204971</td>
<td headers="winner" class="gt_row gt_left">Republican</td>
<td headers="margin" class="gt_row gt_right">5873.485</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">23</td>
<td headers="dem_votes" class="gt_row gt_right">105152.82</td>
<td headers="rep_votes" class="gt_row gt_right">1.635489e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.39133655</td>
<td headers="winner" class="gt_row gt_left">Republican</td>
<td headers="margin" class="gt_row gt_right">58396.125</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">24</td>
<td headers="dem_votes" class="gt_row gt_right">214128.79</td>
<td headers="rep_votes" class="gt_row gt_right">1.275669e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.62666523</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">86561.919</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">25</td>
<td headers="dem_votes" class="gt_row gt_right">151193.89</td>
<td headers="rep_votes" class="gt_row gt_right">1.132971e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.57164091</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">37896.753</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">26</td>
<td headers="dem_votes" class="gt_row gt_right">189374.92</td>
<td headers="rep_votes" class="gt_row gt_right">1.407170e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.57370359</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">48657.919</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">27</td>
<td headers="dem_votes" class="gt_row gt_right">152792.54</td>
<td headers="rep_votes" class="gt_row gt_right">1.269196e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.54624913</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">25872.890</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">28</td>
<td headers="dem_votes" class="gt_row gt_right">200861.61</td>
<td headers="rep_votes" class="gt_row gt_right">1.116473e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.64273887</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">89214.333</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">29</td>
<td headers="dem_votes" class="gt_row gt_right">148357.82</td>
<td headers="rep_votes" class="gt_row gt_right">6.625263e+04</td>
<td headers="dem_share" class="gt_row gt_right">0.69128888</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">82105.185</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">30</td>
<td headers="dem_votes" class="gt_row gt_right">214628.54</td>
<td headers="rep_votes" class="gt_row gt_right">1.023605e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.67708495</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">112267.991</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">31</td>
<td headers="dem_votes" class="gt_row gt_right">155597.41</td>
<td headers="rep_votes" class="gt_row gt_right">1.173632e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.57003618</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">38234.235</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">32</td>
<td headers="dem_votes" class="gt_row gt_right">208660.52</td>
<td headers="rep_votes" class="gt_row gt_right">1.269755e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.62168696</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">81685.047</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">33</td>
<td headers="dem_votes" class="gt_row gt_right">138181.06</td>
<td headers="rep_votes" class="gt_row gt_right">9.666051e+04</td>
<td headers="dem_share" class="gt_row gt_right">0.58840117</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">41520.541</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">34</td>
<td headers="dem_votes" class="gt_row gt_right">189386.54</td>
<td headers="rep_votes" class="gt_row gt_right">1.113402e+01</td>
<td headers="dem_share" class="gt_row gt_right">0.99994121</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">189375.405</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">35</td>
<td headers="dem_votes" class="gt_row gt_right">140553.17</td>
<td headers="rep_votes" class="gt_row gt_right">1.108161e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.55915015</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">29737.060</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">36</td>
<td headers="dem_votes" class="gt_row gt_right">245954.10</td>
<td headers="rep_votes" class="gt_row gt_right">1.119590e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.68718949</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">133995.129</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">37</td>
<td headers="dem_votes" class="gt_row gt_right">160390.61</td>
<td headers="rep_votes" class="gt_row gt_right">1.697533e+01</td>
<td headers="dem_share" class="gt_row gt_right">0.99989417</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">160373.636</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">38</td>
<td headers="dem_votes" class="gt_row gt_right">137465.22</td>
<td headers="rep_votes" class="gt_row gt_right">1.082361e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.55948110</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">29229.163</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">39</td>
<td headers="dem_votes" class="gt_row gt_right">129294.92</td>
<td headers="rep_votes" class="gt_row gt_right">9.893025e+04</td>
<td headers="dem_share" class="gt_row gt_right">0.56652348</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">30364.666</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">40</td>
<td headers="dem_votes" class="gt_row gt_right">160836.92</td>
<td headers="rep_votes" class="gt_row gt_right">2.127836e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.43048199</td>
<td headers="winner" class="gt_row gt_left">Republican</td>
<td headers="margin" class="gt_row gt_right">51946.716</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">41</td>
<td headers="dem_votes" class="gt_row gt_right">172989.95</td>
<td headers="rep_votes" class="gt_row gt_right">1.210393e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.58834262</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">51950.635</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">42</td>
<td headers="dem_votes" class="gt_row gt_right">189358.00</td>
<td headers="rep_votes" class="gt_row gt_right">1.490226e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.55960065</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">40335.405</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">43</td>
<td headers="dem_votes" class="gt_row gt_right">160062.51</td>
<td headers="rep_votes" class="gt_row gt_right">5.313378e+04</td>
<td headers="dem_share" class="gt_row gt_right">0.75077531</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">106928.726</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">44</td>
<td headers="dem_votes" class="gt_row gt_right">146758.08</td>
<td headers="rep_votes" class="gt_row gt_right">5.359759e+04</td>
<td headers="dem_share" class="gt_row gt_right">0.73248778</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">93160.488</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">45</td>
<td headers="dem_votes" class="gt_row gt_right">152908.54</td>
<td headers="rep_votes" class="gt_row gt_right">1.385843e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.52457047</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">14324.235</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">46</td>
<td headers="dem_votes" class="gt_row gt_right">136151.18</td>
<td headers="rep_votes" class="gt_row gt_right">8.499861e+04</td>
<td headers="dem_share" class="gt_row gt_right">0.61565139</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">51152.562</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">47</td>
<td headers="dem_votes" class="gt_row gt_right">184904.65</td>
<td headers="rep_votes" class="gt_row gt_right">1.639355e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.53005546</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">20969.102</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">48</td>
<td headers="dem_votes" class="gt_row gt_right">163307.03</td>
<td headers="rep_votes" class="gt_row gt_right">1.556672e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.51197558</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">7639.802</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">49</td>
<td headers="dem_votes" class="gt_row gt_right">205919.06</td>
<td headers="rep_votes" class="gt_row gt_right">1.726405e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.54395425</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">33278.602</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">50</td>
<td headers="dem_votes" class="gt_row gt_right">212187.90</td>
<td headers="rep_votes" class="gt_row gt_right">1.531196e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.58084737</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">59068.299</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">51</td>
<td headers="dem_votes" class="gt_row gt_right">199613.52</td>
<td headers="rep_votes" class="gt_row gt_right">1.401110e+05</td>
<td headers="dem_share" class="gt_row gt_right">0.58757470</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">59502.543</td></tr>
    <tr><td headers="DISTRICT" class="gt_row gt_right">52</td>
<td headers="dem_votes" class="gt_row gt_right">168211.14</td>
<td headers="rep_votes" class="gt_row gt_right">9.460505e+04</td>
<td headers="dem_share" class="gt_row gt_right">0.64003340</td>
<td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="margin" class="gt_row gt_right">73606.087</td></tr>
  </tbody>
  
</table>
</div>
```

:::
:::


### Column

::: {.cell}
::: {.cell-output-display}

```{=html}
<div id="agaflmkvlo" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>#agaflmkvlo table {
  font-family: system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#agaflmkvlo thead, #agaflmkvlo tbody, #agaflmkvlo tfoot, #agaflmkvlo tr, #agaflmkvlo td, #agaflmkvlo th {
  border-style: none;
}

#agaflmkvlo p {
  margin: 0;
  padding: 0;
}

#agaflmkvlo .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#agaflmkvlo .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#agaflmkvlo .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#agaflmkvlo .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#agaflmkvlo .gt_heading {
  background-color: #FFFFFF;
  text-align: center;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#agaflmkvlo .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#agaflmkvlo .gt_col_headings {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#agaflmkvlo .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#agaflmkvlo .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#agaflmkvlo .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#agaflmkvlo .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#agaflmkvlo .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#agaflmkvlo .gt_spanner_row {
  border-bottom-style: hidden;
}

#agaflmkvlo .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#agaflmkvlo .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}

#agaflmkvlo .gt_from_md > :first-child {
  margin-top: 0;
}

#agaflmkvlo .gt_from_md > :last-child {
  margin-bottom: 0;
}

#agaflmkvlo .gt_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#agaflmkvlo .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}

#agaflmkvlo .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#agaflmkvlo .gt_row_group_first td {
  border-top-width: 2px;
}

#agaflmkvlo .gt_row_group_first th {
  border-top-width: 2px;
}

#agaflmkvlo .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#agaflmkvlo .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#agaflmkvlo .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#agaflmkvlo .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#agaflmkvlo .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#agaflmkvlo .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#agaflmkvlo .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#agaflmkvlo .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}

#agaflmkvlo .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#agaflmkvlo .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#agaflmkvlo .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#agaflmkvlo .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#agaflmkvlo .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#agaflmkvlo .gt_left {
  text-align: left;
}

#agaflmkvlo .gt_center {
  text-align: center;
}

#agaflmkvlo .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#agaflmkvlo .gt_font_normal {
  font-weight: normal;
}

#agaflmkvlo .gt_font_bold {
  font-weight: bold;
}

#agaflmkvlo .gt_font_italic {
  font-style: italic;
}

#agaflmkvlo .gt_super {
  font-size: 65%;
}

#agaflmkvlo .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#agaflmkvlo .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#agaflmkvlo .gt_indent_1 {
  text-indent: 5px;
}

#agaflmkvlo .gt_indent_2 {
  text-indent: 10px;
}

#agaflmkvlo .gt_indent_3 {
  text-indent: 15px;
}

#agaflmkvlo .gt_indent_4 {
  text-indent: 20px;
}

#agaflmkvlo .gt_indent_5 {
  text-indent: 25px;
}

#agaflmkvlo .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#agaflmkvlo div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" scope="col" id="winner">winner</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="n">n</th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="winner" class="gt_row gt_left">Democrat</td>
<td headers="n" class="gt_row gt_right">46</td></tr>
    <tr><td headers="winner" class="gt_row gt_left">Republican</td>
<td headers="n" class="gt_row gt_right">6</td></tr>
  </tbody>
  
</table>
</div>
```

:::
:::


{{< page-code part-5 >}}

