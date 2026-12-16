---
layout: default
---

{% assign s = site.data.stats %}

{% include section.html size="full" %}

<div class="page-hero" style="background-image: url('{{ "images/background.jpg" | relative_url }}')">
  <div class="page-hero-inner">
    <!-- non-breaking hyphen: keeps "leaf-area" on one line, so the title
     never splits the compound -->
    <h1>Harmonising crop leaf&#8209;area measurements</h1>
    <p>
      <strong>Leaf Area Index</strong> is used in crop monitoring, yield forecasting, crop
      models and satellite validation, and measuring it in the field is costly. Research
      groups already hold these measurements, most used for a single study. LAI4EO is
      an open consortium that harmonises them into one database, crediting every
      contributor and recording how each row was measured. Contributors keep ownership
      of their data.
    </p>
  </div>
</div>

{% include section.html size="page" %}

<div class="home-tight"></div>

{% include stats.html %}

<div class="hero-buttons">
  {%
    include button.html
    link="#join"
    text="Contribute your measurements"
    icon="fa-solid fa-hand-holding-heart"
    tooltip="How to add your dataset to the database"
  %}
  {%
    include button.html
    link="#database"
    text="Explore the data"
    icon="fa-solid fa-database"
    tooltip="What the database holds and how to get it"
    style="bare"
  %}
</div>

{% include section.html size="wide" %}

<div class="home-tight"></div>

## Where the measurements come from

Every bubble is a count of measurements, coloured by the crop most of them are from.
Nearby sites group together, and split apart as you zoom in. Filter by crop or instrument
to see what the database holds.

{% include measurement-map.html height="500px" %}

{% capture gap_text %}
**Help us fill the map.** The current release has {{ s.contributors }} contributors in
{{ s.countries }} countries, with **no data from Africa, Asia, or the Americas**, and
most records drawn from rice and wheat. If your group holds in-situ LAI
measurements over cropland, including orchards and vineyards, or over the grassland and
pasture beside it, they belong here: a single season or several decades, published or not.
{% endcapture %}

{% include alert.html type="tip" content=gap_text %}

{% include section.html dark=true size="page" %}

## Why this is needed

{% capture why %}

### The measurements already exist

Leaf Area Index is used in crop monitoring, yield forecasting, crop and land-surface
models and evapotranspiration estimation, and it is retrieved from satellite data at
scales down to decametric pixels.

Measuring it in a crop is slow, skilled fieldwork. One Monash wheat campaign took 240
point measurements over two days to describe ten 20&nbsp;m plots
([Sadeh et al. 2021](https://doi.org/10.1016/j.jag.2020.102260)).

Research groups have already made these measurements, each campaign for its own study. Most of them stay with the group that made them, each in its own
format and with its own metadata.

### What LAI4EO does with them

LAI4EO collects these measurements, harmonises them into one schema and publishes them,
with every contributor credited. Contributors send their data in the form it already
has, and the Consortium does the reformatting.

LAI4EO defines no protocol of its own. It keeps measurements made under any protocol,
including the CEOS LPV good practice and the ESA FRM4VEG protocols.

LAI4EO complements [GROUNDED EO](https://doi.org/10.1016/j.rse.2025.114797) and
Copernicus [GBOV](https://gbov.land.copernicus.eu/). They hold measurements made under
strict requirements, and LAI4EO keeps the many campaigns made under other practices,
with how each was measured on every row.

Each measurement keeps its own row, tied to the **elementary sampling unit (ESU)** it
was taken in. The row records the instrument, the quantity reported (LAI, effective LAI,
PAI or GAI), the number of samples and any spread or uncertainty the contributor
supplied, so a user can select the data that suit the application. Where campaigns
differ, the rows record how.

The data can serve the validation of decametric LAI products from Sentinel-2, Landsat
and HLS, the training of crop-specific retrieval algorithms, the calibration of crop
models and data assimilation, and preparation for imaging spectroscopy missions such as
CHIME. For validation they sit beside existing collections such as
[DIRECT V2.1](https://calvalportal.ceos.org/web/guest/lpv-direct-v2.1), designed for
kilometre-scale products, with each value averaged over 3&nbsp;km&nbsp;&times;&nbsp;3&nbsp;km.

{% endcapture %}

{% include flow-cols.html content=why %}

{% include section.html %}

## Explore the database {#database}

The harmonised database holds {{ s.measurements }} measurements across
{{ s.sampling_units }} sampling units, gathered at {{ s.sites }} sites in
{{ s.countries }} countries between {{ s.year_min }} and {{ s.year_max }} by
{{ s.contributors }} contributing groups.

{% capture col1 %}

### What it holds

**Crops.** {{ s.crop_list | join: ", " }}.

**Instruments.** {{ s.instrument_list | join: ", " }}.

**Metadata depth.** BBCH phenology on {{ s.bbch_records }} records, a standard
deviation or uncertainty on {{ s.spread_records }}, and RTK positions accurate to
0.03&nbsp;m on {{ s.rtk_records }}.

Every harmonised record keeps a link back to the contributor's original entry, and
carries the contributor's own quality flags.

{% endcapture %}

{% capture col2 %}

### How to get it

The **Starter Dataset** is the public slice: a subset of the harmonised database,
deposited on Zenodo under CC BY 4.0. Free to anyone, no registration, citable by DOI.
Each release is a new version of the same Zenodo record, and the link below always
opens the latest.

**The full database** is open to Consortium members, who receive it privately ahead of
the Data Paper. Contributing measurements is what makes you a member.
See [Join the Consortium](#join) below.

Contributors' own deposits live in the
[LAI4EO Zenodo community](https://zenodo.org/communities/lai4eo), where each dataset
stays under its authors' names.

{% endcapture %}

{% include cols.html col1=col1 col2=col2 %}

<div class="hero-buttons">
  {%
    include button.html
    link="https://doi.org/10.5281/zenodo.21246926"
    text="Starter Dataset on Zenodo"
    icon="fa-solid fa-arrow-right"
    flip=true
  %}
  {%
    include button.html
    link="https://zenodo.org/communities/lai4eo"
    text="Zenodo community"
    icon="fa-solid fa-up-right-from-square"
    style="bare"
  %}
</div>

{% include section.html %}

## Join the Consortium {#join}

You keep your data. We do the harmonising.

Membership is free. Nothing about it is legally binding, and there is no funding or
administrative structure behind it. The terms are set out in the
[LAI4EO Collaboration Agreement](https://drive.google.com/file/d/1-e-KTbwJrrcchIktZkSxD6IvpJf48EwF/view), and you may withdraw at any time by email.

New to LAI4EO? The
[Letter of Invitation](https://drive.google.com/file/d/1Bk0W11YTykSF11Pzo3vyOdw_VJ1Akv9i/view)
is the one-page version of what follows. It is the document to forward to a
colleague or a head of department.

{% capture col1 %}

### What you get

- You keep ownership. No transfer of data, intellectual property or control.
- Your group is named as a Consortium member on this site, in the Data Paper, and in
  every subsequent release.
- Early access to the full harmonised database, before the Data Paper is published.
- We do the harmonising, keeping your own quality flags and a link back to your
  original record.
- Co-authorship case by case for substantial datasets, and for anyone who helps
  compile, curate, analyse or write.

{% endcapture %}

{% capture col2 %}

### What we ask

- Be reachable by email, so we can ask you about your data and interpret it correctly.
  This is the main commitment.
- Deposit your dataset on Zenodo under CC BY 4.0 or CC BY-NC 4.0.
- Check your institutional, funder and national requirements before sharing.
- Observe the embargo below, and keep the full database inside the Consortium.

{% endcapture %}

{% include cols.html col1=col1 col2=col2 %}

### How to join

1. **Tell us what you hold.** The form below asks for a short description: which crops
   and instruments, and roughly how many campaigns. A single season counts.
2. **Deposit your dataset on Zenodo** under CC BY 4.0 or CC BY-NC 4.0, and submit it to
   the LAI4EO community. It stays yours, under your names.
3. **We harmonise it** to the ESU schema and send it back to you. Nothing scientifically
   meaningful changes without your agreement.
4. **You are a member.** Your group is listed on the Team page and you get access to the
   full database.

{% capture embargo %}
**On the embargo.** Until the Consortium's first Data Paper has been published online,
members agree not to publish or publicly present any analysis that draws on data from
two or more contributors to the database. Analyses based solely on your own contributed
dataset are unrestricted, at any time.
{% endcapture %}

{% include alert.html type="info" content=embargo %}

<div class="hero-buttons">
  {%
    include button.html
    link="https://forms.gle/HgwCA3h278ANHPjz8"
    text="Open the contribution form"
    icon="fa-solid fa-pen-to-square"
    tooltip="A short Google Form - step 1 above"
  %}
  {%
    include button.html
    link="mailto:lai4eo@umd.edu"
    text="Email the Core Team"
    icon="fa-solid fa-envelope"
    style="bare"
  %}
</div>

{% include section.html %}

## Who we are

LAI4EO was established by NASA Harvest and CNR-IREA, and is also part of [GEOGLAM](https://www.geoglam.org/research-development/)'s
in-situ and Essential Agricultural Variables research and development. It runs without funding or
administrative structure, and is open to any group willing to share data.

The institutions below host the Core Team, who maintain the harmonised database. They are
not the list of contributing groups. Any group that shares a dataset becomes a
Consortium member, and that list grows with every release.

{% include institutions.html %}

{%
  include button.html
  link="team"
  text="Meet the Core Team"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}
