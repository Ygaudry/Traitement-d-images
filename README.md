# Image Mosaic Generator
This project was developed as part of a university assignment. Its objective is to recreate an original image as a photo mosaic, using a database of smaller images.
The program transforms an original photograph into a mosaic composed of multiple small images, each selected according to its color similarity to a corresponding region of the original picture.

The image reconstruction process id divided into several steps:

1. The original image is divided into multiple smaller rectangular blocks.
2. For each block, the average RGB color is calculated to represent its overall color.
3. Each block is compared with the images stored in database. The average RGB color of each database image is calculated as well.
4. We identify in the database the image whose average color is closest to the average color of the original block
