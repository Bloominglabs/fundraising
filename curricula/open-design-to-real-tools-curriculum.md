# Open Design to Real Tools Curriculum

Prepared for Bloominglabs fundraising and program development. Existing fundraising documents are left unchanged and remain reference material.

## Program Thesis

Bloominglabs can turn its diverse tools into a coherent public education platform by teaching one transferable skill first: how to design an object, circuit, artifact, repair part, or process before touching the machine that makes it.

The curriculum below uses free and open-source software wherever practical, then branches into shop-specific practice. It is designed to support grant applications, workshops, outreach partnerships, and internal resource planning without requiring every proposal to include every Bloominglabs capability.

## Core Learning Outcomes

Participants who complete the foundation sequence should be able to:

- Use dimensional thinking: units, scale, measurement, tolerances, material thickness, kerf, clearances, and fastening.
- Produce basic vector, CAD, electronics, and fabrication files using free or open-source tools.
- Move between digital formats such as `SVG`, `DXF`, `STEP`, `STL`, `3MF`, `Gerber`, and `G-code`.
- Select an appropriate fabrication path for a project: craft, laser, vinyl, 3D print, CNC router, hand tools, electronics bench, woodshop, metal shop, or repair workflow.
- Read and follow tool-specific safety requirements before using equipment.
- Document a project well enough for another learner to reproduce, repair, or extend it.

## Software Spine

Primary tools:

- `Inkscape`: 2D vector design for vinyl cutting, laser cutting, screen printing, signs, stencils, origami patterns, bookbinding templates, and simple CNC workflows.
- `FreeCAD`: parametric 3D design for 3D printing, CNC, fixtures, replacement parts, woodworking layouts, and basic mechanical design.
- `KiCad`: electronic schematic and PCB design for microcontrollers, soldering projects, sensors, radio accessories, and embedded systems.
- `Arduino IDE` or `CircuitPython` tooling: beginner microcontroller programming.
- `Linux` and common open-source utilities: file management, command line basics, documentation, version control, and reproducible project workflows.

Optional extensions:

- `Blender`: mesh editing, 3D visualization, artistic modeling, scanned-object cleanup.
- `OpenSCAD`: code-based parametric design for math/software learners.
- `PrusaSlicer`, `Bambu Studio`, or comparable slicers: print preparation.
- `FlatCAM`, `bCNC`, `LaserGRBL`, or machine-specific CAM tooling as local equipment requires.

## Delivery Model

Recommended structure:

- Foundation: 6 sessions, 2 hours each.
- Domain modules: 2 to 4 sessions each, selected by grant, instructor capacity, and equipment condition.
- Capstone: 1 showcase, repair clinic, build day, or public demo.
- Cohort size: 8 to 12 participants for computer/design sessions; 4 to 8 for tool-intensive shop modules.
- Access model: free or scholarship-supported for grant-funded cohorts; low-cost public registration where unrestricted.

Public-facing programs should continue to use Bloominglabs' open Wednesday public hours as the low-barrier entry point, with structured workshops scheduled separately when tools, supervision, or safety qualification require it.

## Foundation Sequence: Design Before Tools

### Session 1: Measurement, Materials, and Design Intent

Focus:

- Measuring with rulers, calipers, squares, and templates.
- Units, tolerances, fit, clearances, grain, thickness, kerf, fasteners, bend radius, heat, and finishing.
- Choosing between additive, subtractive, cutting, joining, and repair workflows.

Hands-on output:

- A measured sketch and fabrication plan for a small personal object, enclosure, sign, bracket, patch, stencil, or repair part.

Priority equipment connection:

- All rooms. This is the universal prerequisite.

### Session 2: 2D Design with Inkscape

Focus:

- Vector paths, text-to-path, stroke/fill, layers, alignment, grouping, boolean operations, tracing, and export.
- `SVG` and `DXF` as portable fabrication formats.
- Design rules for vinyl cutting, laser cutting, screen printing, paper craft, bookbinding jigs, and CNC routing.

Hands-on output:

- A two-layer vector design suitable for vinyl cutting or laser cutting.

Priority equipment connection:

- Vinyl cutter, FullSpectrum laser cutter, screen printing, origami patterns, comb binding templates, Maslow CNC, X-Carve.

### Session 3: 3D Design with FreeCAD

Focus:

- Sketch constraints, extrude/pad, pockets, fillets, chamfers, reference geometry, assemblies by measurement, and export.
- Difference between visual models and manufacturable models.
- Design rules for filament printing, resin printing, CNC machining, and shop fixtures.

Hands-on output:

- A parametric tag, spacer, knob, jig, repair part, or small enclosure exported as `STL` and `STEP`.

Priority equipment connection:

- Bambu A1 Mini, Ender-3 S1, Anycubic resin printer, Pocket NC, X-Carve, Bridgeport mill, woodshop jigs.

### Session 4: Digital Fabrication Workflow

Focus:

- Preparing files for machines: slicing, CAM basics, toolpaths, speeds/feeds concepts, material setup, workholding, and preview/simulation.
- When to use 3D printing, laser cutting, vinyl cutting, CNC routing, hand tools, or outsourcing.
- Maintenance, consumables, and failure modes.

Hands-on output:

- One prepared machine file and one physical test artifact, depending on tool availability.

Priority equipment connection:

- Digital fabrication lab, woodshop, metal shop, craft room.

### Session 5: Electronics Design and Microcontrollers

Focus:

- Reading simple schematics, breadboards, discrete components, power, polarity, continuity testing, and safe soldering.
- Programming a microcontroller to read a sensor or control an LED, motor, buzzer, relay, or display.
- KiCad schematic basics and the idea of moving from prototype to PCB.

Hands-on output:

- A working breadboarded circuit and a simple schematic.

Priority equipment connection:

- Soldering irons, oscilloscopes, components, breadboards, microcontrollers, radio room.

### Session 6: Documentation, Iteration, and Open Project Practice

Focus:

- Project photos, bills of materials, design files, licensing, safety notes, versioning, and workshop handouts.
- How to ask for help, debug failures, and leave a project easier for the next person.

Hands-on output:

- A one-page project record with source files and next-step notes.

Priority equipment connection:

- All rooms; supports grant reporting and repeatable workshops.

## Domain Module A: Craft, Textile, and Print Lab

Best grant frames: arts learning, family workshops, creative technology, cultural access, low-cost making.

Priority capabilities:

- Sewing machines and supplies.
- Vinyl cutter.
- Hot glue guns and generic craft tools.
- Origami.
- Screen printing.
- Comb book binding.

Recommended 4-session format:

1. Pattern, stencil, and template design in Inkscape.
2. Vinyl cutting, heat transfer, and layered adhesive graphics.
3. Screen printing, simple registration, and editioning.
4. Sewing/bookbinding/origami project build with a take-home artifact.

Example outputs:

- A screen-printed tote, stitched tool roll, hand-bound project notebook, vinyl sign, folded paper mechanism, or workshop-branded field guide.

Budget ingredients:

- Fabric, thread, needles, cutting mats, transfer vinyl, screen emulsion or reusable screens, ink, paper, combs, covers, glue, blades, PPE, replacement machine parts.

## Domain Module B: Digital Fabrication Lab

Best grant frames: digital skills, STEM, prototype literacy, creative technology, entrepreneurship.

Priority capabilities:

- Bambu A1 Mini.
- Ender-3 S1.
- FullSpectrum laser cutter.
- Laptop collection.
- Anycubic Photon Mono M7 Pro resin 3D printer.

Recommended 4-session format:

1. 2D-to-laser workflow: design, material setup, kerf tests, and safe operation.
2. 3D-print workflow: FreeCAD model, slicer setup, supports, and troubleshooting.
3. Resin printing: when it is appropriate, safety, washing/curing, and finish quality.
4. Capstone: build a small enclosure, lamp, fixture, display piece, or replacement part.

Example outputs:

- Laser-cut press-fit box, printed jig, resin miniature component, adaptive handle, classroom demonstration model, or local-history display object.

Budget ingredients:

- PLA/PETG filament, resin, FEP sheets, gloves, alcohol or wash solution, acrylic/plywood, laser lenses/mirrors, ventilation consumables, laptop refurbishment parts.

## Domain Module C: Electronics, Radio, and Embedded Systems

Best grant frames: STEM, digital inclusion, emergency preparedness, engineering education, youth/family learning.

Priority capabilities:

- Amateur radio HF/VHF/UHF station.
- Oscilloscopes.
- Soldering irons.
- Discrete components and breadboards.
- Microcontrollers.

Recommended 4-session format:

1. Soldering, measurement, and circuit safety.
2. Microcontroller inputs and outputs with Arduino or CircuitPython.
3. Oscilloscope and signal basics: frequency, amplitude, PWM, audio, and radio concepts.
4. Radio and community communications: antennas, licensing overview, software-defined radio demo, and public-service communication use cases.

Example outputs:

- Blinking sensor badge, weather/display node, audio oscillator, simple antenna, soldering practice board, or microcontroller-controlled light sculpture.

Budget ingredients:

- Soldering kits, irons/tips, solder, flux, breadboards, jumper wires, resistors/capacitors/LEDs/sensors, microcontroller boards, USB cables, multimeter leads, radio adapters.

## Domain Module D: Woodshop Design and Build

Best grant frames: skilled trades, workforce readiness, practical design, community infrastructure.

Priority capabilities:

- Table saw.
- Chop saw.
- Drill press.
- Scroll saw.
- Planer.
- Maslow CNC router.
- Manual and power tools.

Recommended 4-session format:

1. Wood measurement, plans, grain, sheet layout, and safety orientation.
2. Hand and power tool fundamentals through a small utility build.
3. CNC-assisted layout or routing using vector/CAD files.
4. Finishing, assembly, and documentation.

Example outputs:

- Workbench accessory, shop stool, birdhouse, planter, sign, bookshelf, tool caddy, assistive fixture, or public-event display stand.

Budget ingredients:

- Lumber/sheet goods, screws, glue, finishes, sandpaper, blades/bits, dust collection consumables, hearing and eye protection.

## Domain Module E: Metal Shop and Welding

Best grant frames: trades exposure, workforce development, repair, industrial arts, veteran/adult education.

Priority capabilities:

- MIG, TIG, Arc, and oxyacetylene welding.
- Oxyacetylene and plasma cutting.
- Bridgeport manual 3-axis mill.
- Pocket NC 5-axis mill.
- X-Carve CNC router.
- Atlas lathe.

Recommended 4-session format:

1. Metal shop safety, PPE, layout, measuring, cutting, deburring, and material identification.
2. Welding processes overview with supervised practice stations.
3. Manual machining concepts: squareness, workholding, drilling, milling, turning, and surface finish.
4. Fabricated capstone: stool, bracket, fixture, repair part, or small sculpture.

Example outputs:

- Welded stand, steel bracket, aluminum fixture, machined knob, repair bushing, sculpture base, or tool holder.

Budget ingredients:

- Steel/aluminum stock, welding gas/wire/rod/tungsten, grinding discs, cut wheels, PPE, clamps, end mills, lathe tooling, measuring tools.

## Domain Module F: Autoshop and Mechanical Systems

Best grant frames: practical repair skills, transportation resilience, workforce readiness, safety education.

Priority capabilities:

- Two-post autolift.
- Air compressor and air tools.
- Manual and power tools.

Recommended 3-session format:

1. Shop safety, lift safety, inspection mindset, and tool identification.
2. Tires, brakes, fluids, fasteners, torque, compressed air, and diagnostics overview.
3. Repair-planning clinic: participants document a maintenance or repair workflow, cost estimate, and safety requirements.

Example outputs:

- Maintenance checklist, safe lift-use orientation, diagnostic decision tree, tool familiarity badge, or repaired small mechanical assembly.

Budget ingredients:

- PPE, shop towels, absorbent, air fittings, hand tools, torque wrenches, consumables, training cutaways, signage.

## Domain Module G: Repair, Reuse, and Community Resilience

Best grant frames: sustainability, digital equity, household stability, circular economy, climate resilience.

Priority capabilities:

- Electronics benches, sewing tools, wood/metal repair, 3D printed replacement parts, radio station, laptop collection.

Recommended 4-session format:

1. Repair triage: diagnose, document, estimate, and decide whether repair is reasonable.
2. Textile and household repair: sewing, adhesives, fasteners, and simple wood fixes.
3. Electronics repair: safe disassembly, multimeter use, solder repair, and e-waste handling.
4. Replacement parts and resilience: CAD for broken knobs/brackets, radio basics, and emergency information access.

Example outputs:

- Repair clinic event, refurbished laptop station, fixed garment, replacement knob, small appliance triage report, or community emergency radio demo.

Budget ingredients:

- Sewing supplies, adhesives, fasteners, soldering consumables, replacement cables, cleaning supplies, filament, refurbished computer parts.

## Domain Module H: Math, Science, and Agentic Software Foundations

Best grant frames: advanced enrichment, adult education, member-led courses, college/community bridge programs.

Priority capabilities:

- Member expertise in mathematics, agentic software development, academic topics, and introductory science/engineering textbooks.

Recommended formats:

- 4-week short course: "Math for Makers" covering measurement, geometry, ratios, tolerances, vectors, and uncertainty.
- 4-week short course: "Linux and Open Tools for Makers" covering file systems, command line, Git, simple scripting, and documentation.
- 4-week short course: "Agentic Software for Small Nonprofits" covering practical AI workflows for grant research, project documentation, and operations with human review.
- Reading groups using foundational science and engineering textbooks, tied to physical demonstrations in the shop.

Guardrail:

- For most external grants, this should support the main public-benefit program rather than become the headline unless the funder explicitly wants digital capacity, AI literacy, or academic enrichment.

## Capstone Options

Choose one per funder or cohort:

- Public showcase during Wednesday public hours.
- Repair clinic with documented before/after outcomes.
- Youth/family maker day.
- Makevention demonstration track.
- Community partner workshop at a school, library, neighborhood center, or nonprofit site.
- Open project documentation release.

## Safety and Access Requirements

Program plans should explicitly account for:

- Liability waivers.
- Parent/guardian responsibility for minors.
- Tool-specific qualification before power tool use.
- PPE appropriate to each room.
- Instructor-to-student ratios for high-risk tools.
- Alternative activities for participants who are not ready or eligible to use a machine.
- Accessible project options for participants with limited mobility, sensory constraints, or no prior technical experience.

## Evaluation Plan

Simple metrics suitable for small grants:

- Number of workshops delivered.
- Number of participants, first-time visitors, youth/family participants, and scholarship participants.
- Number of completed projects or repair attempts.
- Number of participants reporting increased confidence with digital design or tool use.
- Number of open project guides, handouts, or files created.
- Equipment uptime, maintenance performed, and consumables purchased.
- Follow-on engagement: Wednesday public hour visits, membership inquiries, volunteer instructors recruited, partner referrals.

Recommended participant survey questions:

- "Before this workshop, how confident were you using digital design tools?"
- "After this workshop, how confident are you using digital design tools?"
- "Did you complete or advance a project today?"
- "What tool or topic would you like to learn next?"
- "Did this program reduce a cost, barrier, or uncertainty for you?"

## Modular Grant Packaging

Use these packages instead of one all-inclusive proposal:

- `Digital Access Package`: Foundation Sequence + Digital Fabrication Lab + laptop support.
- `Creative Technology Package`: Foundation Sequence + Craft/Textile/Print + Electronics + showcase.
- `Skilled Trades Package`: Foundation Sequence + Woodshop + Metal Shop + Autoshop safety.
- `Repair and Resilience Package`: Foundation Sequence + Repair/Reuse + Electronics/Radio + public repair clinic.
- `Youth STEM Package`: Foundation Sequence adapted for ages 12+ + Electronics + 3D printing + partner school/library session.
- `Maker-to-Microenterprise Package`: Foundation Sequence + Craft/Digital Fabrication + project documentation + pricing/prototype clinic.

## Equipment and Consumables Wish List Framework

Maintain funder-ready wish lists by category:

- Safety: glasses, gloves, hearing protection, respirators, first aid, signage, fire safety.
- Consumables: filament, resin, acrylic, plywood, fabric, thread, solder, components, welding gas/wire/rod, cutting discs, sandpaper.
- Maintenance: blades, bits, end mills, nozzles, belts, laser lenses/mirrors, printer parts, sewing machine service, compressor fittings.
- Access: refurbished laptops, mice, chargers, software setup, storage, mobile teaching kits.
- Documentation: camera/lighting, printing handouts, binders, project notebooks, web hosting.

Each grant should request only the subset that is necessary for the chosen module package.
