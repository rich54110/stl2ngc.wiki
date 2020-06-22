Welcome to the stl2ngc wiki!

Gcode from .stl files
Linux CNC, GRBL gcode generator for CNC

_stl2ngc.exe - --outfile example_ruff.ngc   --zstep 3.0  --toollen 6.0 --tooldia 4.0 --threads 2 example.stl_

Creates gcode that steps down 3.0 mm per pass. Tool Size determines the how ruff the cuts are.
  
_stl2ngc.exe --outfile example_fine_finish.ngc  --zstep 50  --toollen 6.0 --tooldia 2.0  example.stl_

If the Z step value is greater than the depth of the model then it make a single pass at the models max depth.

_stl2ngc.exe  --outfile example_fine_large.ngc -resize 1.5  example.stl_

Resizes the gcode not the input file one and a half times bigger.

_stl2ngc.exe  --outfile example_fine_small.ngc -resize 0.5 -- example.stl_

Resizes the gcode to half the original size.

_stl2ngc.exe --xplain 8.0 --yplain 8.0 --zplain 0.1 --outfile example_sifted.ngc  example.stl_

Moves the model in the in 3d space. Sets up offset.

_stl2ngc.exe   example.stl_

Outputs example.ngc with the default settings.

