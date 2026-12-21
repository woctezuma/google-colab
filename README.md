# Google Colab

![Examples of generated Steam banners](https://raw.githubusercontent.com/wiki/woctezuma/google-colab/img/generated_banners.jpg)

The goal of these [Google Colab](https://colab.research.google.com/) notebooks is to learn the distribution of Steam banners and to sample new ones with a DCGAN.

## Usage

The notebooks form a pipeline:

1.  Run [`download_steam_banners.ipynb`][download_steam_banners] to download Steam banners.
    [![Open In Colab][colab-badge]][download_steam_banners]
2.  Optionally, pre-process the data with [`remove_duplicates.ipynb`][duplicate-removal], e.g. to remove duplicates.
    [![Open In Colab][colab-badge]][duplicate-removal]

    NB: this notebook is currently configured for Steam logos (640x360 PNG files in `original_steam_logos/`).
    Adapt its input settings (archive name, folders, image size and extension) to the banners downloaded in step 1.
3.  Run [`GAN.ipynb`][GAN] to train one of the suggested GANs, preferably DCGAN, to generate Steam banners.
    [![Open In Colab][colab-badge]][GAN]

## Requirements

The notebooks are designed to run on [Google Colab](https://colab.research.google.com/).
`GAN.ipynb` uses Keras, with weight files saved using the `.weights.h5` extension, as expected by recent Keras versions.

## Results

The dataset consists of 27,974 Steam banners with RGB channels, resized from 460x215 to 28x28 resolution.
For faster computations, the dataset is aggregated and stored as a NumPy structure (`.npy`) in a folder called `data/`.

NB: these results were obtained with the original settings (`header` 460x215 banners and 28x28 matrices).
The notebooks now default to `capsule_616x353` banners resized to 215x215, with 56x56 data matrices.

A DCGAN model was trained for 500,000 updates with a mini-batch size of 128, which is about 2,300 epochs.
After training, the generator and discriminator networks are stored as `.weights.h5` files in a folder called `checkpoints/`.

NB: A separate snapshot, `128x128.zip` (31,723 Steam banners saved as RGB `.jpg` files and resized to 128x128),
is also [provided](https://github.com/woctezuma/download-steam-banners-data). It comes from [another project](https://github.com/woctezuma/download-steam-banners) based on the Steam API instead of the SteamSpy API.
It is not used here due to Google Colab constraints (available RAM, and computation time before the hosted runtime is killed), but it could be used in future projects such as StyleGAN, for which image size is expected to have square proportions and to be a power of 2.

### Generated Steam banners

Results obtained with different numbers of iterations are shown [on the Wiki](https://github.com/woctezuma/google-colab/wiki).

A grid of generated Steam banners after 500,000 iterations: [4k display](https://github.com/woctezuma/google-colab/wiki/4k/500000_no_clip.jpg)
![Generated Steam banners after 500,000 iterations](https://github.com/woctezuma/google-colab/wiki/4k/500000.jpg)

### Real Steam banners

A grid of real Steam banners: [4k display](https://github.com/woctezuma/google-colab/wiki/4k/real_steam_banners_no_clip.jpg)
![Real Steam banners](https://github.com/woctezuma/google-colab/wiki/4k/real_steam_banners.jpg)

## References

-   [Goodfellow, Ian, et al. "Generative adversarial nets." Advances in neural information processing systems. 2014.](https://arxiv.org/abs/1406.2661)
-   [Radford, Alec, et al. "Unsupervised representation learning with deep convolutional generative adversarial networks." 2015.](https://arxiv.org/abs/1511.06434)
-   [Keras implementations of Generative Adversarial Networks (GAN)](https://github.com/eriklindernoren/Keras-GAN)
-   [Implementation of Deep Convolutional GAN](https://github.com/Newmu/dcgan_code)
-   [Image Completion with Deep Learning in TensorFlow, in 2016.](http://bamos.github.io/2016/08/09/deep-completion/)
-   StyleGAN2:
    -   [StyleGAN2](https://github.com/NVlabs/stylegan2)
    -   [Steam-StyleGAN2](https://github.com/woctezuma/steam-stylegan2)
-   StyleGAN:
    -   [StyleGAN1](https://github.com/NVlabs/stylegan)
    -   [Steam-StyleGAN1](https://github.com/woctezuma/steam-stylegan)

<!-- Definitions -->

[download_steam_banners]: <https://colab.research.google.com/github/woctezuma/google-colab/blob/master/download_steam_banners.ipynb>
[GAN]: <https://colab.research.google.com/github/woctezuma/google-colab/blob/master/GAN.ipynb>
[duplicate-removal]: <https://colab.research.google.com/github/woctezuma/google-colab/blob/master/remove_duplicates.ipynb>

[colab-badge]: <https://colab.research.google.com/assets/colab-badge.svg>
