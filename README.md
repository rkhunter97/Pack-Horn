# Pack-Horn
A small affordable unity horn project. The full design process can be seen on diyaudio.com, here:
https://www.diyaudio.com/community/threads/proof-that-anyone-can-unity-horn.426515/

# Parts Needed for 1 Waveguide
1) Peerless by Tymphany XT25TG30-04 1" Dual Ring Radiator Tweeter
2) 2x Dayton Audio TCP115-4/8 (both 8ohm and 4ohm work well)
3) .25" diameter wooden dowel pins
4) M4xD6XL6 heated inserts + soldering iron
5) M4 8mm machine screws
6) M4 12mm machine screws
7) Ahesives (JBWeld Body filler, Epoxy, or super glue)

(optional) 

8) TSA8804 or other DSP related amplification
9) Polyfill Batting 

# Printing and Assembly
The horn should fit fine on most standard 250mmx250mm, printer beds. I prefer to use PTEG for this, but PLA is also fine for indoors. Each horn half is designed to use almost an entire roll of filament using an .8mm nozzle. I usually set wall-thickness/perimeter-walls to 5 or greater and a gyroid infill of around 20%. The infill % is not as important as wall thickness, which provides the rigidity. It might also be useful to use a wide brim to prevent warping and aid the assembly process.

Once printed stick the wooden dowels into each horn half and clamp + glue. You will then need to fill and sand any gaps left over from any warping. I also found welding gaps shut with a soldering iron to be effective.

See the diyaudio thread linked above for additional details.

# Enclosure dimensions
The enclosure should be made out of 18mm plywood or MDF. To reduce diffraction, it is recommended to add round overs 18mm or larger. If going ported, there are a pair of port files that will need to be made. However, I generally prefer sealed for this design, especially for nearfield applications. But for extra output in boomboxes and such the 60hz ported version works nicely. You will also need to add a lip inside the enclosure to mount the waveguide.

Here are some box sizes that I used to get you started. External dimensions will depend on plywood thickness and roundover size.
Ported Internal Dimensions (inches): 16Wx11.75Hx12D
Sealed Internal Dimensions (inches): 16Wx11.75Hx8.5D

# Sigma Studio Project
This project provides the SigmaStudio configuration for the TSA8804 DSP amplifier used with this speaker design. It may also be compatible with other SigmaStudio-based DSP boards, although this has not been tested. It includes the active crossover, and eqs needed to run a single speaker. You may need to tweak the gain structure a bit depending on which midranges you are using.

The intent is to give builders a working DSP starting point without having to build the crossover and signal processing from scratch. Please double check and verify all crossover, gain, and output settings before connecting your drivers. 

As always, use caution when working with line-level signals and electrical equipment.
**See Disclaimer Below**

# Non-Commercial Use License

**Copyright © 2026 Jacob Hall. All Rights Reserved.**

This design and all associated files, documentation, and derivative works are provided under the following terms:

### 1. Permitted Use
You are granted a limited, non-exclusive, non-transferable license to:
- Download and use the design for personal, non-commercial purposes.
- Modify or adapt the design for personal use.
- Share the original design with others, provided this license and attribution remain intact.

### 2. Prohibited Use
Without prior written permission from the copyright holder, you may NOT:
- Sell the design, or any physical or digital products incorporating it.
- Use the design in products or services intended for commercial sale.
- Distribute, sublicense, or redistribute the design as part of a commercial offering.
- Use the design for commercial manufacturing, production, or resale.
- Claim ownership or authorship of the original design.

### 3. Commercial Licensing
Any commercial use, including manufacturing, distribution, resale, or incorporation into commercial products, requires a separate written license and explicit permission from the copyright holder.

### 4. Ownership
All intellectual property rights, including copyright, remain with the original creator. This license does not transfer ownership of the design.

### 5. Disclaimer
The design is provided "AS IS", without warranties of any kind. The copyright holder is not liable for damages arising from its use.

**By downloading or using this design, you agree to these terms.**

# Disclaimer and Limitation of Liability

The TSA8804 is provided as a recommended component for use in this design. Any recommendation is provided for informational purposes only and does not constitute a guarantee of performance, suitability, or safety.

The author has not independently tested or certified every possible implementation of this component. All specifications, performance claims, compatibility, and safety requirements should be independently verified by the user. The author makes no representations or warranties regarding the suitability of this component for any particular application.

The use, installation, and operation of the TSA8804 are entirely at the user's own risk. The author assumes no responsibility or liability, to the fullest extent permitted by applicable law, for damage to equipment, property, personal injury, or other losses resulting from the selection, installation, modification, or use of this component or the associated design.

Users are responsible for independently verifying component specifications, compatibility, electrical requirements, and safe operating conditions before use.

By choosing to follow this recommendation, you acknowledge and accept these risks.

**All use is at your own risk.**
