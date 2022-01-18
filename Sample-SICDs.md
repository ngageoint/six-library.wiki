Interferometric set of SICDs, high resolution, quad-pol, squinted, formed through Polar Format Algorithm (PFA):
* [Dataset #1 HH](https://six-library-github-public.s3.us-east-2.amazonaws.com/sicd_example_1_PFA_RE32F_IM32F_HH.nitf)
* [Dataset #1 HV](https://six-library-github-public.s3.us-east-2.amazonaws.com/sicd_example_1_PFA_RE32F_IM32F_HV.nitf)
* [Dataset #1 VH](https://six-library-github-public.s3.us-east-2.amazonaws.com/sicd_example_1_PFA_RE32F_IM32F_VH.nitf)
* [Dataset #1 VV](https://six-library-github-public.s3.us-east-2.amazonaws.com/sicd_example_1_PFA_RE32F_IM32F_VV.nitf)
* [Dataset #2 HH](https://six-library-github-public.s3.us-east-2.amazonaws.com/sicd_example_2_PFA_RE32F_IM32F_HH.nitf)
* [Dataset #2 HV](https://six-library-github-public.s3.us-east-2.amazonaws.com/sicd_example_2_PFA_RE32F_IM32F_HV.nitf)
* [Dataset #2 VH](https://six-library-github-public.s3.us-east-2.amazonaws.com/sicd_example_2_PFA_RE32F_IM32F_VH.nitf)
* [Dataset #2 VV](https://six-library-github-public.s3.us-east-2.amazonaws.com/sicd_example_2_PFA_RE32F_IM32F_VV.nitf)

---

TSX Sample Public Dataset from 1/28/2008 converted to SICD via [Matlab SAR Toolbox](https://github.com/ngageoint/MATLAB_SAR):
* [16-bit integer SICD XML](https://six-library.s3.amazonaws.com/sicd_example_RMA_RGZERO_RE16I_IM16I-XML_DATA_CONTENT0.xml)
* [16-bit integer NITF](https://six-library.s3.amazonaws.com/sicd_example_RMA_RGZERO_RE16I_IM16I.nitf)
* [32-bit float SICD XML](https://six-library.s3.amazonaws.com/sicd_example_RMA_RGZERO_RE32F_IM32F-XML_DATA_CONTENT0.xml)
* [32-bit float NITF](https://six-library.s3.amazonaws.com/sicd_example_RMA_RGZERO_RE32F_IM32F.nitf)

---

Same TSX dataset above, cropped and split into multiple image segments to demonstrate SICD formatting for these two aspects.  Cropped to 200 rows x 100 cols with start row of 123 and start col of 456, split into 8 image segments.  FYI, this was performed using the following SIX utilities:
```
crop_sicd --start-row 123 --start-col 456 --num-rows 200 --num-cols 100 sicd_example_RMA_RGZERO_RE32F_IM32F.nitf cropped.nitf
round_trip_six --size 21527 --schema install/conf/schema/six cropped.nitf sicd_example_RMA_RGZERO_RE32F_IM32F_cropped_multiple_image_segments.nitf
```
* [32-bit float SICD XML](https://six-library.s3.amazonaws.com/sicd_example_RMA_RGZERO_RE32F_IM32F_cropped_multiple_image_segments-XML_DATA_CONTENT0.xml)
* [32-bit float NITF (SICD 1.1.0 format)](https://six-library.s3.amazonaws.com/sicd_example_RMA_RGZERO_RE32F_IM32F_cropped_multiple_image_segments.nitf)
* [32-bit float NITF (SICD 1.2.0 format)](https://six-library.s3.amazonaws.com/sicd_example_RMA_RGZERO_RE32F_IM32F_cropped_multiple_image_segments_v1.2.nitf)
