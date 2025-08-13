Welcome to the ZhangShiqing_DECO2300_2025 wiki!

# FigmaXR: Immersive Prototype Testing in Virtual Environments
Enhancing interface evaluation through realistic device, environment, and acoustic simulation in VR.

## Overview
FigmaXR brings interface design testing into VR, enabling true-to-scale device simulation, environmental control, and contextual placement for realistic usability evaluation.

## DESIGN Concept/14-08-2025
## App to Redesign in XR
**Category**: Productivity / Design Testing

**Context & Rationale**  
Figma is a widely adopted interface design and prototyping tool, primarily used on 2D monitors. While effective for layout and interaction design, traditional on-screen evaluations cannot accurately replicate how users will perceive and interact with designs in real-world contexts. This limitation becomes critical when assessing visual clarity, usability, and comfort across different devices, environmental lighting, and ambient sound conditions.

**Why XR**  
Re-designing Figma’s prototype review process in an XR environment allows designers to immerse themselves in realistic usage scenarios. This includes simulating device dimensions in true scale, placing the interface within representative physical contexts, and reproducing environmental factors such as background noise or spatial acoustics. Such immersion enables more accurate evaluation of design legibility, interaction ergonomics, and overall user experience prior to development.

<img width="1024" height="1024" alt="虚拟设计校园示意图" src="https://github.com/user-attachments/assets/bc5d9f37-4427-4fac-9a3a-9ef48a3eec3a" />


---

## User Tasks & Goals

**True-to-Scale Device Simulation**  
Task: Switch between and view prototypes on accurately scaled mobile, tablet, and desktop frames within the XR environment.  
Goal: Evaluate layout proportions, spacing, and visual hierarchy as they would appear on actual devices.

**Environmental & Acoustic Testing**  
Task: Adjust and experience varying environmental conditions such as lighting levels, background chatter, and ambient noise.  
Goal: Assess readability, usability, and comfort of the design under realistic usage conditions.

**Real-World Contextual Simulation**  
Task: Place and hold virtual device frames within simulated physical environments (e.g., café, public transport, office desk).  
Goal: Identify potential ergonomic issues, interaction difficulties, and attention challenges in typical use contexts.

![IMG_0761](https://github.com/user-attachments/assets/d1450a69-cec2-435b-a28d-05529e9a169e)


---

## Iteration & Refinement Evidence
The initial idea was to import a Figma prototype into a VR workspace and use a simple button interface to switch between different environments to observe how the interface might change visually. However, during the Week 2 studio session, peers and the tutor pointed out that this approach was functionally very similar to traditional desktop-based prototype testing and did not take full advantage of VR’s unique interaction capabilities. This feedback prompted me to rethink the interaction method, moving away from simple scene switching toward a more immersive form of spatial interaction. I decided to build a multi-scene VR environment in Unity, allowing the user’s virtual avatar to walk or teleport between different areas, such as a café, public transport, and an office, to naturally enter varied usage contexts. In this process, the user can not only observe how the interface performs in different scenarios but also adjust posture, change viewpoints, and interact within the environment, providing a more realistic and comprehensive evaluation of usability and contextual adaptability during prototype testing.



---

## XR Concept Definition, Immersive Interactions & Design Visuals

**Concept Overview**  
FigmaXR transforms the traditional 2D prototype review process into a fully immersive VR experience. Instead of passively switching between environments via a button, users physically navigate a Unity-built virtual space where each area represents a distinct real-world usage context for the prototype. This embodiment-based approach allows designers to assess usability, visual clarity, and ergonomics in conditions that closely resemble actual user scenarios.

**Immersive Environment**  
The target XR environment is a Virtual Design Campus, composed of interconnected scenes, like café zone, public transport zone and office desk zone. Users can walk or teleport between these zones, experiencing the same Figma prototype in different environmental contexts.

**XR Interactions & Affordances**  
Embodied Navigation — physically moving or using teleportation to travel between context zones, enhancing spatial memory and environmental presence.  
True-to-Scale Device Frames — pick up and hold mobile, tablet, or desktop frames at accurate dimensions; adjust viewing angle by changing body posture or hand position.  
Contextual Prototype Embedding — prototypes are displayed within virtual devices placed naturally in the environment (e.g., phone on café table, laptop on office desk).  
Environmental Controls — in certain areas, users can adjust lighting intensity and ambient sound levels via gesture-based sliders, immediately seeing/hearing the effect on prototype legibility.

![Sketch: Map of connected VR zones](link-to-image)

---

## Initial Testing Plan

**Specific interactions and features to test**  
Testing will focus on embodied navigation between café, public transport, and office zones, viewing prototypes on true-to-scale mobile, tablet, and desktop frames, adjusting lighting and ambient noise via gesture controls, and placing devices in realistic positions within each environment.

**Assumptions about how the concept will work**  
It is assumed that embodied navigation will feel more natural than menu-based switching, true-to-scale devices will improve accuracy in assessing layouts, environmental changes will reveal legibility and usability issues, and contextual placement will expose ergonomic and attention-related challenges.

**What needs to be known to validate or invalidate these assumptions and what data will be collected**  
Validation will require comparing navigation speed, accuracy, and usability across conditions. Data will include task times, error rates, reading speed, click accuracy, and environmental adjustments, alongside usability ratings, presence scores, workload measures, and qualitative feedback from observations and interviews.

