<h2><b>Angularly Stable Phase Gradient Metastable for Far field Beam Steering</b></h2>

<h4>Introduction</h4>

<p>
Metasurfaces are planar structures made of sub-wavelength unit cells that allow precise control of electromagnetic (EM) waves by tuning their phase, amplitude, and polarization. This capability enables advanced wavefront shaping for applications in optics, photonics, radar, and 6G communications. Phase gradient metasurfaces (PGMS) can steer reflected waves in non-conventional directions through spatially varying phase shifts. While tunable elements like varactors and diodes offer dynamic control, they introduce design complexity, control overhead, and additional losses, limiting practical implementation.

Recent work has explored digitally coded metasurfaces for beam steering, but challenges remain. Many studies overlook critical parameters such as half-power beamwidth, sidelobe levels, angular stability, and maximum usable incidence angle, while some lack experimental validation. To address these gaps, a compact PGMS design is proposed with 1-bit, 2-bit and 3-bit configurations, offering wide-angle anomalous reflection, high gain, low sidelobe levels, and strong angular stability. Experimental validation of the 3-bit design confirms its effectiveness, making it a promising solution for future 6G wireless networks.
</p>

<h4>Unit Cell Topology</h4>

<p>
The proposed unit cell consists of a square copper patch printed on an FR4 substrate (εr = 4.4, tanδ = 0.02) with a full metallic ground at the back to suppress transmission. The structure is modeled using Floquet ports and periodic boundary conditions to replicate an infinite array. De-embedding is applied to eliminate the effect of port-to-cell spacing, ensuring accurate amplitude and phase responses of the reflection coefficient (S11). The simulations are performed in Ansys HFSS, and the setup is illustrated in the below figures.


<img src="Slide1.jpg" alt="PGMS unit cell top view" width="600">

The optimized unit cell size is 10 mm, while the patch length is varied to study its effect at 5 GHz. Across a range of 1.0–9.8 mm, the reflection amplitude stays below –2.5 dB, while the phase shifts from –170° to +150° for both TE and TM modes. The below figures show these results, confirming that the design achieves polarization-insensitive performance.
</p>

<h4>Design and Analysis of PGMS Structures</h4>

<p>
After establishing the concept of anomalous reflection, three PGMS variants were developed to demonstrate beam steering in different directions. The designs employ distinct coding states to control the reflection properties of the incident wave.

Under normal far-field incidence, 1-bit, 2-bit, and 3-bit PGMS configurations were implemented, steering the reflected beams toward θ = 30°, 45°, and 0° with φ = 0°, respectively. This validates the ability of coded metasurfaces to precisely direct EM waves.
</p>

<img src="Slide2.jpg" alt="PGMS unit cell top view" width="600">

<p>
For the 1-bit coded PGMS, two distinct phase states are required with a 180° gradient between adjacent elements. The chosen states of –160° and +20° are realized using unit cells with patch lengths of 12.3 mm and 11.2 mm, respectively. By arranging these two types of cells across the metasurface, a phase gradient is established that directs the reflected beam toward θr = 30° under normal incidence (θi = 0°). The complete structure consists of 30 × 30 unit cells, forming an aperture of approximately 300 mm × 300 mm (5λ₀ × 5λ₀ at 5 GHz), as shown in the below figures.

In the 2-bit coded PGMS, four discrete phase states with 90° separation are employed to provide finer phase control. These states are realized through unit cells of different patch dimensions, which together produce the required phase profile. By carefully arranging them, the metasurface successfully steers the reflected wave to θr = 45° when the incident angle is normal (θi = 0°). The use of 2-bit coding improves beam resolution and control compared to the 1-bit case, while maintaining the same overall aperture size of 300 mm × 300 mm.

For the 3-bit coded PGMS, eight distinct phase states with 45° separation are implemented, allowing precise wavefront control. In this configuration, the metasurface is designed to handle an oblique incidence case with θi = 30°. By tailoring the unit cell distribution according to the required phase gradient, the reflected wave is directed toward θr = 0°, effectively achieving beam correction. This demonstrates the versatility of higher-bit coding in compensating for angular deviations while retaining the same physical aperture size of 5λ₀ × 5λ₀ at the operating frequency of 5 GHz.
</p>

<img src="Slide3.jpg" alt="PGMS unit cell top view" width="600">

<img src="Slide4.jpg" alt="PGMS unit cell top view" width="600">

<img src="Slide5.jpg" alt="PGMS unit cell top view" width="600">

<h4>Conclusion</h4>

<p>
Metasurfaces (MSs), particularly phase gradient metasurfaces (PGMSs), have emerged as a transformative platform for manipulating electromagnetic waves with unprecedented flexibility. By enabling precise control of phase, amplitude, and polarization at the sub-wavelength scale, they open new avenues for beam steering, anomalous reflection, and wavefront shaping—key functionalities envisioned for next-generation wireless systems such as 6G. While prior studies have demonstrated anomalous transmission and reflection using 1-bit, 2-bit, and 3-bit digitally coded metasurfaces, limitations remain in terms of angular stability, phase accuracy, fabrication complexity, and experimental validation. Moreover, many works fail to adequately report crucial performance metrics such as half-power beamwidth (HPBW), side lobe level (SLL), maximum usable incidence angle, and overall gain enhancement, thereby leaving gaps in both theoretical and practical understanding.

To address these issues, a compact PGMS structure operating at 5 GHz with an aperture size of 300 mm × 300 mm (≈ 5λ₀ × 5λ₀) has been designed and optimized. The unit cell, realized on an FR4 substrate with a copper patch over a full ground plane, ensures transmission suppression and robust reflection performance. By varying the patch size, a wide phase coverage was achieved with reflection amplitude consistently below –2.5 dB, confirming polarization-insensitive behavior for both TE and TM modes. Three distinct coding schemes were implemented to demonstrate the anomalous reflection principle under different incidence and steering conditions. In the 1-bit design, two phase states separated by 180° were used to direct a normally incident beam toward θr = 30°. The 2-bit design, incorporating four phase states with 90° separation, enabled more refined phase control and successfully steered the beam to θr = 45° under normal incidence. Finally, the 3-bit configuration, comprising eight phase states separated by 45°, demonstrated superior flexibility by compensating for oblique incidence (θi = 30°) and redirecting the reflected wave toward θr = 0°. These results validate the scalability of coding complexity in achieving finer control over anomalous reflection and beam steering.

The proposed designs highlight several advantages over existing approaches: (i) wide-angle anomalous reflection capability, (ii) improved gain at bending angles, (iii) suppressed sidelobe levels, (iv) high angular stability, and (v) broad operational range. Importantly, the 3-bit PGMS was fabricated and experimentally validated, confirming the theoretical predictions and ensuring practical feasibility. This combination of simulation, design, and measurement establishes a solid foundation for applying PGMS structures in future reconfigurable intelligent surfaces (RIS), reflect-arrays, and beamforming modules essential to 6G networks. Overall, the study not only demonstrates how bit-coded metasurfaces can realize precise beam steering but also addresses critical shortcomings in the current literature by providing a detailed analysis of incidence angle handling, phase distribution, and radiation characteristics. The presented work thus paves the way for more efficient, compact, and experimentally verifiable metasurface-based solutions for next-generation wireless communication systems.
</p>

<h4>Future Work</h4>

Although the proposed PGMS structures achieve promising results, several avenues remain open for future research. One important direction is the integration of active tunable elements such as varactors, p-i-n diodes, or graphene-based components, which can enable dynamic control of the reflection phase profile without redesigning the physical geometry. This would allow real-time beam reconfiguration, adaptive beam scanning, and intelligent channel optimization for practical 6G applications. Another potential area is the development of hybrid digital–analog coding schemes to balance fine phase resolution with hardware simplicity, thereby reducing complexity in biasing networks while preserving flexibility.

Further, the extension of the proposed designs to multi-band and wideband operation can significantly enhance their utility in modern wireless environments, where devices often operate simultaneously across C, X, and Ku bands. Experimental validation over different incidence angles and polarization states will also strengthen the applicability of such designs in real-world conditions. Finally, incorporating machine learning-driven optimization algorithms for phase coding patterns and beam synthesis may open new pathways for adaptive, environment-aware intelligent reflecting surfaces. Together, these directions will not only advance the practical deployment of PGMS-based metasurfaces but also establish them as a cornerstone technology for the future of wireless communication networks.