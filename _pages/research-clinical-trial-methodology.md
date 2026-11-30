---
layout: archive
title: "Clinical trial methodology"
permalink: /research/clinical-trial-methodology/
author_profile: false
---

<img class="research-hero research-hero--aside" src="{{ site.baseurl }}/images/home/section-wedge.svg" alt="A stepped wedge design: clusters cross over to the intervention one step at a time">

## Background

Many health interventions are delivered to entire clinics, hospitals, or communities rather than to individuals, and are often rolled out in phases. Cluster randomized trials, and stepped wedge designs in particular, are well suited to evaluating these interventions. In a stepped wedge trial, all clusters begin in the control condition and cross over to the intervention at randomly assigned times, until every cluster has received it. This allows for rigorous evaluation of a program as it is being scaled up, and can be more acceptable to communities and implementing partners than a design in which some clusters never receive the intervention.

These advantages come at a cost. Because more clusters are treated as the trial goes on, the effect of the intervention is confounded with underlying time trends, and repeated measurements on the same clusters produce complex correlation structures. As a result, conclusions can depend heavily on the choice of statistical model. Our research aims to understand when standard methods fail, to develop better alternatives, and to make these alternatives easy to use in practice.

## Time-varying treatment effects

<img class="research-hero research-hero--aside research-hero--photo research-hero--edged" src="{{ site.baseurl }}/images/home/section-derivation-zoom.png" alt="Excerpt of a mathematical derivation involving matrix products and sums" loading="lazy">

Stepped wedge trials have traditionally been analyzed using models that assume an intervention takes full effect immediately and that its effect then remains constant. In reality, effects may grow as staff gain experience or fade as enthusiasm wanes. [We have shown](https://doi.org/10.1002/sim.9511) that when the effect of an intervention varies with time since its introduction, the traditional analysis can be severely misleading, and can even yield an estimate with the opposite sign of the true average effect. We developed models that instead estimate the entire effect curve, along with interpretable summaries such as the time-averaged treatment effect.

We have since extended this work to [compare effects that vary by exposure time with those that vary by calendar time](https://doi.org/10.1002/sim.70256) and to [characterize the factors affecting statistical power](https://doi.org/10.1186/s13063-026-09558-x). The latter work shows that accounting for time-varying effects often requires substantially larger sample sizes, and identifies design choices that can help to recover power.

## Robust analysis of stepped wedge trials

We also study how to draw reliable conclusions when parts of a statistical model are wrong. This includes work on [the consequences of misspecifying random effects](https://doi.org/10.1002/sim.9326), [composite likelihood methods](https://doi.org/10.1002/sim.10120) that focus on the between-cluster comparisons protected by randomization, and a [semiparametric framework](https://arxiv.org/abs/2510.08972) for efficient inference that remains valid when the correlation structure is misspecified, including in trials with few clusters.

## Quasi-experimental designs

When randomization is not feasible, quasi-experimental methods can provide an alternative route to credible evidence. We study designs such as interrupted time series and generalized difference-in-differences analyses, including the [DISC (Different Individuals, Same Clusters) design](https://doi.org/10.1093/ije/dyag108). By surveying the same clusters at each time point but sampling different individuals within them, this design can yield much more precise difference-in-differences estimates than drawing a new sample of clusters each time.

## Vaccine trials and immune correlates

Another line of work concerns immune correlates of protection: biomarkers, such as antibody levels, that can reliably predict vaccine efficacy. Validated correlates can serve as surrogate endpoints, accelerating the approval of vaccines. We have contributed to the development of a [controlled effects framework](https://doi.org/10.1093/biostatistics/kxac024) for evaluating correlates using causal inference, along with [analytic methods for inference](https://doi.org/10.1002/sim.70347) that avoid the need for computationally demanding bootstrap procedures. These and related methods have been applied to data from COVID-19 and HIV vaccine efficacy trials.

## Software and applications

To help researchers apply these methods, we develop [open-source R packages]({{ site.baseurl }}/software/), including **steppedwedge** for analyzing stepped wedge trials, **vaccine** for immune correlates analysis, and **SimEngine** for running statistical simulations.

Our methodological questions are often motivated by collaborations in global health. For example, we are part of the team conducting [TREAT-SL](https://doi.org/10.1186/s13063-026-09628-0), a stepped wedge trial of an electronic clinical decision support tool for managing lower respiratory tract infections at public hospitals in southern Sri Lanka, and have evaluated Liberia's national community health worker program using a [non-randomized stepped wedge design]({{ site.baseurl }}/research/evaluation-implementation/). For a full list of our papers, see the [publications page]({{ site.baseurl }}/publications/).
