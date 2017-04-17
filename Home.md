## DXF template files for printable panel underlayments to fit project boxes with transparent lids

### Create professional-looking projects with simple, common tools, and affordable boxes.

<img src="https://github.com/oelgern/box_underlays/wiki/images/summary.png" width="640">

---

# What

Ebay, AliExpress, and other online retailers offer quality electronic project enclosures with a transparent lid. The price of these enclosures start as low as 2 USD delivered to the US. The files in this repository are templates for the underlayments that fit the known available boxes.

<img src="https://github.com/oelgern/box_underlays/wiki/images/timer.jpg" width=320>

---

# Why

These enclosures can be used to make professional-looking projects with high-quality control panels that have printed legends and graphics using only inexpensive tools:

* Free and open-source software for design
* Inkjet or laser printer with cardstock paper
* Utility knife and permanent marker for trimming and finishing
* Hand drill and bit for all holes in lids 
  * For control, display, and connector components that use circular mounting holes--including panel-mounted potentiometers, pushbuttons, rotary encoders, switches, LEDs, phono jacks, barrel power sockets, XLR sockets, and banana jack sockets--and similar board-mounted components that extend through an enclosure 
  * For other display components--including LCD displays, 7-segment LED displays, and multi-segment bargraph LED displays--shims can be placed within the enclosure such that the components mounted on them are just under the enclosure and can be seen through a hole cut out of the underlayment.

<img src="https://github.com/oelgern/box_underlays/wiki/images/tools.jpg" width="320">

As long as all components in your project that a user needs to touch are mounted in or can protrude through circular holes, the tools seen here along with a computer, a printer, dxf editing software, and optionally tape are really all you need to make great looking panels for your project.

---

# Sizes

**Compatible and Cheap:**

| Outside dimensions              | Model Number                 | Marking       | Template Status | Printout Dimensions <sup>[1]</sup> | Observed Price <sup>[2]</sup> |
| ------------------------------- |:----------------------------:|:-------------:|:---------------:|:----------------------------------:| -----------------------------:|
| 63x58x35 mm                     | Unknown                      | None          | Not Tested      | 71.6x89.7 mm                       | 1.98                          |
| 83x58x33 mm <sup>[3]</sup>      | Unknown                      | None          | Tested          | 69.3x94.1 mm                       | 2.19                          |
| 83x81x56 mm                     | Unknown                      | None          | Not Tested      | 95.2x97.2 mm                       | 4.16                          |
| 85x58x33 mm <sup>[3]</sup>      | D7780                        | KH-F20        | Tested          | 69.3x94.1 mm                       | 1.44                          |
| 100x68x50 mm                    | D7782                        | KH-F4         | Not Tested      | 83.2x115.1 mm                      | 2.22                          |
| 115x90x55 mm                    | D7783                        | KH-F3         | Not Tested      | 106.1x131.2 mm                     | 2.86                          |
| 120x120x90 mm                   | Unknown                      | None          | Not Tested      | 164.4x164.4 mm                     | 10.78                         |
| 158x90x60 mm                    | D14140                       | KH-F2         | Not Tested      | 117.4x185.1 mm                     | 4.13                          |
| 160x110x90 mm                   | D14143                       | None          | Not Tested      | 152.8x202.8 mm                     | 8.66                          |
| 160x160x90 mm                   | D14133                       | KH-F5         | Not Tested      | 205.4x205.4 mm                     | 8.98                          |
| 7.3x5.7x3.0 in                  | Jameco Valuepro 203-112F-1-R | Unknown       | Not Available   | Unknown                            | 19.80                         |
| 200x120x55 mm <sup>[4][5]</sup> | Unknown                      | None          | Not Tested      | 135.0x214.8                        | 12.63                         |
| 200x120x56 mm <sup>[5]</sup>    | Unknown                      | None          | Not Tested      | 135.0x214.8                        | 8.14                          |
| 200x120x75 mm <sup>[5]</sup>    | D7784                        | None          | Not Tested      | 135.0x214.8 mm                     | 6.89                          |
| 200x120x113 mm <sup>[5]</sup>   | Unknown                      | Unknown       | Not Available   | Unknown                            | 15.58                         |
| 230x150x85 mm <sup>[6]</sup>    | D14135                       | None          | Not Tested      | 170.6x250.4 mm                     | 11.06                         |
| 265x185x95 mm <sup>[6]</sup>    | D14134                       | None          | Not Tested      | 210.0x290.4 mm                     | 14.31                         |

Notes:  
1. **Printout Dimensions** doesn't include additional features on the **extra_hatches** layer.
2. USD, on either ebay or AliExpress, single quantity, shipped to US address, as of January 2017.  
3. Identical dimensions for enclosures marketed as two different sizes. In addition to not having a marking identifier, the "83x58x33 mm" sample does not have a circular injection mold flash point in the center of the lid whereas the "85x58x33 mm" sample does.  
4. Appears to be same enclosure as the 200x120x56 mm.  
5. While the screw holes are in slightly different positions, and the seal channel is a different size, multiple enclosures with 200x120 mm sized lids appear to identical lid insets, so that the template would also be identical. Those without "Not Available" template status have been confirmed to require identical templates.  
6. Lid attached with six screws. See implications of this in Selection/Notes section.  

---

# How

While the process of making an underlayment is straightforward, it will help to be familiar with the entire process before starting as mistakes in the first step, making the customized dxf file, will carry through to all subsequent steps.

1. Modify dxf file corresponding to the enclosure size. Librecad was used to create the templates, but any application compatible with dxf files should work. Application-specific changes will likely be made for the following layers of the dxf file:

 * **holes** can be used to represent the outlines and/or centers of holes that need to be cut in the underlayment and lid.
 * **legend** can be used to represent printable text and symbols.
 * **controls** can be used to show non-printable panel elements that are not otherwise represented. These can include profiles of external elements such as control knobs and pushbutton bezels and the outline of physical parts under the panel. By including these elements one can get a better feel for spatial relationships between these elements and the other project features.
 * **axes** is used for points of reference--corners of rectangles, centers and/or tangents of arcs/circles, etc). The existing axes are used to construct the **outline** layer and will probably not need to be changed. Additionally, axes can be used to represent things such as centers of holes and knobs and corners of rectangular LCD modules or 7-segment LED modules.

 Application-specific changes will likely not be requried for the following layers:

 * **bare_hatch** is the background color (default is black) and extends to the limits of what is used for the underlayment. The default color of black can be changed if desired.
 * **outline** is used to construct the **bare_hatch** layer.
 * **bare_creases** is used for lines to indicate where one scores the cardstock to aid in bending it where appropriate.
 * **extra_hatches** is used for additional features that need to be printed separately. This includes lid side pylon covers for lids that use six screws.
 * **extra_outline** is used to construct the **extra_hatches** layer.

 <img src="https://github.com/oelgern/box_underlays/wiki/images/raw_panel.png" width="320">

2. Print the underlayment on cardstock using no scaling. If using the above layer scheme, enable the **bare_hatch**, **bare_creases**, **holes**, and **legend** layers when printing. Exporting to pdf may aid in portability and avoiding scaling issues.

3. Using a utility knife and a straight edge where appropriate, cut along the outlines of the underlayment and the controls.

 <img src="https://github.com/oelgern/box_underlays/wiki/images/cutting.jpg" width="320">

4. Using a utility knife and a straight edge score, but do not sever, the crease lines.

5. Bend the underlayment along the creases.

 <img src="https://github.com/oelgern/box_underlays/wiki/images/folding.jpg" width="320">

6. Using a permanent marker fill the white creases and cover the edges to match the background color.

 <img src="https://github.com/oelgern/box_underlays/wiki/images/finishing.jpg" width="320">

7. Drill the appropriate holes in the enclosure lid. Making an extra underlayment and/or installing the underlayment may assist with positioning of the holes when drilling. Making a smaller pilot hole in the lid first will usually help position the holes more accurately.

8. Tuck the underlayment into the lid and, optionally tape the tabs so that the flaps are against the inside sides of the enclosure lid.

 <img src="https://github.com/oelgern/box_underlays/wiki/images/taping.jpg" width="320">

---

# Examples

### Constructed Examples

<img src="https://github.com/oelgern/box_underlays/wiki/images/controller.jpg" width="480">

85x58x33 mm enclosure:

 * Rotary encoder with 44 mm diameter control knob

---

<img src="https://github.com/oelgern/box_underlays/wiki/images/calculator.jpg" width="640">

200x120x75 mm enclosure:

 * Row of 6 * 1.0" 7-segment LED display digits
 * Row of 2 * 1.8" 7-segment LED display digits
 * Illuminated pushbutton with 44 mm diameter bezel; standard 1 1/8" arcade mount hole; small hole for tab that prevents rotation
 * Rotary encoder with 44 mm diameter control knob

---

<img src="https://github.com/oelgern/box_underlays/wiki/images/timer.jpg" width="480">

168x135x80 mm enclosure (no longer easily sourced; no template available):

 * Qty 5 banana jack sockets
 * 4 line by 20 character LCD character display
 * 2 row by 3 column standard arcade pushbutton matrix

---

### Untested Examples

<img src="https://github.com/oelgern/box_underlays/wiki/images/63x58x35_example.png" width="480">

63x58x35 mm enclosure

---

<img src="https://github.com/oelgern/box_underlays/wiki/images/85x58x33_example.png" width="480">

85x58x33 mm enclosure

---

<img src="https://github.com/oelgern/box_underlays/wiki/images/100x68x50_example.png" width="480">

100x68x50 mm enclosure

---

<img src="https://github.com/oelgern/box_underlays/wiki/images/115x90x55_example.png" width="480">

115x90x55 mm enclosure

---

<img src="https://github.com/oelgern/box_underlays/wiki/images/158x90x60_example.png" width="480">

158x90x60 mm enclosure

---

<img src="https://github.com/oelgern/box_underlays/wiki/images/230x150x85_example.png" width="480">

230x150x85 mm enclosure

---

# Additional Details

The boxes used to date have no mounting tabs protruding from their cuboid in shape. There are additional boxes available that have mounting tabs attached. To date, these latter type have not been tested by the author.

Also, all found boxes in the "Compatible and Cheap" table have a beige body, a screw for each corner of the lid, and include a white sealing gasket. Larger boxes have six screws (think layout of pool table pockets)--the area around these extra screw holes will require an extra, separate strip of appropriately colored cardstock to maintain a consistent look around the edge. These extra strips can be found in the **extra_hatches** layer.

Most boxes are marketed as "waterproof". Only some boxes are marketed as "clear" or "transparent"--be sure to examine advertising pictures as there are versions of these boxes with opaque lids. All boxes must actually have a transparent top to be compatible with the underlayments.

Additionally, most boxes have a circular injection mold flash point. This flash is maybe 2-3 mm diameter and located in the center of the lid. Some of the larger boxes' lids also have eject pin marks. Most of these can be removed with a fair bit of sanding and polishing.

Many additional sizes are available in addition to those listed above. Only "particularly affordable" (based on price/size) and "abundantly available" (based on number of sellers) sizes have been listed in the "Compatible and Cheap" table above. The following sizes have been observed in limited availability:

**Additional known boxes that appear to be compatible, but each has only one or two available sources:**

| Outside dimensions <sup>[1]</sup> | Model Number | Marking | Template Status | Printout Dimensions |
| --------------------------------- |:------------:|:-------:|:---------------:|:-------------------:|
| 95x65x55 mm                       | Unknown      | Unknown | Not Available   | Unknown             |
| 100x100x75 mm                     | Unknown      | Unknown | Not Available   | Unknown             |
| 102x72x62 mm                      | Unknown      | Unknown | Not Available   | Unknown             |
| 110x80x45 mm                      | Unknown      | Unknown | Not Available   | Unknown             |
| 110x80x70 mm                      | Unknown      | Unknown | Not Available   | Unknown             |
| 125x125x75 mm                     | Unknown      | Unknown | Not Available   | Unknown             |
| 125x125x100 mm                    | Unknown      | Unknown | Not Available   | Unknown             |
| 130x80x70 mm                      | Unknown      | Unknown | Not Available   | Unknown             |
| 130x80x85 mm                      | Unknown      | Unknown | Not Available   | Unknown             |
| 160x80x55 mm                      | Unknown      | Unknown | Not Available   | Unknown             |
| 180x80x70 mm                      | Unknown      | Unknown | Not Available   | Unknown             |
| 192x188x100 mm                    | Unknown      | Unknown | Not Available   | Unknown             |
| 195x111x74 mm                     | Unknown      | Unknown | Not Available   | Unknown             |
| 240x160x90 mm                     | Unknown      | Unknown | Not Available   | Unknown             |
| 250x80x88 mm                      | Unknown      | Unknown | Not Available   | Unknown             |
| 263x182x60 mm <sup>[2]</sup>      | Unknown      | Unknown | Not Available   | Unknown             |
| 263x185x60 mm <sup>[2]</sup>      | Unknown      | Unknown | Not Available   | Unknown             |

Notes:  
1. To find, search ebay. E.g., for the 96x65x55 mm, type "95 65 55 box" in ebay's search box.  
2. 263x182x60 mm and 263x185x60 mm enclosures appear to be the same enclosure.  

---

# Contributing

Edits for existing templates and additional templates for additional boxes are welcome. The two tables--table of widely available boxes and table of not widely available boxes--can be combined if it makes sense. If there are other sources for additional compatible boxes, the sourcing and identification information should be provided if available.

# New Template Procedure

The author has no CAD experience and offers the following procedure only as an encouragement to others that have no experience. This procedure uses LibreCAD, but any CAD software should suffice as the elements in the templates are simple.

1. Using pencil and paper, sketch a rough outline of what the template is going to look like. Include in the sketch the portions that will cover the edges of the underside of the lid and portions of those edges that curve and bend around the corners. Also include a tab (5 mm width seems to be enough) to overlap the edge corner to tape to the adjacent edge side. Having this initial rough outline will help in knowing which measurments to take.

2. Using dial calipers, measure the inside distances of the underside of the lid. Measurements between all parallel surfaces should be recorded, along with radii of arcs. Also, the depth of the inside portion of the lid should be recorded. As there may be a few thousandths of an inch difference between one feature and another symmetrical feature, measure in multiple places and err on the side of choosing measurements that will result in smaller underlayment features.

3. If the dial calipers used display imperial units, the recorded dimensions should be converted to millimeters, as more components seem to be specified in metric units.

4. Using distances recorded calculate the coordinates of each corner, each center of arc, and each arc limit and add the grid of axes to the sketch noting the calculated x and y coordinates relative to a (0, 0) origin at the lower left corner of the lid. As there may be slight differences due to non-square faces and measuring errors, check that the sum of all portion dimensions add up to the expected overall dimension values. If adjustments need to be made err on the side of making an underlayment feature smaller.

5. Make a copy of the **empty_layers.dxf** and name it appropriately. The standard so far has the greater lid face dimension followed by the lesser lid face dimension followed by the total depth of enclosure. E.g.: **63x58x35.dxf**

6. Using the CAD application add the calculated axes' values to the **axes** layer.

7. Use the appropriate axes to add the lines and arcs that make up the outline of the underlayment to the **outline** layer.

8. Hide all layers except the **outline** layer, select all elements, and add a solid fill hatch to the **bare_hatch** layer.

9. Use the appropriate axes to add the lines that comprise the creases to the **bare_creases** layer.

10. If extra features--including lid side pylon covers for lids that use six screws--need to be printed separately, add those to the **extra_hatches** and **extra_outline** layers as appropriate.

11. Save the dxf file and be sure to share your new template--contact the repository author if you need help with this.
