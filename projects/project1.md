---
layout: page
title: "Research"
description: "Physical chemistry / Materials science / Machine learning"
header-img: "img/lms/gb.jpg"
category: projs
---

<style>
  .research-card {
    border: 1px solid #e0e0e0;
    border-radius: 8px;
    background: #fff;
    margin: 0 0 24px;
  }
  .research-card > summary {
    list-style: none;
    cursor: pointer;
    padding: 18px 22px 22px;
  }
  .research-card > summary::-webkit-details-marker { display: none; }
  .research-card > summary:focus-visible {
    outline: 2px solid #0085a1;
    outline-offset: 4px;
    border-radius: 8px;
  }
  .research-card > summary h2 {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin: 0 0 14px;
    font-size: 24px;
  }
  .research-card > summary h2::after {
    content: "+";
    font-size: 30px;
    font-weight: 300;
    color: #808080;
    margin-left: 16px;
    line-height: 1;
  }
  .research-card[open] > summary h2::after { content: "\2212"; }
  .research-card > summary:hover h2,
  .research-card > summary h2:hover { color: #0085a1; }
  .research-card > summary img {
    display: block;
    height: auto;
    max-width: 100%;
    margin: 0 auto;
  }
  .research-text {
    background: #f7f7f7;
    border-left: 4px solid #0085a1;
    border-radius: 4px;
    padding: 20px 24px;
    margin: 0 22px 22px;
  }
  @media (max-width: 600px) {
    .research-card > summary { padding: 14px 14px 18px; }
    .research-text { margin: 0 14px 14px; padding: 16px; }
    .research-card > summary h2 { font-size: 20px; }
  }
</style>


<details class="research-card" id="freedom-of-design">
  <summary>
    <h2>"Freedom of design" in chemical spaces</h2>
    <img src="{{ site.url }}/img/research/tp3/fod.png" alt="Freedom of design in molecular property space" style="width: 500px; max-width: 100%;"/>
  </summary>
  <div class="research-text" markdown="1">

Comprehensive analyses of large datasets are crucial for determining structure-property and property-property relationships of organic molecules. Recently, I exhaustively examined QM7-X dataset, finding an intrinsic <a href="https://pubs.rsc.org/en/content/articlelanding/2023/sc/d3sc03598k" target="_blank" style="color: blue;">“freedom of design”</a> in the molecular property space spanned by small organic molecules, and uncovering molecular design rules that follow physical and chemical intuition. These insights were later used to the successful implementation of a generative framework using variational autoencoders (known as the <a href="https://www.nature.com/articles/s41467-024-50401-1" target="_blank" style="color: blue;">QIM model</a>), which allowed to map QM properties to 3D structures for small molecules.

More recently, we developed <a href="https://arxiv.org/abs/2609.16527" target="_blank" style="color: blue;">QALPA</a> (Quantum-Aware Learning for Property-Space Augmentation), a framework that steers a property-conditioned diffusion model through chemical space with quantum-mechanical feedback. Users define a trajectory through QM property space, and QALPA generates molecules at targets planned by kernel density estimation, verifies them with QM calculations, and fine-tunes the model on the verified molecules at each iteration. The code is available in the <a href="https://github.com/lmedranos/qalpa" target="_blank" style="color: blue;">QALPA Github repository</a>.

  </div>
</details>

<details class="research-card" id="admet-prediction">
  <summary>
    <h2>Property prediction in Drug Discovery</h2>
    <img src="{{ site.url }}/img/research/tp4/qued.png" alt="QUED framework" style="width: 400px; max-width: 100%;"/>
  </summary>
  <div class="research-text" markdown="1">

A central challenge in computer-aided drug discovery is the identification of molecular descriptors that can effectively capture both geometric- and electronic structure-derived features, enabling the development of reliable and interpretable predictive models. While numerous descriptors focusing solely on structural characteristics have been recently proposed, improvements in model accuracy often come at the cost of increased computational demands, thereby restricting their practical applicability. To address this challenge, we have developed the <a href="https://chemrxiv.org/engage/chemrxiv/article-details/68c61dd73e708a7649eb1250" target="_blank" style="color: blue;">“QUantum Electronic Descriptor” (QUED) framework</a>, which integrates both structural and electronic data of molecules to develop ML regression models for property prediction (see <a href="https://github.com/lmedranos/QUED" target="_blank" style="color: blue;">QUED Github repository</a>).

Subsequently, our preprint <a href="https://chemrxiv.org/doi/abs/10.26434/chemrxiv.15010245/v1" target="_blank" style="color: blue;">“From Vacuum Geometry to Solution-Phase Electronic Properties and Thermodynamics via Equivariant Neural Networks”</a> extends this approach to solution-phase properties. Equivariant neural networks predict solution-phase QM properties of drug-like molecules in implicit water directly from gas-phase geometries, without solvent-specific optimizations or calculations. These descriptors feed QUEDSol, a simple quadratic regression model that predicts hydration free energies with state-of-the-art accuracy on the FlexiSol benchmark. The code is available in the <a href="https://github.com/mathilfiker/quedsol" target="_blank" style="color: blue;">QUEDSol Github repository</a>.

  </div>
</details>


<details class="research-card" id="equidtb">
  <summary>
    <h2>EquiDTB: Augmenting DFTB with machine learning</h2>
    <img src="{{ site.url }}/img/research/tp1/equidtb2.png" alt="EquiDTB model overview" style="width: 600px; max-width: 100%;"/>
  </summary>
  <div class="research-text" markdown="1">

Density functional tight-binding (DFTB) method is a semi-empirical method that provides access to electronic, structural, and vibrational properties of large and complex molecules requiring only a fraction of the computational cost of density functional theory methods. <a href="https://chemrxiv.org/engage/chemrxiv/article-details/68095e1d927d1c2e667c750a" target="_blank" style="color: blue;">EquiDTB model</a> has improved the accuracy of DFTB3 method, achieving hybrid DFT-PBE0 level, by replacing the standard pairwise repulsive potentials with many-body equivariant neural network potentials. I have created the <a href="https://github.com/lmedranos/EquiDTB" target="_blank" style="color: blue;">EquiDTB Github repository</a> where you can find the NN potentials and scripts to run simulations of molecular systems.

Two models are currently available. **EquiDTB25** is trained on about 4.1 million conformations of small, neutral, closed-shell organic molecules from QM7-X and covers H, C, N and O (<a href="https://pubs.rsc.org/cp/article/28/6/3949/920072/Advancing-density-functional-tight-binding-method" target="_blank" style="color: blue;">Phys. Chem. Chem. Phys. 28, 3949 (2026)</a>). **EquiDTB26** (recommended) is trained on about 5.7 million conformations from the QCML dataset, extends the coverage to Na, P, S and Cl, and gives lower force errors (<a href="https://arxiv.org/abs/2609.16527" target="_blank" style="color: blue;">arXiv:2609.16527</a>). Both models are built with MACE and reproduce PBE0+MBD level energies and forces on top of DFTB3/3ob.

  </div>
</details>


<details class="research-card" id="quantum-mechanical-datasets">
  <summary>
    <h2>Quantum-mechanical datasets for molecular modeling</h2>
    <img src="{{ site.url }}/img/research/tp2/aqm.png" alt="Quantum-mechanical benchmark datasets" style="width: 500px; max-width: 100%;"/>
  </summary>
  <div class="research-text" markdown="1">

Implementing robust pipelines for generating comprehensive and highly accurate QM datasets of drug-like molecules/biomolecules is of crucial relevance for the development of reliable AI models. During the last years, I contributed to the generation, curation, formatting, and analysis of extensive benchmark datasets of organic molecules such as <a href="https://www.nature.com/articles/s41597-021-00812-2" target="_blank" style="color: blue;">QM7-X</a>, <a href="https://www.nature.com/articles/s41597-024-03521-8" target="_blank" style="color: blue;">Aquamarine</a>, <a href="https://www.science.org/doi/full/10.1126/sciadv.adn4397" target="_blank" style="color: blue;">GEMS</a>, <a href="https://www.nature.com/articles/s41467-025-63587-9" target="_blank" style="color: blue;">QUID</a>, and <a href="https://www.nature.com/articles/s41597-025-04616-6" target="_blank" style="color: blue;">MORE-Q</a>. More details about these datasets can be found in the associated publications.

  </div>
</details>

<details class="research-card" id="transport-low-dimensional-materials">
  <summary>
    <h2>Transport in low-dimensional materials</h2>
    <img src="{{ site.url }}/img/research/tp5/topic5.png" alt="Thermal transport in low-dimensional materials" style="width: 500px; max-width: 100%;"/>
  </summary>
  <div class="research-text" markdown="1">

A key step toward improving thermal energy harvesting is the development of atomistic design strategies for smart nanodevices and nanomaterials. Achieving this will require combining computationally efficient atomistic methods with both quantum- and classical-transport approaches. In this regard, we have employed nonequilibrium molecular dynamics (NEMD) simulations to investigate the influence of heat flux asymmetries in thermodynamic properties. Moreover, to address quantum ballistic thermal transport in nanoscale systems, we implemented a nonequillibrium Green’s functions (NEGF) treatment of transport combined with a density-functional tight-binding method (known as the <a href="https://www.mdpi.com/1099-4300/21/8/735" target="_blank" style="color: blue;">PHONON tool</a> in the DFTB+ code).

  </div>
</details>
