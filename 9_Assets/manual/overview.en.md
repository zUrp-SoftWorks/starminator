## From frame to stack

For each frame, the pixels stay integers all the way:

1. **Calibrate**: subtract the dark, or else the bias; divide by the flat.
2. **Hot pixels**: replaced from their neighbours of the same colour.
3. **Debayer**: Malvar (full resolution) or superpixel (4 photosites make 1 pixel).
4. **Measure the sky**: its level and its noise.
5. **Find the stars**: whatever rises above 6 times the noise, 1,000 at most, recentred.
6. **Align** to the reference: at least 25 stars in common and at most half a pixel of error, or the frame is rejected. Rotation, scale, and perspective if the stars prove it.
7. **Normalise**: brightness, sky level and sky gradient are all matched to those of a single frame.
8. **Weight** by noise and brightness: a frame shot through haze or moonlight counts for less.
9. **Register**: each pixel of the stack is drawn from 16 pixels of the frame, each colour in its true place.
10. **Reject**, pixel by pixel, whatever strays more than 3 sigma; the first 15 frames are judged together.
11. **Stack**: the weighted mean.

On the side, without touching the stack: the width of the stars, and the position in the sky, solved once.

## From stack to image

The stack never changes: all of this happens on a copy. The interface is in French; the controls are given in brackets by their on-screen names, with a translation.

1. **Downsize** to the screen; not for the saved image.
2. **Remove the gradient**: a smooth surface that passes beneath the nebulae.
3. **Soften the edges**, where few frames overlap.
4. **Remove the diffraction spikes**, and set them aside.
5. **Remove the stars** listed in the Gaia catalogue; the hole is filled with the light around it. Whatever Gaia does not know stays: a supernova, for instance.
6. **Calm the grain**, on the starless image (*Lissage*: smoothing).
7. **Set the colours**: a Sun-like star turns white.
8. **Redraw the stars**, fine, with the brightness and colour given by Gaia (*Étoiles*: stars; *Étoiles faibles*: faint stars; *Aigrettes*: diffraction spikes).
9. **Hold back small bright objects**: a small planetary nebula does not burn out to white.
10. **Relief**: dark lanes and ridges (*Relief*: relief).
11. **Stretch**: a curve set from the image itself (*Ciel*: sky brightness; *Couleur*: colour).
12. **Set the black point** (*Noir*: black).

**Still counting in minutes?**
