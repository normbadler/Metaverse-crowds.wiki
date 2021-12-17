Scaling Audiences and Crowds in the Metaverse

Norm Badler

December 16, 2021

Introduction

In Junior High School, I remember sitting in Gymnasium bleachers during boring school assemblies.  As my attention wandered, my eyes would relax and I would stare at the occupied bleachers on the other side of the room. I became fascinated that what happened is that I perceived only the movements of the people on the other side.  I could clearly see arm motions or gross body movements, to the exclusion of or inattention to the visually more static scene components.  Much later on, in graduate school, I came to understand what was happening as “change detection”, a fundamental step in aiding computational image understanding. 

We want to exploit, in reverse, this locally isolated and easily computed effect as the basis for animating large-scale seated or standing audiences.  In brief, the idea is to train a convolutional neural network (CNN) on actual images of audiences so that the CNN can itself generate large-scale simulations.  The input layers of a CNN should readily characterize local image region changes.  At least for more distant lower resolution audience participants, the CNN should generate visually plausible animated scenes without resorting to 3D articulated models or even host-initiated animation commands. The audience appearance is thus generated statistically from learned movement data. Additionally, it is reasonable to expect that some aspects of this statistical generation may be parametrizable, such as enthusiasm (energy) level and percentage of audience involved.

By off-loading the bulk of animated audience members to a local CNN process, more resources can be marshalled for close by, important, or foreground characters.  Traditionally, aggressive Level-of-Detail (LOD) systems maintain visual quality appropriate to character project height or size on screen. LOD methods use a variety of graphics techniques including multiple resolution joint rigs, local vertex shaders and instancing (for shape, color, and animation variety over a base 3D mesh), 2D billboards or textures (“imposters”), and point or volumetric primitives to substitute for a more detailed 3D meshes.  All of these methods are geared toward animating discrete characters.  When the characters are variants of one or a small number of base meshes these rendering and animation methods can be effective to 10K characters [https://developer.nvidia.com/gpugems/gpugems3/part-i-geometry/chapter-2-animated-crowd-rendering] [https://www.gamedev.net/forums/topic/703015-efficient-crowd-audience-rendering/5409581/].

Animating audiences

The extensively studied area of computational crowd modeling and rendering is heavily weighted toward animated pedestrians [A. Beacco, N. Pelechano, C. Andújar, "A Survey of Real-Time Crowd Rendering", Computer Graphics Forum, vol. 35, pp. 32, 2016].   Practical crowd scenes in movies are frequently accomplished via compositing smaller groups together [https://nofilmschool.com/2015/01/3-isnt-crowd-make-it-look-like-it-is-cinematography-tricks]. 

The graphical generation of static, non-pedestrian crowds  such as seated or standing participants in an arena or staged event  is not given particular attention outside the classic rendering techniques mentioned above. Crowd members are assumed to have locational goals and actively locomote toward them. The principal issues thus addressed in crowd simulation are anticipating collisions, path planning to avoid collisions, maintaining personal space, and progressing toward goals while navigating around other participants and obstacles.  Few studies have even considered that pressure from nearby agents may create non-goal-directed movements to accommodate such ambient forces.  One such study [L. Sun and N. Badler. "Exploring the consequences of crowd compression through physics-based simulation." Sensors 18(12), 4149, 2018] demonstrated forced movements and potentially severe injury consequences of such pressures. Another study [L. Chen, C.R. Jung, S.R. Musse, M. Moneimne, C. Wang, R. Fruchter, V. Bazjanac, G. Chen and N.I. Badler. "Crowd simulation incorporating thermal environments and responsive behaviors." Presence J., 26 (4), pp.436-452, Fall 2017] demonstrated that environmental factors such as heat or cold and human packing density (crowding) could give rise to spontaneous non-goal-directed movements to ameliorate such environmental discomforts. In a VR situation, animated agents who responded by moving out of the way of the VR user enhanced the user’s feeling of presence in the common space [N. Pelechano, C. Stocker, J. Allbeck and N. Badler. "Being a part of the crowd: Toward validating VR crowds using presence." Proceedings AAMAS Conference, 2008]. In animating audiences these pedestrian considerations have less importance than the overall visual effect of an engaged community.  If we desire large-scale, diverse, realistic, parameterized, and animated audiences, we need to refocus our implementations on the most salient group characteristics.

Aside from the situational characteristics of audiences, the participants themselves are not uniformly controlled.  In general, a scene may consist of two different categories of individuals: principal performers and audience agents.  The performers may be real/live or virtual.  Principal performers are fully animated (up to any rendering LOD considerations) for any agent situated in the audience environment .  The agents consist of three subcategories: Avatars, Surrogates, and NPCs. Every real user has an Avatar. Any Synthesized or AI agent is an NPC. A Surrogate has few or no user parameters; no AI, is mostly rendered after an initial 3D model load, possesses a possible graphical LOD tree, including lower resolution rigs, but is primarily animated based on crowd statistics.  

Privacy

The class of Surrogates as just defined appears to be novel in the crowd simulation literature. A slightly different categorization, focusing on privacy concerns, is proposed in [B. Falchuk, S. Loeb and R. Neff, "The Social Metaverse: Battle for Privacy," in IEEE Technology and Society Magazine, vol. 37, no. 2, pp. 52-61, June 2018]. They distinguish clones, mannequins, and disguises.  Clones are identical copies of a user’s avatar, typically distributed about to conceal the location of the “true” avatar. Clones are easy to display as multiple instances of a single model, but if the user’s avatar has a unique appearance, clones will be obvious and thus potentially visually disruptive. The clone concept does not overtly allow for differing behaviors among the clones, other than invisibility.  Mannequins are closer to our surrogate concept, but their mannequin is a single (unique) clone that may exhibit its own plausible behavior while the true avatar is elsewhere. Our surrogates are not limited to a single instance nor are they tied to any particular avatar, but they may well have their own procedurally generated behaviors. A disguise is a possibly random appearance generated to mask the identity (location) of the avatar.  Again, our surrogates need not be associated with an avatar and, if the avatar’s appearance is fundamental to the user’s desired persona, should not be randomly altered or re-clothed. Nonetheless, although these general privacy considerations appear to be orthogonal to our display goals they are potentially useful concepts when combined with our notions of NPCs and Surrogates. From a privacy perspective, avatars and multiple surrogates (generalized clones) plus NPCs seem sufficiently inclusive as well as privacy-sensitive.

Populating the environment

Within the arena, dance hall, performance space or stadium, agents will be a mix of live users (via their avatars or surrogates) and generated NPCs to fill all available seats/floor locations. Each avatar user will have a set of playable behaviors and an "enthusiasm" slider.  Enthusiasm (energy level) seems to be a good starting parameter.  Other behavioral controls are desirable and may be added to the user UI later, e.g., general emotion or personality controls.  Motion captured movements are allowed, too, subject to input device constraints. However, the envisioned system may function well without any significant motion capture other than the user’s enthusiasm level via slider or controller velocity.

The enthusiasm level for an avatar propagates to nearby NPC and surrogate neighbors.  Overlapping influences sum. Neighbors are determined by minimum 3D tile size, or a fixed neighbor space (e.g., 5x5 meters?). A pretty dense crowd would be 0.5 sq. m per agent, whether standing or seated. Neighboring agents can be precomputed since seats/locations are fixed/known.
Prior to render, agents are animated depending on parameters:
1.	distance to viewer 
2.	projected screen area
3.	enthusiasm threshold
4.	crowd behaviors
5.	optional “known” relationship 
The distance (1) and projected screen area (2) are computed from the tiles. Small enough agents can be replaced by surrogates.  Close agents are avatars. In between agents are a mix of appropriate LOD models and animation LOD.  The animations themselves may be generated independently of user inputs. See below. The enthusiasm level (3) is controlled by the application, although it may be set as a function of the participants’ enthusiasm level (mean? Mean of third quartile? Some experimentation needed.)  The enthusiasm threshold determines whether an avatar will be replaced by a surrogate. The optional (5) relationship is “known” forces an agent to remain an avatar provided it passes the (1) and (2) thresholds.

The consequence of these parameters should be that known (“friend”) agents see each other’s behaviors and can thus relate to and discuss them correctly.  It also means that not known (non-“friend”) agents can be rather arbitrarily animated. If we assume that a user will be unable to keep track of more than a hundred simultaneous “friends”, this offers personalized content within the current bounds of the sharding restriction while increasing the raw number of portrayed agents.

Surrogate motion involves four principal generic motion components:
1. Arm motions (side to side)
2. Arm motion (arm up or arm down)
3. Head motion (side to side; follows focus of attention such as ball or performer)
4. Head motion (up/down)

Instantiation of any motion type is based on a ML model created from real crowd video analyses (see below)

During a performance, motion cycles may be synced with primary music beat. E.g. 1 and 4.  Also 1+2 gives raised arm waves. All this processing may be computed at client, since there is no need to coordinate these motions across user instances.

Motion Propagation

The agents actually getting full animations are predicated on their locality to the viewing camera (tile culling), the enthusiasm level, and perhaps a “neighbor is known” relationship. The NPCs and Surrogates are influenced three ways:
•	Conventional contagion methods
•	Kisscam amplification
•	Machine learning animation
For contagion, group dynamics is based on neighboring avatars. E.g., if an avatar raises arms, it is likely to propagate to NPC neighbors (based on the overall enthusiasm parameter).  Likewise for seated agents,  arm side to side motions are triggered statistically based on overall crowd enthusiasm level (more = more movement).  This can be computed locally to save parameter transmission time.

Efficiency and culling [in progress still from this point on]

Kisscam: Using the tiles, an additional narrow frustum can be projected into the scene and used to magnify the (second) inset camera view. This zoomed view effectively decreases the distance to viewer parameter (1) so that a few agents will be immediately promoted to avatars if they are surrogates and not NPCs. This feature doesn’t make a lot of sense if the crowd is all NPCs because everyone real is virtually up front. [There is a nice economic issue here about how paying more gets you closer!]  The kisscam feature may be most useful as a tool to implement a command to “find X” where X is a friend, and “navigate over to X” to allow friend pairwise adjacency. That leads to interesting crowd behaviors if everyone in a group issues “navigate to X” commands for every X in their friend set who is in attendance.  These navigations are also subject to limits imposed by X being in a higher economic placement bracket.

Machine-Learned Motion Models: Computer Vision studies gather movement maps from crowd and audience videos.  ML is used to build motion models (such as a CNN) to statistically drive the animation appearance of surrogates, perhaps based on the simple movement types above.  All ML training is done prior to render, and the generation step does not involve any mesh processing after the initial scene render.  We need to survey how CNNs can be used to create such animated images.  A possible limiting factor will be extensive or rapid camera movement.

Experiments: Use video sources online for stadia and arena crowds with a fixed direction camera (no pan/zoom).  Simple successive image difference to set change sets. Interface time step? 0.1 sec? Can be coarse, but need to check. Useful statistics: percentage changing (as a function of observed crowd enthusiasm {estimated? Scale?); mean area of each change region (I’m assuming the resulting differences give numerous small change areas); extinction rate of set of regions over successive samples; mean direction of change over successive overlapping samples.  
Build an ML of the evolution of changed areas over time? Use this ML model to inform where to differentially render the scene (only in changed areas of significance).

Other

Other crowd observations which may be germaine: Pedestrians in a dense crowd amble, not walk. Height differences among agents mean rendering from mid-torso up is important (including T-shirt slogans/logos/textures); hairstyles and hats are almost always visible; carried objects are significant; stop and start locomotion prevalent, body size and types vary.

