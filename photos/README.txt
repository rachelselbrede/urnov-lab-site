Photos for the site. Fyodor and eight team headshots are in; lab-group.jpg is still to come,
and campanile.jpg stands in for it until then.

  lab-group.jpg       the lab group photo. Landscape, at least 2400 px wide.
                      It is the first thing on the page: it fills the window with
                      "Urnov Lab" over its lower left, and is cropped to 4:5 on a
                      phone. campanile.jpg holds the space until it exists.

  campanile.jpg       the stand-in: "Sather Tower" by Graham, Wikimedia Commons,
                      CC BY-SA 2.0, resized to 2400 px wide. The page credits it
                      while it shows. Delete it once lab-group.jpg is in, if you like.

  fyodor-urnov.jpg    the PI portrait. Portrait orientation, 4:5, about 600 px wide.
                      index.html already points at this filename, so the portrait
                      fills in as soon as the file is here.

  <first>-<last>.jpg  everyone else. Same shape. Add
                      data-photo="photos/<first>-<last>.jpg" to that person's <li>.

Until a file exists the page asks for it, gets a 404 and quietly keeps the
placeholder silhouette. That is the detection mechanism, not a fault.

Getting the files in, without a checkout: on github.com open this photos folder,
pick "Add file", then "Upload files", drop the JPEGs in and commit. Names have
to match exactly, lower case with a .jpg ending, because GitHub Pages treats
Fyodor-Urnov.JPG and fyodor-urnov.jpg as different files. The site is served
from main, so a file committed on another branch shows up once that branch is
merged.

The PI portrait on the UC Berkeley VC for Research faculty page is:

  https://vcresearch.berkeley.edu/sites/default/files/styles/faculty_photo_large/public/2024-08/Fyodor%20Urnov.7_0.jpg

It is saved here as fyodor-urnov.jpg, recompressed to about 90 KB.

That photo is landscape, about 2:1, and he stands right of centre. The portrait
frame is 4:5, so it keeps a tall slice and throws the sides away. Left to itself
the slice comes from the middle of the frame and cuts him in half, so the PI card
carries data-focus="69% 40%" to move the slice right and centre him instead.

That number is an estimate made by eye and is meant to be nudged. Raise the first
percentage to move the crop right, lower it to move left; the second does the same
vertically. Reload and look. A photo that is already upright and centred needs no
data-focus at all.

Check with IGI communications before launch that the lab may reuse it, the same
way the partner logos need confirming.
