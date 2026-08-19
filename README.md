
# [Music Blocks v4](https://github.com/sugarlabs/musicblocks-v4) - GSoC 2026 Project [@SugarLabs](https://github.com/sugarlabs)

<div align="center">
  <img src="./images/GSOC.webp" width="200" alt="GSoC" />
  <br />
  <br />
  <img src="./images/Sugarlabs.png" width="250" alt="Sugar Labs" />
</div>

**Author**: Syed Khubayb Ur Rahman  
**Project**: Music Blocks v4 

**Organization**: Sugar Labs  
**Mentors**: Anindya Kundu, Safwan Sayeed

<div align="center">
  <img src="./images/hero-img.png" alt="Hero Image" />
</div>

Hi, I'm Syed Khubayb Ur Rahman, and this repository contains my comprehensive work for Google Summer of Code (GSoC) 2026 with [Sugar Labs](https://github.com/sugarlabs) on Music Blocks v4. The project focused on building **Masonry**, a highly performant, modular visual programming architecture for [Music Blocks v4](https://github.com/sugarlabs/musicblocks-v4), which is a ground-up rewrite of the educational programming environment that teaches kids coding through music creation.

My contribution was architecting and implementing five core domains that together form a production-ready, drag-and-drop visual programming interface:

### 1. Rendering of Bricks
- **Complete Visual Representation**: Procedurally generated, scalable SVG paths that dynamically wrap React components.
- **Advanced Path Generation**: The `BrickOutlineGenerator` converts input metrics into precise SVG path commands with calculated corners ,notches, and stroke-width.
- **React View Layer**: Utilized Higher-Order Components (`BrickViewFixed` and `BrickViewInput`) to flawlessly handle resizing text labels and user input (using `ResizeObserver`).

### 2. Brick Palette
- **High-Performance Dragging**: Implemented high-performance drag-and-drop utilizing `interact.js` to bypass heavy React lifecycles, enabling a smooth experience.
- **Configuration & Previews**: Rendered lightweight visual previews driven by a robust configuration object mapping system IDs.
- **Instant Feedback**: Developed a `DragGhost` micro-animation for immediate interaction feedback.

### 3. Workspace & Layout Engine
- **Two-Pass Layout Engine**: The most critical architectural achievement was computing the Tower in two highly optimized passes.
- **Bottom-Up Bounds Calculation**: Processes deepest nested bricks first, measuring raw pixel dimensions via DOM layout effects so parents perfectly wrap children.
- **Top-Down Position Calculation**: Follows bounds computation to calculate absolute coordinate positions down the statement and argument sub-trees.
- **Workspace Bookkeeping**: Dictionary of Towers tracking distinct visual structures, guarded against visual artifacts until layout completion.

### 4. Connecting and Disconnecting Bricks
- **Collision Space Management**: Created `QuadtreeCollisionSpace` partitioning 2D space for high-speed collision detection for Statement and Argument connector points.
- **Connection Feedback**: Developed translucent ghost clones (`SnapPreviewView`) and glowing indicators (`SnapHintOverlay`) during drag candidate resolution.
- **Disconnection Dynamics**: Built smart edge-case handling for collapsing cavities, spawning detached sub-trees as free-floating Towers that seamlessly track the cursor.

### 5. Importing and Exporting Programs
- **Acyclic Flattening Strategy**: Solved fatal circular JSON errors caused by cyclic pointers (parent-child dual references) via an advanced Depth-First Search flattening strategy.
- **Seamless Serialization**: Logged node metadata and string UUIDs while discarding cyclic pointers to output a highly efficient, 1-dimensional dictionary (`Record<string, ExportedNode>`).
- **Robust Reconstruction**: Engineered the system to map over UUIDs, rebuild cyclic pointers, and re-run the layout engine to redraw visual graphs based on active viewport scales instead of saved pixel metrics.

---

## Key Technical Achievements
- ✅ **Procedural SVG Engine:** Highly dynamic path calculation that wraps standard React components mathematically.
- ✅ **Two-Pass Layout Engine:** Accurate handling of deeply nested visual graph components without stuttering or visual artifacts.
- ✅ **True High-Performance Drag & Drop:** Bypassing React rendering overhead using `interact.js` to sustain 60fps micro-animations.
- ✅ **Spatial Collision Optimization:** QuadTree data structures for instant mathematical hit detection on connector points.
- ✅ **Cyclic Memory Serialization:** Advanced acyclic flattening enabling robust import/export mechanics for a cyclic AST.

## Real-World Impact
This visual architecture enables Music Blocks v4 to:
- Offer a seamless, lag-free coding experience to children regardless of how many blocks they place on the screen.
- Visually represent complex programming concepts (loops, logic nesting, params) clearly through scalable SVG shapes.
- Provide satisfying visual feedback, building an intuitive understanding of code structure and program hierarchy.
- Effectively save and share projects without relying on bloated pixel coordinates.

**Data Flow:**
User Drag → QuadTree Collision Check → AST Merge/Sever → Two-Pass Layout Calculation → React SVG Redraw

## Documentation
- [Final Report](./Final-Report.md) - Detailed breakdown of the architecture, features, and images.
- [Weekly Blogs](https://www.sugarlabs.org/authors/syed-khubayb-ur-rahman) - Complete archive of my weekly progress updates throughout the summer.

## Final Result
<div align="center">
  <img src="./images/Final-Product.png" alt="Final Result: Masonry Visual Programming Interface" />
  <br />
  <em>The fully functional Masonry Visual Programming Interface in action</em>
</div>

## Acknowledgments
Special thanks to my Mentors Anindya Kundu and Safwan Sayeed for their continued feedback, architecture reviews, and guidance throughout the summer. This project represents months of intense architectural design, continuous refactoring, and collaboration to build a robust visual masonry for Music Blocks v4.

Thanks also to Devin Ulibarri, Walter Bender, and the entire [Sugar Labs](https://github.com/sugarlabs) community for this incredible opportunity.

Syed Khubayb Ur Rahman, Contributor in GSoC '26 @ Sugar Labs
