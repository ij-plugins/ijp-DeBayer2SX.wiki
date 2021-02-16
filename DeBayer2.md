Convert a [Bayer pattern image][Bayer filter] to a color image.

Options:
* __Order of first row__ - indicate what is the first values in the first wow of the Bayer image. For instance, "R-G" indicates that the first pixel is red (R), the second is green (G).
* __Demosaicing type__ - what algorithm to use to build color image from Bayer patter image:
  - __DDFPD__ - published in: "Demosaicing with Directional Filtering and a Posteriori Decision", D. Menon, S. Andriani, and G. Calvagno, _IEEE Trans. Image Processing_, vol. 16 no. 1, Jan. 2007. Versions with and without refining are provided. Provides better reconstruction quality compared to original [Debayer plugin][DeBayer1], at the cost of slower speed
  - __Replication__ - from the original [Debayer plugin][DeBayer1]
  - __Bilinear__ - from the original [Debayer plugin][DeBayer1]
  - __Smooth Hue__ - from the original [Debayer plugin][DeBayer1]
  - __Adaptive Smooth Hue__ - Adaptive Smooth Hue algorithm (Edge detecting) from the original [Debayer plugin][DeBayer1]

[DeBayer1]: DeBayer1
[Bayer filter]: https://en.wikipedia.org/wiki/Bayer_filter