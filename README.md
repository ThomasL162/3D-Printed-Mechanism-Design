# Rotational-to-Linear Motion Mechanism
### Mechanical Design, CAD Development & Selective Laser Sintering (SLS)

**Project Date:** November 2026  
**Design Software:** SOLIDWORKS  
**Manufacturing Process:** Selective Laser Sintering (SLS)  
**Project Scope:** Mechanical Design | Design for Additive Manufacturing | Prototype Development | Dimensional Analysis

---

![Final Physical Assembly](/Images/Assembly.jpeg)
![Exploded SOLIDWORKS Assembly](/Images/CAD%20Exp%20No%20Marks.png)
## 1. Project Overview

This project involved the design, development, and physical validation of a mechanical linkage capable of converting continuous rotational input into reciprocating linear motion. The mechanism was developed in SOLIDWORKS, manufactured using Selective Laser Sintering (SLS), and evaluated through physical assembly and dimensional inspection.

The primary objective was to develop a functional mechanism while accounting for the geometric constraints, dimensional tolerances, and manufacturing considerations associated with polymer-based additive manufacturing.

Mechanisms utilizing this type of motion conversion are applicable to a variety of mechanical systems, including deployable structures, expandable products, and actuation mechanisms.

**Design Concept:** A rotating gear drives a constrained slider mechanism, producing cyclical linear displacement through an integrated screw-and-slot interface.

## 2. Design Concept & Functional Requirements

The mechanism was initially developed through a hand-drawn two-point perspective sketch to establish the overall geometry, component relationships, and intended motion.

The final assembly consists of four primary components:

- **Gear (1):** Provides the rotational input and transfers motion through its integrated slot.
- **Bar (2):** Acts as the translating member, producing reciprocating linear motion.
- **Arc (3):** Provides structural support and maintains the relative positioning of the mechanism's components.
- **Channel:** Constrains the bar's movement and maintains its alignment throughout operation.

Additional hardware, including screws, pins, and heat-set inserts, provide the necessary mechanical connections between components.

![2-Point Perspective Drawing](/Images/2-Point%20Perspective%20Drawing.png)

## 3. Design for Additive Manufacturing

The mechanism was designed around the manufacturing constraints of Selective Laser Sintering (SLS). Particular attention was given to minimum feature dimensions, component clearances, wall thickness, and overall part geometry to minimize manufacturing defects and ensure proper mechanical operation.

The following design guidelines were established:

| Design Parameter | Design Requirement | Engineering Consideration |
|---|---:|---|
| Minimum wall thickness | 1 mm | Maintain structural integrity during manufacturing and handling. |
| Clearance between moving components | 1 mm | Reduce the likelihood of adjacent surfaces fusing during printing. |
| Nominal part thickness | 2–4 mm | Promote consistent cooling and minimize warping. |
| Maximum component length | 180 mm | Reduce dimensional distortion and maintain geometric accuracy. |
| Minimum hole diameter | 2 mm | Reduce powder entrapment and improve dimensional consistency. |

These parameters served as the foundation for the CAD model and influenced the geometry of the individual components.

## 4. CAD Development & Design Embodiment

The mechanism was modeled in SOLIDWORKS using the initial concept sketch as the design reference. The assembly was scaled to remain within the established manufacturing envelope while preserving the required component interfaces and mechanical functionality.

Several design decisions were implemented to accommodate both manufacturing and assembly requirements:

**Mechanical Fasteners & Interfaces**

Most component connections were designed around standard mechanical fasteners rather than printed-in-place joints. A 4.2 mm hole diameter was incorporated to accommodate heat-set inserts, allowing screws to provide secure and serviceable connections.

The gear's slotted interface was dimensioned to provide 0.1 mm of additional clearance on either side of the connecting screw, allowing relative movement during operation.

**Sliding Mechanism**

The bar and channel were designed with a nominal 1 mm clearance to accommodate the dimensional limitations of SLS manufacturing. This interface allows the bar to translate while the channel maintains its alignment and constrains unwanted movement.

**Gear & Arc Geometry**

The arc profile was developed relative to the gear's radius to maintain a close geometric relationship between the two components.

The gear also incorporates a raised perimeter feature to establish a defined outer profile. Three upper support features were added after the central slot was created to maintain the connection between the gear's inner and outer sections.

![Exploded SOLIDWORKS Assembly](/Images/CAD%20Exp.png)
![SOLIDWORKS Assembly](/Images/CAD.png)

### Functional Breakdown

The mechanism's primary function is to convert continuous rotational motion into reciprocating linear motion.

| Component | Primary Function |
|---|---|
| Gear | Accepts rotational input and transfers motion through the slotted interface. |
| Bar | Produces the required reciprocating linear displacement. |
| Channel | Constrains the Bar and maintains its alignment. |
| Screw | Transfers motion between the Gear's slot and translating assembly. |
| Heat-set inserts | Provide threaded mounting interfaces for mechanical fasteners. |
| Screws | Maintain mechanical connections between the Bar and Arc. |

![Section View Showing Clearence](/Images/Section%20View.png)

## 5. Prototype Manufacturing & Assembly

Following completion of the CAD model, the individual components were manufactured using Selective Laser Sintering.

The printed components were subsequently assembled using the designed mechanical interfaces and fastening hardware. Physical inspection was performed using digital calipers to evaluate dimensional accuracy and compare manufactured geometry against the original CAD dimensions.

The prototype demonstrated that the individual components could be assembled while maintaining the clearances necessary for the mechanism's intended movement.

![Final Physical Assembly](/Images/Assembly.jpeg)
![Final Physical Disassembly](/Images/Assembly%20Dissasembled.jpeg)

## 6. Dimensional Inspection & Analysis

Dimensional inspection was conducted to evaluate the accuracy of the SLS manufacturing process and determine how the resulting dimensions affected component interfaces.

The following measurements were obtained through physical inspection and compared against the nominal CAD dimensions:

| Component / Feature | CAD Dimension | Measured Dimension | Absolute Deviation |
|---|---:|---:|---:|
| Gear slot clearance | 3.20 mm | 3.07 mm | 0.13 mm |
| Bar-to-channel clearance | 1.00 mm | 0.84 mm | 0.16 mm |

*Note: The bar-to-channel clearance was calculated from the measured component widths.*

The measurements indicated that the manufactured interfaces were smaller than their nominal CAD clearances. This resulted in tighter component fits than originally designed.

The prototype nevertheless maintained sufficient clearance for assembly and relative movement due to sufficient steps taken when researching manufacturing rules.

This inspection provided useful feedback for determining appropriate dimensional allowances in future iterations of the design.

## 7. Design Evaluation & Future Improvements

Evaluation of the manufactured prototype identified several opportunities to improve the mechanism's fit, material efficiency, and operational range.

**1. Optimize Sliding Clearance**

The measured bar-to-channel clearance was approximately 0.84 mm, compared with the nominal 1 mm design clearance. A revised clearance of 0.25 mm is proposed for future iterations to achieve a more controlled sliding interface.

This adjustment would require additional validation through prototype testing to ensure adequate clearance is maintained across the manufactured surfaces.

**2. Increase Bar Length**

The bar will be extended by 4 mm to provide additional travel clearance and prevent interference with the gear during a complete rotational cycle.

**3. Optimize Gear Support Geometry**

The three upper gear supports will be reduced to a 2 x 2 mm cross-section. This modification is intended to reduce unnecessary material consumption while maintaining the minimum feature dimensions established for manufacturing.

These revisions would form the basis of the next design iteration, allowing further evaluation of dimensional accuracy, mechanical performance, and material efficiency.

## 8. Engineering Drawings

Detailed engineering drawings were generated for each of the four primary components to document their geometry and support manufacturing and assembly.

[![Arc Drawing](/Images/Arc%20DWG.png)](/Engineering%20Drawings/Arc%20DWG.pdf)
[![Bar Drawing](/Images/Bar%20DWG.png)](/Engineering%20Drawings/Bar%20DWG.pdf)
[![Channel Drawing](/Images/Channel%20DWG.png)](/Engineering%20Drawings/Channel%20DWG.pdf)
[![Gear Drawing](/Images/Gear%20DWG.png)](/Engineering%20Drawings/Gear%20DWG.pdf)

## 9. Project Outcomes & Engineering Skills

This project provided practical experience across several stages of the mechanical product development process, from initial concept development through CAD modeling, additive manufacturing, physical assembly, and dimensional evaluation.

**Key Engineering Skills Demonstrated**

- 3D CAD modeling and mechanical assembly development using SOLIDWORKS.
- Design for Additive Manufacturing (DfAM) with consideration for SLS manufacturing constraints.
- Mechanical motion conversion and component interface design.
- Design of sliding interfaces, slots, and mechanical fastening features.
- Prototype manufacturing and mechanical assembly.
- Dimensional inspection using digital calipers.
- Comparison of manufactured dimensions against nominal CAD geometry.
- Engineering evaluation and identification of design improvements.

**Project Deliverable:** A fully designed, SLS-manufactured mechanical prototype with supporting CAD geometry, physical inspection measurements, and engineering drawings.