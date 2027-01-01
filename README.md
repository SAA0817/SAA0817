<h1 align="center">Junqi Mao</h1>

<p align="center">
  <strong>M.S. in Computer Science · NYU Courant</strong><br>
  B.S. in Statistics · Shandong University
</p>

<p align="center">
  <a href="#recent-research">Research</a> &nbsp;·&nbsp;
  <a href="#selected-software">Software</a> &nbsp;·&nbsp;
  <a href="#algorithms-and-competitive-programming">Algorithms</a> &nbsp;·&nbsp;
  <a href="https://codeforces.com/profile/SAA0817">Codeforces</a> &nbsp;·&nbsp;
  <a href="mailto:saamaojunqi@gmail.com">Email</a>
</p>

I’m a master’s student at NYU Courant working on **model interpretability and computer vision**. I’m especially interested in the gap between what a model can recognize and what actually changes its predictions.

## Recent research

### [Color steering in Qwen2-VL](https://github.com/SAA0817/sae-color-steering)

If a feature reliably detects red, can turning it up make the model say “red”? I tested color features from six sparse autoencoders trained with different random seeds. In the final test, **1,703 of 1,720** matched-norm interventions raised the target color’s share, yet **0 changed an answer**. Recoloring the object itself changed the answer in all 120 scenes.

[Report](https://github.com/SAA0817/sae-color-steering/tree/main/docs/report) · [PDF](https://github.com/SAA0817/sae-color-steering/blob/main/docs/report/Junqi_Mao_Color_Features_Revised.pdf) · [Reproduce the analysis](https://github.com/SAA0817/sae-color-steering/blob/main/docs/reproduction.md) · [中文解读](https://github.com/SAA0817/sae-color-steering/blob/main/SAE-Final/README.md)

### [Explanation-guided model repair](https://github.com/SAA0817/model-repair)

Given just four mistakes to correct, should they all come from the same setting? I tested this on a CLIP-based cat–dog classifier using MetaShift. With greedy sparse edits, splitting the examples across two settings helped slightly on photos with beds and hurt slightly on photos with cars. **Neither strategy had a clear average advantage.**

[Report](https://github.com/SAA0817/model-repair/tree/main/docs/report) · [PDF](https://github.com/SAA0817/model-repair/blob/main/docs/report/Junqi_Mao_Model_Repair_Revised.pdf) · [Reproduce the analysis](https://github.com/SAA0817/model-repair/blob/main/docs/reproduction.md) · [中文解读](https://github.com/SAA0817/model-repair/blob/main/Repair-Final/README.md)

## Selected software

### [Pick Any Card for ROUNDS](https://github.com/SAA0817/ROUNDS-PickAnyCard)

A C#/.NET BepInEx multiplayer mod for *ROUNDS* that lets players pick any card from the full deck and configure custom 5–20 round matches, shipped with Windows and Thunderstore bundles via [GitHub Releases](https://github.com/SAA0817/ROUNDS-PickAnyCard/releases).

## Algorithms and competitive programming

I won **two ICPC regional silver medals**, reached **Candidate Master** on [Codeforces](https://codeforces.com/profile/SAA0817) (max rating **1943**), and taught six sessions on competitive programming. I still enjoy finding ways to turn a tricky problem into a graph problem.

In my [maximum flow report](https://github.com/SAA0817/Optimizing-Network-Maximum-Flow-Algorithms-and-Problem-Reduction/blob/main/network%20flow.pdf) ([repository](https://github.com/SAA0817/Optimizing-Network-Maximum-Flow-Algorithms-and-Problem-Reduction)), I compared augmenting-path and preflow-push algorithms, analyzed a budget modification to reduce back-and-forth flow pushes in HLPP, and summarized four graph-reduction paradigms.

## Earlier work

- **Hot subdwarf detection** — I compared an SE-ResNet with an SVM for identifying hot subdwarf stars in LAMOST DR10 spectra.

---

Contact: [saamaojunqi@gmail.com](mailto:saamaojunqi@gmail.com) · [Codeforces](https://codeforces.com/profile/SAA0817)
