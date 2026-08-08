# Brain MRI Tumour Segmentation

A 10-hour hands-on seminar. You'll train a neural network to find brain tumours in real MRI scans —
and, more importantly, work out whether you can trust it.

Everything runs free in Google Colab. Nothing to install.

> Two expert radiologists, shown the same scan, agree on where the tumour is about **84%** of the time.
> So when your model scores 80%, is that bad? Keep asking that all week.

## Sessions

| | | |
|---|---|---|
| **01** | Look at the data before you touch a model | [Open in Colab](https://colab.research.google.com/drive/1jKzmIZSLgTami9KTYrmFxtsFmdYckBgF?usp=sharing) |
| **02** | Segmentation without deep learning, and the trap | [Open in Colab](https://colab.research.google.com/drive/1lBPYZJ2Y1oW3XONILGM2HLtcS9Mdaaty?usp=sharing) |
| **03** | Build a U-Net | [Open in Colab](https://colab.research.google.com/drive/18hwJZkGVPAW-C_M493HMo_nuNDzdh6oZ?usp=sharing) |
| **04** | Make it better, then break it | [Open in Colab](https://colab.research.google.com/drive/1EeY3a_4i5BSpeJapHcCIUDcQ5EMZh-UK?usp=sharing) |
| **05** | Capstone: ask your own question | [Open in Colab](https://colab.research.google.com/drive/1xIcMo4TkvLLTeatKaU02ZfRxpns97B6l?usp=sharing) |

Work through them in order — each session builds on the last, and Session 4 depends on a mistake
made in Session 3.

## Before you start

- **Sessions 3–5 need a GPU.** In Colab: *Runtime → Change runtime type → T4 GPU*. The notebooks
  will stop with a clear message if you forget.
- **Run the Setup cell first** in every notebook. It fetches the code and the dataset.
- **Colab wipes your files when it disconnects.** Download your trained model at the end of
  Session 3 if you want to keep it.
- Same code, run twice, gives slightly different numbers. That's normal — and it's part of what
  Session 4 is about.

## Data

110 patients with lower-grade glioma, from The Cancer Imaging Archive. Every tumour outline was
drawn by hand by a board-certified radiologist. About 3,900 slices.

Buda, Saha & Mazurowski (2019), *Association of genomic subtypes of lower-grade gliomas with shape
features automatically extracted by a deep learning algorithm*, Computers in Biology and Medicine.

For education only. Nothing here is a clinical tool.
