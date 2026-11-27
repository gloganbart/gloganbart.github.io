---
layout: page
title: Projects
description: Data compilations and tools by G. Logan Bartholomew, including calculated triplet energies for common photocatalysts.
---

<p class="lede">Reference data and tools I've built and found useful. If you use one of these,
I'd be glad to hear about it.</p>

## Cheminformatic analysis of skeletal edits

A platform for quantifying how much each core-atom transformation expands the chemical space
reachable from a given library of heteroaromatics &mdash; a way of deciding which skeletal
editing methods are worth developing. Described in
*[J. Med. Chem.](https://pubs.acs.org/doi/abs/10.1021/acs.jmedchem.4c02839)* **2025**, *68*, 6027.

---

## Tabulated Triplet Energies

<p class="note">Click a column header to sort.</p>

A compilation of triplet energies for various commonly used photoredox catalysts and photosensitizers. This is also available as a [PDF]({{ site.url }}/pdfs/TripletEnergies_Calculated.pdf) and a [Spreadsheet]({{ site.url }}/pdfs/TripletEnergies_Calculated.xlsx).

These energies were calculated using the B3LYP-D3 density functional and cc-PVTZ(-f) basis set (with LACV3P** used for metals) and solvation corrections applied using the polarizable continuum model (benzene). Energies are reported in kcal/mol.

| Species                                              | ET (calculated) | ET (measured) |
|------------------------------------------------------|-----------------|---------------|
| [Ir(ppy)<sub>2</sub>(dtbpy)]PF<sub>6</sub>           | 49.0            | 49.2<sup>1</sup> |
| Ir(ppy)<sub>3</sub>                                  | 57.6            | 58.1<sup>1</sup> |
| Ir(CF<sub>2</sub>ppy)<sub>3</sub>                    | 56.6            | –               |
| [Ir(dFppy)<sub>2</sub>(dtbpy)]PF<sub>6</sub>         | 63.8            | –               |
| Ir(dFppy)<sub>3</sub>                                | 63.0            | 63.5<sup>1</sup> |
| [Ir(dF(Me)ppy)<sub>2</sub>(dtbpy)]PF<sub>6</sub>     | 64.7            | –               |
| [Ir(dF(CF<sub>3</sub>)ppy)<sub>2</sub>(dtbpy)]PF<sub>6</sub> | 60.4      | 61.7<sup>2</sup> |
| [Ir(dF(CF<sub>3</sub>)ppy)<sub>2</sub>(5,5'-dCF3bpy)]PF<sub>6</sub> | 58.9 | –               |
| [Ir(dF(CF<sub>3</sub>)ppy)<sub>2</sub>(4,4'-dCF3bpy)]PF<sub>6</sub> | 59.2 | –               |
| [Ir(dF(Me)ppy)<sub>2</sub>(4,4'-dCF3bpy)]PF<sub>6</sub> | 55.6       | –               |
| benzophenone                                         | 69.2            | 69.1<sup>3</sup> |
| thioxanthone                                         | 63.1            | 63.3<sup>3</sup> |
| 3,3’-F-TX                                            | 67.2            | 69.1<sup>4</sup> |
| 3,3’-MeO-TX                                          | 68.0            | 71.2<sup>4</sup> |
| 2,2’-MeO-TX                                          | 52.8            | 55.2<sup>4</sup> |
| [Ru(bpy)<sub>3</sub>]Cl<sub>2</sub>                  | 54.2            | 49.0<sup>3</sup> |
| [Ru(bpzy)<sub>3</sub>]Cl<sub>2</sub>                 | 45.2            | –               |
| [Ru(4,4’-dCF<sub>3</sub>bpy)<sub>3</sub>]Cl<sub>3</sub> | 53.8         | –               |


### References
<sup>1</sup> Glorius et. al, *Chem. Soc. Rev.* **2018**, *47*, 7190–7202

<sup>2</sup> Wenger et. al, *J. Am. Chem. Soc.* **2022**, *144*, 963–976

<sup>3</sup> Glorius et. al, *Chem* **2020**, *6*, 1888–1903

<sup>4</sup> Booker-Milburn et. al, *J. Am. Chem. Soc.* **2020**, *142*, 14947−14956
