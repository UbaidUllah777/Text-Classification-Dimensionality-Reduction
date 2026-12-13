# Deceptive Opinion Spam Corpus v1.4

The original corpus is credited to Myle Ott, Yejin Choi, Claire Cardie, and Jeffrey T. Hancock, as named in the research references below. Rachael Tatman published the CSV distribution on Kaggle. Group 2 uses the corpus for a noncommercial academic project at Conestoga College. Group 2 did not create the corpus or modify the downloaded CSV. [Original corpus archive](https://myleott.com/op_spam_v1.4.zip) · [Kaggle distribution](https://www.kaggle.com/datasets/rtatman/deceptive-opinion-spam-corpus)

## Dataset license and notices

The original archive's `LICENSE` and README identify the corpus as licensed under **Creative Commons Attribution-NonCommercial-ShareAlike 3.0 Unported**. Retain the original attribution and license notices. The archive's license supplies the material as-is without warranties and contains the full disclaimer and limitation of liability. The archive contains the original notices. [Upstream license](https://creativecommons.org/licenses/by-nc-sa/3.0/) · [Upstream legal code and disclaimers](https://creativecommons.org/licenses/by-nc-sa/3.0/legalcode.en)

Kaggle's dataset metadata lists **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International** for the CSV distribution, current version 2. Section 4(b)(ii) of the upstream license permits distribution of an adaptation under a later version with the same license elements. Preserve attribution, license links, the notice of changes, and the warranty disclaimer when sharing the dataset. The material is supplied as-is and as-available under the applicable terms. These notices cover the dataset only. Project code and documentation have separate ownership and licensing. [Kaggle dataset metadata](https://www.kaggle.com/api/v1/datasets/view/rtatman/deceptive-opinion-spam-corpus) · [CSV distribution license](https://creativecommons.org/licenses/by-nc-sa/4.0/) · [CSV legal code and disclaimers](https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode.en)

## CSV provenance

The Kaggle distribution combines separate review text files into a five-column CSV containing the label, hotel, sentiment, collection source, and review text. All 1,600 records matched the original archive by those fields after accounting for the CSV distribution's substitution of single quotes for double quotes in review text. The substitution affected 305 reviews. The approved local file matched Kaggle's version 2 download byte for byte.

Approved SHA-256

```text
e98f9f9497fb9e056b7f5870b2fd551e706dcca8de3fd8269f9f1f0de71e3a77
```

## Research references

- Ott, M., Choi, Y., Cardie, C., and Hancock, J. T. (2011). [Finding Deceptive Opinion Spam by Any Stretch of the Imagination](https://aclanthology.org/P11-1032/).
- Ott, M., Cardie, C., and Hancock, J. T. (2013). [Negative Deceptive Opinion Spam](https://aclanthology.org/N13-1053/).
