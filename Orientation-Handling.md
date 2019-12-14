![Orientation Handling](https://user-images.githubusercontent.com/49853088/70852945-9c70f980-1ecd-11ea-9bcf-eb8a89f15be0.png)

The OCR Engine does not do well on images which are skewed. To mitigate this problem, the engine has an in-built script and orientation recognition system. But this becomes difficult as well since engineering drawings have unstructured text portions. Therefore, an orientation handling function is needed to correct the image inputs. 

The `orient_image` function is used for this purpose. It returns a dictionary with filenames as keys and correctly oriented image objects as values.

## Aspect Ratio Handling
Engineering drawings' text observed are found to be in the portrait orientation for all of the samples. Therefore it can be concluded that the width of the image should always be less than the height of the image. A basic check for the same is carried out and the image is rotated if it is found that the height is more than the width.

## Script Recognition Handling
The `image_to_osd` function is carried out on the image. This gives us the engine's best guess at the script and the orientation of the sample. At this point, we expect the orientation to be either 180 degrees or 0 degrees since we are already in the portrait mode. If the orientation is 0 degrees, no further modification is needed and the image is labelled as being correctly oriented. If that is not the case however, an additional check is carried out. If the engine's confidence levels for both the image orientation and the image script are greater than two predefined thresholds, then the image is rotated 180 degrees, otherwise it is labelled as being correctly oriented.