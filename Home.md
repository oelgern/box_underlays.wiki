DXF template files for printable panel underlayments to fit project boxes with
 transparent lids.

#What

At e-bay, alliexpress, and other vendors one can purchase quality electronic project enclosures with a transparent lid. The price of these enclosures start as low as 2 USD delivered to the US. The files in this repository are templates for the underlayments that fit the known available boxes.

#Why

These project boxes can be used to make professional-looking projects with high-quality control panels that have printed legends and graphics using only inexpensive tools:

* The underlayments can be designed with free and open-source software.
* The underlayments can be printed with an inkjet or laser printer on cardstock paper.
* The underlayments can be cut to size with a utility knife and finished with a permanent marker.
* For control, display, and connector components that use circular mounting holes (including panel-mounted potentiometers, pushbuttons, rotary encoders, switches, LEDs, phono jacks, barrel power sockets, XLR sockets, and banna sockets) and similar board-mounted components that extend through an enclosure, holes can be cut in the enclosure lid using a hand drill.
* For rectangular (or irregular, but flat) shaped display components (including LCD displays, 7-segment LED displays, and multi-segment bargraph LED displays), they can be mounted using shimming so they are just under the enclosure lid, and an appropriate hole can be cut out of the underlayment.

#How

1. Modify dxf file layers corresponding to the enclosure size. Librecad was used to create the templates, but any application compatible with dxf files should work. The dxf files contain the following layers:
 * **holes** can be used to represent the circumference of holes that need to be cut in the underlayment.
 * **legend** can be used to represent printable text and symbols.
 * **controls** can be used to show non-printable panel elements that are not otherwise represented. These can include profiles of external elements such as control knobs. By including these elements one can get a better feel for spatial relationships between these elements and the other panel features.
 * **bare_hatch** is the background color (default is black) and extends to the limits of what is used for the underlayment. Other than the color, this layer will probably not need to be changed.
 * **bare_creases** is used for lines to indicate where one scores the cardstock to aid in bending it where appropriate. This layer will probably not need to be changed.
 * **outline** is used to construct the **bare_hatch** layer and will probably not need to be changed.
 * **axes** is used to construct the **outline** layer and will probably not need to be changed.
Print the underlayment on cardstock with no scaling. If using the above layer scheme, enable the **bare_hatch**, **bare_creases**, **holes**, and **legend** layers when printing. Exporting to pdf may aid in portability and avoiding scaling issues.

2. Using a utility knife and a straight edge where appropriate, cut the outline and controls lines.

3. Using a utility knife and a straight edge score, but do not completely cut, along the crease lines.

4. Bend the underlayment along the creases.

5. Using a permanent marker fill the creases and cover the edges to match the background color.

6. Drill the appropriate holes in the enclosure lid.

7. Tuck the underlayment into the lid and, optionally tape the tabs so that the flaps are against the inside sides of the enclosure lid.

#Examples


#Sizes

List of known boxes that appear to be useful:
Outside          Model/                       Underlay   Tested    Observed
 dimensions       marking                      available  underlay  price*
63x58x35 mm      Unknown/none                 Yes        No        1.98
83x58x33 mm      Unknown/unknown              No         N/A       2.19
83x81x56 mm      Unknown/unknown              No         N/A       4.66
85x58x33 mm      Unknown/KH-F20               Yes        Yes       1.66
100x68x50 mm     D7782?/KH-F4                 No         N/A       2.28
115x90x55 mm     D7783?/KH-F3                 No         N/A       3.19
120x120x90 mm    Unknown/unknown              No         N/A       10.78
158x90x60 mm     Unknown/KH-F2                Yes        N/A       4.13
160x110x90 mm    Unknown/unknown              No         N/A       8.78
160x160x90 mm    Unknown/unknown              No         N/A       8.98
7.3x5.7x3.0 in** Jameco Valuepro 203-112F-1-R No         N/A       19.80
200x120x56 mm    Unknown/unknown              No         N/A       10.48
200x120x75 mm    Unknown/unknown              No         N/A       7.57
200x120x113 mm   Unknown/unknown              No         N/A       15.58
230x150x85 mm    Unknown/unknown              No         N/A       11.06
265x185x95 mm    Unknown/unknown              No         N/A       15.98

*: e-bay, USD, delivered to US, qty 1; prices as of 2016-12-31; prices are for
    reference.
*: About 185x145x76 mm

#Selection/Notes

The boxes used to date are all strictly cuboid in shape. There are additional boxes available that have mounting tabs attached. To date, these latter type have not been tested by the author.

To date, all less expensive boxes found have a beige body, four screws (one foreach corner) for the lid, and include a white sealing gasket.

Most boxes are marketed as "waterproof". Only some boxes are marketed as "clear" or "transparent"--be sure to examine advertising pictures. All boxes must actually have a transparent top to be compatible with the underlayments.

Most (all?) boxes have a circular injection mold flash point, maybe 2-3 mm diameter, in the center of the lid. Some of the larger boxes also have eject pin marks. Most of these can be removed with a fair bit of sanding and polishing.

Many additional sizes are available in addition to those listed above. Only "particularly affordable" (based on price/size) and "abundantly available" sizes are currently listed here.