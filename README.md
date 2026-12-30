# Hiding Messages in Images Using Edge Detection

Steganography that writes a message into the **edge pixels** of an image, using a Canny edge detector implemented step by step with NumPy.

## How it works

1. **Edge detection (Canny):** grayscale conversion, Gaussian blur, Sobel gradients, non-maximum suppression, double thresholding and hysteresis.
2. **Embedding (LSB):** each bit of the message replaces the least significant bit of an edge pixel.
3. **Extraction:** edges are computed with the least significant bits cleared, so the same pixel positions are recovered.

## Project structure

```
├── edge_detection_steganography.ipynb
├── img/              # input images
├── n-m-sup.png       # non-maximum suppression diagram
├── lsb.png           # LSB diagram
└── README.md
```

## Getting started

```bash
pip install numpy matplotlib scikit-image jupyter
jupyter notebook edge_detection_steganography.ipynb
```

## Limitations

- This is an educational project: the message is hidden, not encrypted.
- The message length must be known to extract it.
- Only Latin-1 characters are supported.
- The output must be saved in a lossless format such as PNG; JPEG compression would destroy the message.
- Resistance to steganalysis has not been evaluated.

## Reference

P. M. Méndez Naranjo, H. M. Villa Yánez and A. S. Cisneros Barahona, *Nuevo algoritmo para la detección de bordes en imágenes para esteganografía*, MASKANA, CEDIA 2017, TIC.EC Scientific Track 17.

## Author

Giulia López Maldonado · [@giulia-lm](https://github.com/giulia-lm)
