---
layout: archive
title: "Clinical trial methodology"
description: "Statistical methods for clinical trials, including cluster randomized trials (CRTs), stepped wedge CRTs, and individually-randomized designs (Avi Kenny, PhD)."
permalink: /research/clinical-trial-methodology/
author_profile: false
---

<img class="research-hero research-hero--aside" src="{{ site.baseurl }}/images/home/section-wedge.svg" alt="A stepped wedge design: clusters cross over to the intervention one step at a time">

## Background

Cluster randomized trials (CRTs) involve randomizing groups of individuals to a treatment or control condition, and are often conducted when individual randomization is impractical. Cluster randomized designs are often adopted to evaluate the impact of health care system level interventions through modification of the systematic processes used to treat patients. One type of CRT design is the stepped wedge, which has seen increased usage in recent years. In a stepped wedge CRT, all clusters begin in the control state and eventually switch over to the treatment state in a staggered manner, with a random assignment of clusters to crossover times, or "sequences." Data are typically collected from all clusters at each time point, often through a series of cross-sectional surveys. Some unique aspects of this design include the partial confounding of the treatment effect with time and the fact that all clusters are observed in both the control state and the treatment state.

## Time-varying treatment effects

<img class="research-hero research-hero--aside research-hero--photo research-hero--edged" src="{{ site.baseurl }}/images/home/section-derivation-zoom.png" alt="Excerpt of a mathematical derivation involving matrix products and sums" loading="lazy">

Stepped wedge CRTs are typically analyzed using models that assume the full effect of the treatment is achieved immediately and remains constant thereafter. In our [2022 paper on time-varying treatment effects in stepped wedge CRTs](https://doi.org/10.1002/sim.9511), we showed that when this assumption is violated, the usual treatment effect estimator may be severely misleading and can even converge to a value of the opposite sign of the true time-averaged treatmemt effect (TATE) or point treatment effect (PTE). This result, along with the framework we proposed for time-varying treatment effect estimands and analysis models, led to the National Institutes of Health revising the official guidance for stepped wedge CRT statistical analysis and power calculation within its Research Methods Resource.

We have since extended this work to [compare effects that vary by exposure time with those that vary by calendar time](https://doi.org/10.1002/sim.70256) and to characterize [factors affecting statistical power under time-varying treatment effects](https://doi.org/10.1186/s13063-026-09558-x). The latter work shows that accounting for time-varying effects often requires substantially larger sample sizes, and identifies design choices that can help to recover power.

## Robust analysis of stepped wedge trials

We also study how to draw reliable conclusions when parts of a statistical model are wrong. This includes work on [the consequences of misspecifying random effects](https://doi.org/10.1002/sim.9326), [composite likelihood methods](https://doi.org/10.1002/sim.10120) that focus on the between-cluster comparisons protected by randomization, and a [semiparametric framework](https://arxiv.org/abs/2510.08972) for efficient inference that remains valid when the correlation structure is misspecified, including in trials with few clusters.

## Quasi-experimental designs

When randomization is not feasible, quasi-experimental methods can provide an alternative route to credible evidence. We study designs such as interrupted time series and generalized difference-in-differences analyses, including the [DISC (Different Individuals, Same Clusters) design](https://doi.org/10.1093/ije/dyag108). By surveying the same clusters at each time point but sampling different individuals within them, this design can yield much more precise difference-in-differences estimates than drawing a new sample of clusters each time.

## Vaccine trials and immune correlates

Another line of work concerns immune correlates of protection: biomarkers, such as antibody levels, that can reliably predict vaccine efficacy. Validated correlates can serve as surrogate endpoints, accelerating the approval of vaccines. We have contributed to the development of a [controlled effects framework](https://doi.org/10.1093/biostatistics/kxac024) for evaluating correlates using causal inference, along with [analytic methods for inference](https://doi.org/10.1002/sim.70347) that avoid the need for computationally demanding bootstrap procedures. These and related methods have been applied to data from COVID-19 and HIV vaccine efficacy trials.

## Software and applications

To help researchers apply these methods, we develop [open-source R packages]({{ site.baseurl }}/software/), including **steppedwedge** for analyzing stepped wedge trials, **vaccine** for immune correlates analysis, and **SimEngine** for running statistical simulations.

Our methodological questions are often motivated by collaborations in global health. For example, we are part of the team conducting [TREAT-SL](https://doi.org/10.1186/s13063-026-09628-0), a stepped wedge trial of an electronic clinical decision support tool for managing lower respiratory tract infections at public hospitals in southern Sri Lanka, and have evaluated Liberia's national community health worker program using a [non-randomized stepped wedge design]({{ site.baseurl }}/research/evaluation-implementation/). For a full list of our papers, see the [publications page]({{ site.baseurl }}/publications/).
