<h1 align="center">Junqi Mao</h1>

<p align="center">
  <strong>M.S. in Computer Science · NYU Courant</strong><br>
  B.S. in Statistics · Shandong University
</p>

<p align="center">
  <a href="#recent-research">Research</a> &nbsp;·&nbsp;
  <a href="#algorithms-and-competitive-programming">Algorithms</a> &nbsp;·&nbsp;
  <a href="https://codeforces.com/profile/SAA0817">Codeforces</a>
</p>

I’m a master’s student at NYU Courant working on **model interpretability and computer vision**. I’m especially interested in the gap between what a model can recognize and what actually changes its predictions.

## Recent research

### [Color steering in Qwen2-VL](https://github.com/SAA0817/sae-color-steering)

If a feature reliably detects red, can turning it up make the model say “red”? I tested color features from six sparse autoencoders trained with different random seeds. In the final test, steering generally raised the target color’s score relative to the alternatives, yet **none of 1,720 matched-norm interventions changed an answer**. Recoloring the object itself changed the answer in all 120 scenes.

[Report](https://github.com/SAA0817/sae-color-steering/blob/main/SAE-Final/01_Submission/Junqi_Mao_SAE_Seed_Consistency_P4.pdf) · [Reproduce the analysis](https://github.com/SAA0817/sae-color-steering/blob/main/docs/reproduction.md) · [中文解读](https://github.com/SAA0817/sae-color-steering/blob/main/SAE-Final/README.md)

### [Explanation-guided model repair](https://github.com/SAA0817/model-repair)

Given just four mistakes to correct, should they all come from the same setting? I tested this on a CLIP-based cat–dog classifier using MetaShift. With greedy sparse edits, splitting the examples across two settings helped slightly on photos with beds and hurt slightly on photos with cars. **Neither strategy had a clear average advantage.**

[Report](https://github.com/SAA0817/model-repair/blob/main/Repair-Final/output/pdf/Junqi_Mao_Model_Repair_Final.pdf) · [Reproduce the analysis](https://github.com/SAA0817/model-repair/blob/main/docs/reproduction.md) · [中文解读](https://github.com/SAA0817/model-repair/blob/main/Repair-Final/README.md)

## Algorithms and competitive programming

I won **two ICPC regional silver medals** and taught six sessions on competitive programming. I still enjoy finding ways to turn a tricky problem into a graph problem.

In my [maximum flow project](https://github.com/SAA0817/Optimizing-Network-Maximum-Flow-Algorithms-and-Problem-Reduction), I implemented five algorithms in C++ and tested a way to keep neighboring vertices from repeatedly pushing flow back and forth in HLPP. [Read the report](https://github.com/SAA0817/Optimizing-Network-Maximum-Flow-Algorithms-and-Problem-Reduction/blob/main/network%20flow.pdf)

## Earlier work

- **Hot subdwarf detection** — I compared an SE-ResNet with an SVM for identifying hot subdwarf stars in LAMOST DR10 spectra.
- **[Medical image segmentation](https://aistudio.baidu.com/projectdetail/6569322)** — I used PaddleSeg to compare segmentation models on accuracy and inference speed.
