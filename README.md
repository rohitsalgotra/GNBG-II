# GNBG-II Numerical Global Optimization Competition

GNBG-II comprises 24 continuous numerical optimization problems for the GECCO and IEEE CEC 2025 competitions. The suite uses configurable GNBG landscapes to examine optimizer responses to modality, ruggedness, asymmetry, conditioning, variable interactions, basin linearity and deceptiveness.

Each problem is evaluated over 31 independent runs. Performance is assessed using average absolute error, function evaluations to an absolute error below 10^-8, and success rate. Algorithm settings remain consistent across instances, which must be treated as black boxes.

## Benchmark functions

| Functions | Category | Maximum evaluations per run |
| --- | --- | --- |
| F1–F6 | Unimodal instances | 500,000 |
| F7–F15 | Single-component multimodal instances | 500,000 |
| F16–F24 | Multi-component multimodal instances | 1,000,000 |

The MATLAB, Python and C++ benchmark implementations provide the function definitions and instance parameters: https://github.com/rohitsalgotra/GNBG-II

## References

Please cite both papers when using this suite:

Amir H Gandomi; Mohammad Nabi Omidvar; Rohit Salgotra; Kalyanmoy Deb. 2023. A Generalized and Configurable Benchmark Generator for Continuous Unconstrained Numerical Optimization. arXiv preprint arXiv:2312.07083.

```bibtex
@article{gandomi2023generalized,
  title={A Generalized and Configurable Benchmark Generator for Continuous Unconstrained Numerical Optimization},
  author={Gandomi, Amir H and Omidvar, Mohammad Nabi and Salgotra, Rohit and Deb, Kalyanmoy},
  journal={arXiv preprint arXiv:2312.07083},
  year={2023}
}
```

Rohit Salgotra; Amir H Gandomi; Kalyanmoy Deb. 2025. Numerical Global Optimization Competition on GNBG-II generated Test Suite. Proceedings of the Genetic and Evolutionary Computation Conference Companion, pp. 107–108.

```bibtex
@inproceedings{salgotra2025numerical,
  title={Numerical Global Optimization Competition on GNBG-II generated Test Suite},
  author={Salgotra, Rohit and Gandomi, Amir H and Deb, Kalyanmoy},
  booktitle={Proceedings of the Genetic and Evolutionary Computation Conference Companion},
  pages={107--108},
  year={2025}
}
```

Citation downloads in BibTeX, RIS, EndNote tagged, CSL JSON and plain text are available in the website's citation section and the downloads folder.

Contact: nicresearchgroup@gmail.com
