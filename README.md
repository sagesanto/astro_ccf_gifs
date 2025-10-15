# Astronomical CCF gifs
Sage Santomenna | mstp2022@mymail.pomona.edu

![gif of single-peaked ccf](single_peak/ccf_s6_p500_hc2_hs1_ralways_no_trace_dot_labels.gif)

A smattering of GIFs illustrating the CCF method of RV analysis of spectra, intended for use in presentations.

The template spectrum displayed is forward-modeled to R=1e6 from a T=2100K [Sonora Elf Owl V2](https://doi.org/10.5281/zenodo.15150881) model using the radiative transfer code [petitRADTRANS](https://petitradtrans.readthedocs.io/en/latest/). 

## Single-peak
![gif of single-peaked ccf](single_peak/ccf_s6_p500_hc2_hs1_ralways_no_trace_dot_labels.gif)
The single-peaked 'CCF' gifs show the correlation of the template with itself. *Technically these are autocorrelations, but I think they still get the point across.* The naming scheme is as follows:

`ccf_s6_p500_hc2_hs1_r{reticle}_{has_trace}_dot_{has_labels}.gif`

With
- `{reticle}` [`always` or `peak`] - whether to always show the dashed reticle that follows the graph or only at the peak
- `{has_trace}` [`no_trace` or `trace`] - whether to trace out the path of the correlation function as the gif progresses or to start with it fully drawn
- `{has_labels}` [`labels` or `no_labels`] - whether or not to include graph labels and tick marks 


## Double-peak (binary)
![gif of double-peaked ccf](double_peak/bin_ccf_vsep_5_fratio_1.25_s10_p500_hc2_hs1_ralways_trace_dot_labels_ticks.gif)
The double-peaked 'CCF' gifs show the correlation of the template with two copies of the templates that have been RV-shifted by +/-5 km/s, scaled, and summed. The naming scheme is as follows:

`bin_ccf_vsep_5_fratio_{flux_ratio}_s10_p500_hc2_hs1_r{reticle}_{has_trace}_dot_{has_labels}_{has_ticks}.gif`

With
- `{flux_ratio}` [`1` or `1.25`] - the flux ratio between the two components
- `{reticle}` [`always` or `peak`] - whether to always show the dashed reticle that follows the graph or only at the peak
- `{has_trace}` [`no_trace` or `trace`] - whether to trace out the path of the correlation function as the gif progresses or to start with it fully drawn
- `{has_labels}` [`labels` or `no_labels`] - whether or not to include graph labels
- `{has_labels}` [`labels` or `no_labels`] - whether or not to include tick marks


I have not included all of the different parameter combinations here - if there are some you'd like that aren't here, please let me know! I'm happy to make adjustments on request.

## Attribution
I appreciate if you would acknowledge me (Sage Santomenna) and include a link to this repository if you use these :\)