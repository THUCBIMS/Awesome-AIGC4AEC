# Awesome-AIGC4AEC
Collecting papers about **potential** AIGC applications in the AEC industry.

![Awesome](https://awesome.re/badge.svg) ![Version](https://img.shields.io/badge/Version-1.0-ff69b4.svg) ![LastUpdated](https://img.shields.io/badge/LastUpdated-2026.12-lightgrey.svg) ![Topic](https://img.shields.io/badge/Topic-AIGC--For--AEC--Industry-yellow.svg?logo=github)

This is an awesome list of **potential** AIGC applications in the AEC industry. Wish it could be helpful for both academia and industry. (Still updating)

Please feel free to pull requests to add new resources or open issues for questions, discussion and collaborations.

## AEC AIGC Agents & Projects

High-impact foundation models, agentic tools, and open-source 3D generation projects with direct potential for AEC design, visualization, modeling, and world-building workflows.

* 3DCodeVerse: Exploring 3D Worlds as Code (Arxiv'26): A coding-agent framework for generating and refining editable 3D objects and scenes through execution checks, spatial measurements, and visual feedback. Its Blender Python, CadQuery, and Three.js workflows offer potential for AEC design modeling, visualization, and procedural scene generation. [[Project]](https://3dcodeverse.com/) [[Paper]](https://arxiv.org/pdf/2610.22341) [[Code]](https://github.com/gaoypeng/3dcodeverse)

* GPT-6 Astra: OpenAI's frontier agentic model, demonstrated modeling a house in Blender and turning it into a walkable Unreal Engine 5 scene for design exploration and client preview. [[Project]](https://openai.com/index/gpt-6-astra/)

* Blender MCP: A widely adopted MCP integration that lets LLM agents control Blender for 3D modeling, scene editing, rendering, and asset-generation workflows. [[Project]](https://mcp-for-blender.com/) [[Code]](https://github.com/ahujasid/blender-mcp)

* Hunyuan3D-2: Tencent's high-resolution text/image-to-3D asset generation system with geometry and texture generation for production-oriented 3D content creation. [[Project]](https://3d.hunyuan.tencent.com/) [[Code]](https://github.com/Tencent-Hunyuan/Hunyuan3D-2)

* TRELLIS.2: Microsoft's native and compact structured-latent framework for high-quality 3D generation, providing a strong open-source backbone for image-to-3D and downstream design workflows. [[Code]](https://github.com/microsoft/TRELLIS.2)

* threestudio: A unified and extensible framework for text-to-3D and image-to-3D content generation, widely used for prototyping and integrating generative 3D methods. [[Code]](https://github.com/threestudio-project/threestudio)

* ComfyUI-3D-Pack: A popular 3D extension suite for ComfyUI that integrates mesh, UV texture, 3D Gaussian Splatting, NeRF, and multiple image-to-3D generation models into node-based workflows. [[Code]](https://github.com/MrForExample/ComfyUI-3D-Pack)

* HunyuanWorld: Tencent's open-source 3D world generation project for creating immersive, explorable, and interactive 3D environments from text or images. [[Project]](https://3d.hunyuan.tencent.com/sceneTo3D) [[Code]](https://github.com/Tencent-Hunyuan/HunyuanWorld-1.0)

* CADground: Open-source 3D agent harness that gives AI agents a virtual drone to inspect and measure real-world scans and reconstruct editable CAD geometry. [[Code]](https://github.com/flatlogic/cadground) [[Example]](https://github.com/flatlogic/cadground/blob/master/docs/first-measurement.md)

## Object Scale

### Mesh Design

* From Parts to Sim: Bottom-Up Autoregressive Generation of Sim-Ready 3D Assets (Arxiv'26) [[Project]](https://yinoqifu00.github.io/parts-to-sim/) [[Paper]](https://arxiv.org/pdf/2612.39800)

* BVHMesh: Face-First Mesh Generation on a Bounding Volume Hierarchy (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2612.33031) [[Code]](https://github.com/sig-pku/BvhMesh)

* E-SDS: Energy-guided Score Distillation Sampling for Realistic Text-to-3D Synthesis (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2612.27926)

* SILSA: Sliding-Window Slice Latents for Topology-Preserving High-Resolution 3D Generation (NeurIPS'26) [[Paper]](https://arxiv.org/pdf/2610.02201)

* AtlasField: Learning Textured 3D Assets as Continuous Atlases (Arxiv'26) [[Project]](https://slava.graphics/atlasfield/) [[Paper]](https://arxiv.org/pdf/2612.08203)

* Mesh BDF: Barycentric Dominance Field for 3D Native Mesh Generation (NeurIPS'26) [[Project]](https://gaochao-s.github.io/pages/MeshBDF/) [[Paper]](https://arxiv.org/pdf/2606.31777) [[Code]](https://github.com/gaochao-s/MeshBDF)

* TopoRefine: Geometry-Guided Topology Refinement for Native 3D Generation (Arxiv'26) [[Project]](https://seven7sun.github.io/TopoRefine/) [[Paper]](https://arxiv.org/pdf/2612.05606)

* BLIP-3D: Fully Open Recipe and Data for Unified Text-to-3D and Image-to-3D Generation (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2612.04855) [[Code]](https://github.com/SalesforceAIResearch/BLIP-3D)

* SimSure: Towards Behavior Guarantees for Interactive 3D Assets (Arxiv'26) [[Project]](https://sjauhri.github.io/simsure/) [[Paper]](https://arxiv.org/pdf/2612.04156)

* Spe3DUp: Faithful Trajectory Distillation for Fast Image-to-3D Generation (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2611.34141)

* Target-Part Preference Optimization for Part-Aware 3D Generation (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2611.30472)

* Direct3D-V3: Latent-Free Diffusion Transformers in the Native Voxel Domain (Arxiv'26) [[Project]](https://dreamtechai.github.io/Direct3D-V3/) [[Paper]](https://arxiv.org/pdf/2611.26511) [[Code]](https://github.com/DreamTechAI/Direct3D-V3)

* Sprint3D: Accelerating End-to-End 3D Asset Generation through Pipeline Optimization (Arxiv'26) [[Project]](https://alaya-lab.github.io/sprint3d/) [[Paper]](https://arxiv.org/pdf/2611.16701) [[Code]](https://github.com/AlayaLab/sprint3d)

* JoVox: Joint Hierarchical Flow Matching for Lightweight Voxel Generation (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2611.10690)

* ArtCrafter: Feed-Forward Generation of Articulated 3D Object with Analytic Joint Derivation (NeurIPS'26) [[Paper]](https://arxiv.org/pdf/2611.07658)

* SeMo3D: Unifying 3D Generation, Editing, and Completion via Selective Modeling (Arxiv'26) [[Project]](https://xiaokunsun.github.io/SeMo3D.github.io/) [[Paper]](https://arxiv.org/pdf/2611.02568)

* PhysAg3D: Bridging 3D Generative and Agentic Models for High-Fidelity and Physically-Interactive Assets (Arxiv'26) [[Project]](https://supra-3d.github.io/PhysAg3D/) [[Paper]](https://arxiv.org/pdf/2610.39924) [[Code]](https://github.com/Supra-3D/PhysAg3D)

* A Unified Framework for Image-to-3D Part Generation via Variable Granularity (NeurIPS'26) [[Paper]](https://arxiv.org/pdf/2610.31671) [[Code]](https://github.com/Gucci233/FlexPart)

* Seeing Both the Forest and the Trees: Reusing Holistic 3D Priors for Part-Decomposed Generation (NeurIPS'26) [[Project]](https://zhao-yiqun.github.io/structparts/) [[Paper]](https://arxiv.org/pdf/2610.21850) [[Code]](https://github.com/zhao-yiqun/structparts-code)

* MoCA: Mixture-of-Components Attention for Scalable Compositional 3D Generation (NeurIPS'26) [[Project]](https://lizhiqi49.github.io/MoCA/) [[Paper]](https://arxiv.org/pdf/2512.07628)

* Octrees as an Explicit 3D Language (Arxiv'26) [[Project]](https://plurato.github.io/OctLLM-page/) [[Paper]](https://arxiv.org/pdf/2610.02388) [[Code]](https://github.com/octree-nn/octllm)

* Flow Matching Reinforcement for 3D Mesh Generation via Dynamic Homing Optimization (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2610.01233)

* Seg3DParts: Segmentation-Grounded Controllable Part-Level 3D Generation (NeurIPS'26) [[Paper]](https://arxiv.org/pdf/2609.36918)

* OREO: Fidelity Alignment in 3D Generation via On-the-fly Rendering-Editing Optimization (ECCV'26) [[Project]](https://theericma.github.io/oreo/) [[Paper]](https://arxiv.org/pdf/2609.29788)

* Know3D: Prompting 3D Generation with Knowledge from Vision-Language Models (ECCV'26) [[Paper]](https://arxiv.org/pdf/2603.22782)

* DiffGI: Differentiable Geometry Images for High-Fidelity Thin-Shell 3D Generation (ECCV'26) [[Project]](https://ejshim.github.io/diffgi/) [[Paper]](https://arxiv.org/pdf/2607.13365)

* ROAR-3D: Routing Arbitrary Views for High-Fidelity 3D Generation (ECCV'26) [[Project]](https://roar-3d.github.io/) [[Paper]](https://arxiv.org/pdf/2605.21121)

* Ultra3D: Efficient and High-Fidelity 3D Generation with Part Attention (ECCV'26) [[Paper]](https://arxiv.org/pdf/2507.17745)

* SuperVoxelGPT: Adaptive and Ordered 3D Tokenization for Autoregressive Shape Generation (ECCV'26) [[Paper]](https://arxiv.org/pdf/2605.29655)

* Interact3D: Compositional 3D Generation of Interactive Objects (ECCV'26) [[Paper]](https://arxiv.org/pdf/2603.16085)

* DreamPartGen: Semantically Grounded Part-Level 3D Generation via Collaborative Latent Denoising (ECCV'26) [[Paper]](https://arxiv.org/pdf/2603.19216)

* KaiNinja: Extending Native 3D Generators to the Part Level (Arxiv'26) [[Project]](https://alaya-lab.github.io/KaiNinja/) [[Paper]](https://arxiv.org/pdf/2609.15659)

* SAM3D-Part: Interactive Part Selection and Generation from 3D Objects (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2609.15639) [[Code]](https://github.com/Jiahao620/sam3d-part)

* Guiding Image-to-3D Generation with Test-Time Partial Observations (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2609.10531)

* ViSculpt: Visual-Centric Agentic Geometry Editing (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2608.24169)

* Luce: Relightable Gaussians for 3D Asset Generation (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2608.23943)

* Block3D: Efficient Text-to-3D Generation via Block-Wise Diffusion (Arxiv'26) [[Project]](https://alexandertsui.github.io/block3d/) [[Paper]](https://arxiv.org/pdf/2608.19567)

* SemanticSlider3D: Training-Free Continuous Semantic Editing for 3D Objects (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2608.18560)

* ROAD: Reciprocal-Objective Alignment of Discriminative Semantics for 3D Shape Generation (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2607.28581) [[Code]](https://github.com/H-EmbodVis/ROAD)

* UMI3D: Robust 3D Generation on Unconstrained Multi-Image Inputs via Simultaneous Focus Cross-Attention Routing (Arxiv'26) [[Project]](https://umi3d-project.github.io/) [[Paper]](https://arxiv.org/pdf/2607.24298) [[Code]](https://github.com/quzefan/UMI3D)

* Text-Image Conditioned 3D Generation (CVPR'26) [[Paper]](https://openaccess.thecvf.com/content/CVPR2026/papers/Cen_Text-Image_Conditioned_3D_Generation_CVPR_2026_paper.pdf)

* Native and Compact Structured Latents for 3D Generation (CVPR'26) [[Paper]](https://openaccess.thecvf.com/content/CVPR2026/papers/Xiang_Native_and_Compact_Structured_Latents_for_3D_Generation_CVPR_2026_paper.pdf)

* FullPart: Generating each 3D Part at Full Resolution (ICLR'26) [[Paper]](https://openreview.net/pdf?id=QlRlE7a1p4)

* RelaxFlow: Text-Driven Amodal 3D Generation (ICML'26 spotlight) [[Paper]](https://openreview.net/pdf?id=UamxHbDR3p)

* PhysForge: Generating Physics-Grounded 3D Assets for Interactive Virtual World (ICML'26) [[Paper]](https://openreview.net/pdf?id=BBIcqAryty)

* 3DTopia-XL: Scaling High-quality 3D Asset Generation via Primitive Diffusion (CVPR'25 highlight) [[Project]](https://3dtopia.github.io/3DTopia-XL/) [[Paper]](https://arxiv.org/pdf/2409.12957) [[Code]](https://github.com/3DTopia/3DTopia-XL)

* Turbo3D: Ultra-fast Text-to-3D Generation (CVPR'25) [[Paper]](https://openaccess.thecvf.com/content/CVPR2025/papers/Hu_Turbo3D_Ultra-fast_Text-to-3D_Generation_CVPR_2025_paper.pdf)

* Step1X-3D: Towards High-Fidelity and Controllable Generation of Textured 3D Assets (Arxiv'25) [[Paper]](https://arxiv.org/pdf/2505.07747) [[Code]](https://github.com/stepfun-ai/Step1X-3D)

### Parametric Design

* Clarify Before You Draw: Proactive Agents for Robust Text-to-CAD Generation (ICML'26) [[Paper]](https://arxiv.org/pdf/2602.03045) [[Code]](https://github.com/BoYuanVisionary/Pro-CAD)

* Articraft: An Agentic System for Scalable Articulated 3D Asset Generation (NeurIPS'26) [[Paper]](https://arxiv.org/pdf/2605.15187) [[Code]](https://github.com/mattzh72/articraft)

* Code Any Shape: Feedforward 3D Program Generation from a Single Image (Arxiv'26) [[Project]](https://dyfcalid.github.io/code-any-shape/) [[Paper]](https://arxiv.org/pdf/2612.11712)

* CADeau: Multimodal Generation of CAD Models from Text and Images (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2612.10754)

* VISTA-CAD: Vision-Informed Structured Text-to-Parametric CAD with Deterministic Verification (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2612.02631)

* Controllable CAD Generation and Interactive Editing of Fluid Rotors (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2611.33617)

* BRepA: Graph-Based B-Rep Pretraining for Unified CAD Understanding and Generation (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2611.22903)

* Bridging Tokens and Geometry: Token-wise 3D Supervision for CAD Generation (ICML'26) [[Paper]](https://proceedings.mlr.press/v306/guan26g.html) [[Code]](https://github.com/JumpJumpTigger-GYJ/A3PL)

* SPADA: A Verifiable Test-Driven Agent for Controllable Parametric CAD Assembly Generation (ICML'26) [[Paper]](https://proceedings.mlr.press/v306/zheng26q.html)

* Rethinking Human Intent-to-CAD: Parametric CAD Model Generation via Cooperative Multi-Task Alignment and Spatial-Aware Reinforcement Learning (ICML'26) [[Project]](https://zqwlearning.github.io/HiCAD/) [[Paper]](https://proceedings.mlr.press/v306/zhang26de.html) [[Code]](https://github.com/zqwlearning/HiCAD-Code)

* Towards High-Fidelity CAD Generation via LLM-Driven Program Generation and Text-Based B-Rep Primitive Grounding (ICML'26) [[Paper]](https://proceedings.mlr.press/v306/li26jd.html) [[Code]](https://github.com/JohanStackk/FutureCAD)

* SurfScaff3D: Bridging Geometric and Semantic Representations for LLM-based 3D Object Generation (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2611.11678)

* GOPR-CAD: Graph-of-Operations Progressive Reasoning for CAD Generation (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2611.11470)

* PhyCAD: Physics-Aware Text-to-CAD Generation via Hierarchical Reinforcement Learning (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2611.09401)

* IterCAD: An Iterative Multimodal Agent for Visually-Grounded CAD Generation and Editing (EMNLP'26) [[Paper]](https://aclanthology.org/2026.emnlp-main.1466/)

* Composable CAD: Sketch-to-CAD Program Synthesis in Parts (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2611.01165)

* CRAFT: Corrective and Robust Multi-Agent Framework for Text-to-Parametric CAD (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2611.00076) [[Code]](https://github.com/idealab-isu/CRAFT)

* RFW-A: Agentic Procedural Generation of 400K Articulated Assets over 500 Categories (Arxiv'26) [[Project]](https://brain-labbb.github.io/RFW_A_web/) [[Paper]](https://arxiv.org/pdf/2610.40333)

* CAD-WAM: Anticipating Geometry for Text-to-CAD Generation (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2610.39306) [[Code]](https://github.com/Lzy-1037/CAD-WAM)

* GraphCAD: Geometry-Aware Diffusion on Edge-Adjacency Graphs for CAD Generation (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2610.30974)

* Can It Actually Work? Synthesizing Functional CAD Mechanisms (Arxiv'26) [[Project]](https://thegenlab.ai/funcad/) [[Paper]](https://arxiv.org/pdf/2610.26861)

* DeciCAD: Harness-Grounded Learning of Action Policies for CAD Agents (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2610.21755)

* DrawingsDreamer: A Unified Multi-View Engineering Drawings Generation Model (NeurIPS'26) [[Paper]](https://arxiv.org/pdf/2609.35242)

* Intent2CAD: How Semantic-Parametric Supervision Shapes Text-to-CAD Generation (NeurIPS'26)

* DreamCAD: Scaling Multi-modal CAD Generation using Differentiable Parametric Surfaces (ECCV'26) [[Project]](https://sadilkhan.github.io/dreamcad2026/) [[Paper]](https://arxiv.org/pdf/2603.05607)

* Pointer-CAD v2: Plan-Then-Construct CAD Generation with Dimension-Aware Parametric Precision (ECCV'26) [[Paper]](https://arxiv.org/pdf/2606.29301)

* CIT-CAD: Constraint Intent Tree-based CAD Code Generation and Verification (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2609.07434)

* Procedura: Agentic 3D Modeling with Procedural Control (Arxiv'26) [[Project]](https://spatiaos.github.io/projects/procedura/) [[Paper]](https://arxiv.org/pdf/2608.26238)

* aDSL: Agentic 3D Creation via Joint Agent-Program Design (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2608.17975) [[Code]](https://github.com/sig-pku/aDSL)

* Test-Time Scaling for CAD Generation via Verifier-Free Consensus Selection (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2608.09706)

* TOOLCAD: Exploring Tool-Using Large Language Models in Text-to-CAD Generation with Reinforcement Learning (ACL'26) [[Paper]](https://aclanthology.org/2026.findings-acl.1160.pdf)

* CADMate: Generating CAD Assembly Plan with Geometric Chain-of-Thought and Spatial Physical Rewards (ACL'26) [[Paper]](https://aclanthology.org/2026.acl-long.834.pdf)

* RA-CAD: Learning Post-Execution Critique for State-Aware Text-to-CAD Generation (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2608.05714)

* TraceCAD: Trace-Guided Repair for Agentic CAD Generation (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2608.03062)

* CADFS: A Big CAD Program Dataset and Framework for Computer-Aided Design with Large Language Models (CVPR'26) [[Paper]](https://openaccess.thecvf.com/content/CVPR2026/papers/Pyatov_CADFS_A_Big_CAD_Program_Dataset_and_Framework_for_Computer-Aided_CVPR_2026_paper.pdf)

* CAD-Refiner: A Unified Framework for CAD Generation and Iterative Editing (CVPR'26) [[Paper]](https://openaccess.thecvf.com/content/CVPR2026/papers/Yuan_CAD-Refiner_A_Unified_Framework_for_CAD_Generation_and_Iterative_Editing_CVPR_2026_paper.pdf)

* Bidirectional Query-Driven Generation of Parametric CAD Sketch (CVPR'26) [[Paper]](https://openaccess.thecvf.com/content/CVPR2026/papers/Liu_Bidirectional_Query-Driven_Generation_of_Parametric_CAD_Sketch_CVPR_2026_paper.pdf)

* How Can Large Language Models Help Humans in Design and Manufacturing? (Arxiv'23) [[Paper]](https://arxiv.org/pdf/2307.14377)

### Texture Design

* SteerSlider: Continuous Appearance Editing of 3D Assets (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2612.01602)

* One Code per Material: Neural Representation and Generation of Measured BTFs (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2611.20948)

* MIKU: Material Invariance and Knowledge Unification for PBR Generation (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2611.07354)

* RouTex: Multi-reference 3D Texture Generation by Reprogramming Rotary Position Encoding (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2611.06070)

* SUPRA-TEX: 3D Generation with Super-Aligned Texture (Arxiv'26) [[Project]](https://supra-3d.github.io/supratex/) [[Paper]](https://arxiv.org/pdf/2610.22352) [[Code]](https://github.com/Supra-3D/supra-tex)

* Texture Space Material Diffusion (Arxiv'26) [[Project]](https://nvlabs.github.io/texdiffusion/) [[Paper]](https://arxiv.org/pdf/2609.37654)

* MatLoom: Layered Text-to-Material Generation in a Compact Program Space (Arxiv'26) [[Project]](https://yflam1.github.io/matloom/) [[Paper]](https://arxiv.org/pdf/2609.40322) [[Code]](https://github.com/yflam1/matloom)

* DirectUV: Image-Conditioned UV Texture Generation with Surface-Aware Positional Encoding (NeurIPS'26) [[Paper]](https://arxiv.org/pdf/2609.34651)

* Does Native 3D Texture Generation Necessarily Require 3D Assets for Training? (Arxiv'26) [[Project]](https://github.com/wangjiangshan0725/Tex-Zero) [[Paper]](https://arxiv.org/pdf/2609.34621)

* Material Apprentice: Reflecting Process Expertise in Procedural Material Generation (ECCV'26) [[Project]](https://materialapprentice.github.io/) [[Paper]](https://arxiv.org/pdf/2607.13318)

* GLOSS: Geometric Local Self-Similarity Learning for Faithful Reference-Guided Texture Fill (Arxiv'26) [[Project]](https://chenyuecai.github.io/gloss-page/) [[Paper]](https://arxiv.org/pdf/2608.25461)

* TEXTRIX: Latent Attribute Grid for Native Texture Generation and Beyond (CVPR'26) [[Paper]](https://openaccess.thecvf.com/content/CVPR2026/papers/Zeng_TEXTRIX_Latent_Attribute_Grid_for_Native_Texture_Generation_and_Beyond_CVPR_2026_paper.pdf)

* NaTex: Seamless Texture Generation as Latent Color Diffusion (CVPR'26) [[Paper]](https://openaccess.thecvf.com/content/CVPR2026/papers/Lai_NaTex_Seamless_Texture_Generation_as_Latent_Color_Diffusion_CVPR_2026_paper.pdf)

* CaliTex: Geometry-Calibrated Attention for View-Coherent 3D Texture Generation (CVPR'26) [[Paper]](https://openaccess.thecvf.com/content/CVPR2026/papers/Liu_CaliTex_Geometry-Calibrated_Attention_for_View-Coherent_3D_Texture_Generation_CVPR_2026_paper.pdf)

* MatLat: Material Latent Space for PBR Texture Generation (CVPR'26) [[Project]](https://matlat-proj.github.io/) [[Paper]](https://openaccess.thecvf.com/content/CVPR2026/papers/Yeo_MatLat_Material_Latent_Space_for_PBR_Texture_Generation_CVPR_2026_paper.pdf)

* StableMaterials: Enhancing Diversity in Material Generation via Semi-Supervised Learning (CVPR'26) [[Project]](https://gvecchio.com/stablematerials) [[Paper]](https://openaccess.thecvf.com/content/CVPR2026/papers/Vecchio_StableMaterials_Enhancing_Diversity_in_Material_Generation_via_Semi-Supervised_Learning_CVPR_2026_paper.pdf)

* MaterialMVP: Illumination-Invariant Material Generation via Multi-view PBR Diffusion (ICCV'25 highlight) [[Paper]](https://arxiv.org/pdf/2503.10289)

* Material Anything: Generating Materials for Any 3D Object via Diffusion (CVPR'25) [[Paper]](https://arxiv.org/pdf/2411.15138)

* TexGaussian: Generating High-quality PBR Material via Octree-based 3D Gaussian Splatting (CVPR'25) [[Project]](https://3d-aigc.github.io/TexGaussian/) [[Paper]](https://arxiv.org/pdf/2411.19654)

* UniTEX: Universal High Fidelity Generative Texturing for 3D Shapes (Arxiv'25) [[Paper]](https://arxiv.org/pdf/2505.23253)

* TexGen: Text-Guided 3D Texture Generation (ECCV'24) [[Paper]](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/05550.pdf)

* Make-it-Real: Unleashing Large Multimodal Model's Ability for Painting 3D Objects with Realistic Materials (Arxiv'24) [[Project]](https://sunzey.github.io/Make-it-Real/) [[Paper]](https://arxiv.org/pdf/2404.16829) [[Code]](https://github.com/Aleafy/Make_it_Real/)

* MaPa: Text-driven Photorealistic Material Painting for 3D Shapes (SIGGRAPH'24) [[Project]](https://zhanghe3z.github.io/MaPa/) [[Paper]](https://github.com/zhanghe3z/MaPa/releases/download/paper/2024_SIGGRAPH_PaintMat_arxiv.6.pdf)

* DreamPBR: Text-driven Generation of High-resolution SVBRDF with Multi-modal Guidance (Arxiv'24) [[Paper]](https://arxiv.org/pdf/2404.14676)

* FlashTex: Fast Relightable Mesh Texturing with LightControlNet (Arxiv'24) [[Project]](https://flashtex.github.io/) [[Paper]](https://arxiv.org/pdf/2402.13251)

* Paint-it: Text-to-Texture Synthesis via Deep Convolutional Texture Map Optimization and Physically-Based Rendering (CVPR'24) [[Project]](https://kim-youwang.github.io/paint-it) [[Paper]](https://kim-youwang.github.io/media/paint-it/paint-it.pdf) [[Code]](https://github.com/postech-ami/paint-it)

* TextureDreamer: Image-guided Texture Synthesis through Geometry-aware Diffusion (Arxiv'24) [[Project]](https://texturedreamer.github.io/) [[Paper]](https://arxiv.org/pdf/2401.09416)

* Collaborative Control for Geometry-Conditioned PBR Image Generation (Arxiv'24) [[Project]](https://unity-research.github.io/holo-gen/) [[Paper]](https://github.com/unity-research/holo-gen/releases/download/paper/paper.pdf)

* Single Mesh Diffusion Models with Field Latents for Texture Generation (CVPR'24) [[Project]](https://single-mesh-diffusion.github.io/) [[Paper]](https://arxiv.org/pdf/2312.09250) [[Code]](https://github.com/google-research/google-research/tree/master/mesh_diffusion)

* Paint3D: Paint Anything 3D with Lighting-Less Texture Diffusion Models (Arxiv'23) [[Project]](https://paint3d.github.io/) [[Paper]](https://arxiv.org/pdf/2312.13913) [[Code]](https://github.com/OpenTexture/Paint3D)

* Text-Guided Texturing by Synchronized Multi-View Diffusion (Arxiv'23) [[Paper]](https://arxiv.org/pdf/2311.12891) [[Code]](https://github.com/LIU-Yuxin/SyncMVD)

* Fantasia3D: Disentangling Geometry and Appearance for High-quality Text-to-3D Content Creation (ICCV'23) [[Project]](https://fantasia3d.github.io/) [[Paper]](https://fantasia3d.github.io/assets/Fantasia3D.pdf) [[Code]](https://github.com/Gorilla-Lab-SCUT/Fantasia3D)

* TexFusion: Synthesizing 3D Textures with Text-Guided Image Diffusion Models (ICCV'23) [[Project]](https://research.nvidia.com/labs/toronto-ai/texfusion/) [[Paper]](https://research.nvidia.com/labs/toronto-ai/texfusion/static/iccv2023_texfusion.pdf)

* Text2Tex: Text-driven Texture Synthesis via Diffusion Models (ICCV'23) [[Project]](https://daveredrum.github.io/Text2Tex/) [[Paper]](https://daveredrum.github.io/Text2Tex/static/Text2Tex.pdf) [[Code]](https://github.com/daveredrum/Text2Tex)

* TEXTure: Text-Guided Texturing of 3D Shapes (SIGGRAPH'23) [[Project]](https://texturepaper.github.io/TEXTurePaper/) [[Paper]](https://arxiv.org/pdf/2302.01721) [[Code]](https://github.com/TEXTurePaper/TEXTurePaper)

* Text2Mesh: Text-Driven Neural Stylization for Meshes (CVPR'22) [[Project]](https://threedle.github.io/text2mesh/) [[Paper]](https://arxiv.org/pdf/2112.03221) [[Code]](https://github.com/threedle/text2mesh)

## Room Scale

### Mesh Design

* SceneRoll: Stable Unbounded 3D Gaussian Scene Generation with Diffusion Forcing (Arxiv'26) [[Project]](https://leokeber.github.io/projects/SceneRoll/) [[Paper]](https://arxiv.org/pdf/2612.29054)

* SoftPAT3D: Physics-Augmented Text-to-3D Scene Generation with Deformables (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2611.11087)

* Bri3D: Bridging the Object-Scene Gap in Single-Image 3D Generation via Scene-Anchor (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2611.07961)

* VoxLution: Evolving Voxels for High-Fidelity 3D Scene Generation (Arxiv'26) [[Project]](https://daoyig.github.io/VoxLution/) [[Paper]](https://arxiv.org/pdf/2610.41501)

* Any 3D Scene is Worth 1K Tokens: 3D-Grounded Representation for Scene Generation at Scale (NeurIPS'26) [[Project]](https://wswdx.github.io/3DRAE/) [[Paper]](https://arxiv.org/pdf/2604.11331)

* GaussianGPT: Towards Autoregressive 3D Gaussian Scene Generation (ECCV'26) [[Project]](https://nicolasvonluetzow.github.io/GaussianGPT/) [[Paper]](https://arxiv.org/pdf/2603.26661)

* Scene Generation at Absolute Scale: Utilizing Semantic and Geometric Guidance From Text for Accurate and Interpretable 3D Indoor Scene Generation (ECCV'26) [[Paper]](https://arxiv.org/pdf/2603.13910)

* WorldMesh: Generating Navigable Multi-Room 3D Scenes via Mesh-Conditioned Image Diffusion (ECCV'26) [[Project]](https://mschneider456.github.io/world-mesh/) [[Paper]](https://arxiv.org/pdf/2603.22972) [[Code]](https://github.com/mschneider456/worldmesh)

* InSpace: Structure-Aware 3D Indoor Scene Generation from a Single 360° Image (ECCV'26) [[Project]](https://kookie12.github.io/InSpace-Project-Page/) [[Paper]](https://arxiv.org/pdf/2607.03990)

* OneWorld: Taming Scene Generation with 3D Unified Representation Autoencoder (ECCV'26) [[Paper]](https://arxiv.org/pdf/2603.16099) [[Code]](https://github.com/SensenGao/OneWorld)

* GeoWorld: Providing Full-frame Geometry Features to Facilitate 3D Scene Generation (ECCV'26) [[Project]](https://peaes.github.io/GeoWorld/) [[Paper]](https://arxiv.org/pdf/2511.23191) [[Code]](https://github.com/peaes/GeoWorld)

* SpatialCrafter: Single Image World Modeling with Generative 3D Proxies (Arxiv'26) [[Project]](https://fangchuan.github.io/SpatialCrafter/) [[Paper]](https://arxiv.org/pdf/2608.27073)

* I-Scene: 3D Instance Models are Implicit Generalizable Spatial Learners (CVPR'26) [[Project]](https://luling06.github.io/I-Scene-project/) [[Paper]](https://openaccess.thecvf.com/content/CVPR2026/papers/Ling_I-Scene_3D_Instance_Models_are_Implicit_Generalizable_Spatial_Learners_CVPR_2026_paper.pdf)

* MANSION: Multi-floor lANguage-to-3D Scene generatIOn for loNg-horizon tasks (CVPR'26) [[Paper]](https://openaccess.thecvf.com/content/CVPR2026/papers/Che_MANSION_Multi-floor_lANguage-to-3D_Scene_generatIOn_for_loNg-horizon_tasks_CVPR_2026_paper.pdf)

* SceneMaker: Open-set 3D Scene Generation with Decoupled De-occlusion and Pose Estimation Model (CVPR'26) [[Project]](https://idea-research.github.io/SceneMaker/) [[Paper]](https://openaccess.thecvf.com/content/CVPR2026/papers/Shi_SceneMaker_Open-set_3D_Scene_Generation_with_Decoupled_De-occlusion_and_Pose_CVPR_2026_paper.pdf)

* Pano3DComposer: Feed-Forward Compositional 3D Scene Generation from Single Panoramic Image (CVPR'26) [[Paper]](https://openaccess.thecvf.com/content/CVPR2026/papers/Qiu_Pano3DComposer_Feed-Forward_Compositional_3D_Scene_Generation_from_Single_Panoramic_Image_CVPR_2026_paper.pdf)

* TIMI: Training-Free Image-to-3D Multi-Instance Generation with Spatial Fidelity (ICML'26) [[Paper]](https://openreview.net/pdf?id=0CiahYXWsk)

* HouseCrafter: Lifting Floorplans to 3D Scenes with 2D Diffusion Models (ICCV'25 highlight) [[Project]](https://neu-vi.github.io/houseCrafter/) [[Paper]](https://arxiv.org/pdf/2406.20077) [[Code]](https://github.com/neu-vi/houseCrafter)

* SceneFactor: Factored Latent 3D Diffusion for Controllable 3D Scene Generation (CVPR'25) [[Project]](https://alexeybokhovkin.github.io/scenefactor/) [[Paper]](https://arxiv.org/pdf/2412.01801)

* Layout2Scene: 3D Semantic Layout Guided Scene Generation via Geometry and Appearance Diffusion Priors (Arxiv'25) [[Paper]](https://arxiv.org/pdf/2501.02519)

* ArtiScene: Language-Driven Artistic 3D Scene Generation Through Image Intermediary (CVPR'25) [[Paper]](https://openaccess.thecvf.com/content/CVPR2025/papers/Gu_ArtiScene_Language-Driven_Artistic_3D_Scene_Generation_Through_Image_Intermediary_CVPR_2025_paper.pdf)

* DreamScene: 3D Gaussian-based Text-to-3D Scene Generation via Formation Pattern Sampling (ECCV'24) [[Paper]](https://arxiv.org/pdf/2404.03575)

* AnyHome: Open-Vocabulary Generation of Structured and Textured 3D Homes (Arxiv'24) [[Project]](https://freddierao.github.io/AnyHome/) [[Paper]](https://arxiv.org/pdf/2312.06644) [[Code]](https://github.com/FreddieRao/anyhome_github)

* Frankenstein: Generating Semantic-Compositional 3D Scenes in One Tri-Plane (Arxiv'24) [[Paper]](https://arxiv.org/pdf/2403.16210)

* External Knowledge Enhanced 3D Scene Generation from Sketch (Arxiv'24) [[Paper]](https://arxiv.org/pdf/2403.14121)

* DreamScene360: Unconstrained Text-to-3D Scene Generation with Panoramic Gaussian Splatting (Arxiv'24) [[Project]](https://dreamscene360.github.io/) [[Paper]](https://arxiv.org/pdf/2404.06903)

* Text2Room: Extracting Textured 3D Meshes from 2D Text-to-Image Models (ICCV'23) [[Project]](https://lukashoel.github.io/text-to-room/) [[Paper]](https://lukashoel.github.io/text-to-room/static/images/Text2Room.pdf) [[Code]](https://github.com/lukasHoel/text2room)

* SceneWiz3D: Towards Text-guided 3D Scene Composition (Arxiv'23) [[Project]](https://zqh0253.github.io/SceneWiz3D/) [[Paper]](https://zqh0253.github.io/SceneWiz3D/media/scenewiz3d.pdf) [[Code]](https://github.com/zqh0253/SceneWiz3D)

* Ctrl-Room: Controllable Text-to-3D Room Meshes Generation with Layout Constraints (Arxiv'23) [[Paper]](https://arxiv.org/pdf/2310.03602v1)

### Parametric Design

* World2Code: Rethinking the Role of Video Diffusion in Code World Models (Arxiv'26) [[Project]](https://kevinwang363.github.io/World2Code/) [[Paper]](https://arxiv.org/pdf/2612.41084)

* ElasticFit: Fit-Aware 3D Object Insertion via VLM Reasoning and Generative Adaptation (NeurIPS'26) [[Paper]](https://arxiv.org/pdf/2610.07460)

* PromptMorph: LLM-Driven Workflow for Text-to-3D Parametric Modeling in Architecture (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2612.27304)

* CoReGen: Coupled Planning and Hierarchical Revision for Physically Interactive Building-Scale Scene Generation (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2612.21056)

* HoloCode: A Code-Centric Multi-Agent Framework for Image-to-3D Scene Generation (NeurIPS'26) [[Project]](https://holocode3d.github.io/) [[Paper]](https://arxiv.org/pdf/2612.11499) [[Code]](https://github.com/holocode3d/HoloCode)

* CoPlan: Interactive Floorplan Co-Design with Structured Spatial Reasoning and Adaptive Memory (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2612.05197)

* Spatial Precedent as Generative Resource: A Retrieval and Adaptation Framework for Residential Floor Plan Design (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2612.00528)

* PreferenceScene: Personalized Indoor Scene Synthesis from Feedback (Arxiv'26) [[Project]](https://seongraenoh.github.io/preferencescene/) [[Paper]](https://arxiv.org/pdf/2611.32099)

* RoomTokens: Masked Diffusion over Structured Tokens for Indoor Scene Synthesis (Arxiv'26) [[Project]](https://3dlg-hcvc.github.io/RoomToken/) [[Paper]](https://arxiv.org/pdf/2611.30219)

* ReflectScene: MLLM-Guided Closed-Loop Diffusion for 3D Indoor Scene Generation (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2611.23845)

* SceneBloom: Agentic Indoor Environment Generation with Realistic and Diverse Layouts for Embodied Learning (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2610.32978) [[Code]](https://github.com/Tinaliu0123/scenebloom)

* GALA: Geometry-Aware Language Model for Controllable Object Arrangement (Arxiv'26) [[Project]](https://xccelephant.github.io/paper/gala/) [[Paper]](https://arxiv.org/pdf/2610.28280)

* Scene-Designer: Learning Design Intelligence for Agentic 3D Scene Generation (Arxiv'26): An agentic framework for generating 3D indoor scenes from natural language by jointly learning scene design and quality critique. Scene-GRPO uses Critic feedback to refine spatial layouts and furniture placement, targeting physical validity, functional correctness, and layout coherence with fewer ineffective edits. [[Paper]](https://arxiv.org/abs/2610.23121) [[Code]](https://github.com/ZJU-OmniAI/Scene-Designer)

* LayoutBridge: Anisotropic Brownian Bridges for Public Indoor Floorplan Generation (NeurIPS'26) [[Code]](https://github.com/lalalalaxxx/LayoutBridge)

* Roam2Room: A Unified Floorplan-to-Furnished Framework for Controllable Indoor Scene Generation (ECCV'26) [[Project]](https://kairos-homeworld.github.io/) [[Paper]](https://arxiv.org/pdf/2606.06390)

* Taming LLMs for Codematic Indoor Scene Generation (ECCV'26) [[Paper]](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/1860.pdf)

* SceneOrchestra: Efficient Agentic 3D Scene Synthesis via Full Tool-Call Trajectory Generation (ECCV'26) [[Paper]](https://arxiv.org/pdf/2604.19907)

* NaLA: A 3D Native LLM Layout Agent for High-quality 3D Scene Generation (ECCV'26) [[Paper]](https://arxiv.org/pdf/2606.29395)

* 4DSynth: Controllable Procedural World Synthesis for Dynamic Embodied Simulation (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2608.26947)

* Beyond Placement and Articulation: Usage-Driven Code Scenes for Embodied Interaction (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2608.18840)

* D3D-GEN: Robot-Aware Domain-Grounded Interactive 3D World Generation for Social Robotics (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2608.11876)

* PolyLayout: Hierarchical VLM-Guided Layout Generation Beyond Rectangular Rooms (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2608.10838)

* iARCS: Iterative Agentic RL for Controllable 3D Scene Generation (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2608.06161)

* Global Graph-Validated Optimization for VLM-based 3D Indoor Scene Generation (ECCV'26) [[Paper]](https://arxiv.org/pdf/2608.03064)

* Roomer: Reflective Object-Grounded Model Editing and Repair for 3D Indoor Layout Synthesis (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2608.01973)

* PlanCraft: Sketch, Refine, and Furnish for Architect-Inspired Progressive 3D Residential Scene Generation (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2607.23491)

* Tokenization Allows Multimodal Large Language Models to Understand, Generate and Edit Architectural Floor Plans (CVPR'26) [[Paper]](https://arxiv.org/pdf/2603.11640)

* Unified Vector Floorplan Generation via Markup Representation (CVPR'26) [[Paper]](https://openaccess.thecvf.com/content/CVPR2026/papers/Shiohara_Unified_Vector_Floorplan_Generation_via_Markup_Representation_CVPR_2026_paper.pdf)

* SAGE: Scalable Agentic 3D Scene Generation for Embodied AI (CVPR'26) [[Project]](https://research.nvidia.com/labs/dir/sage/) [[Paper]](https://openaccess.thecvf.com/content/CVPR2026/papers/Xia_SAGE_Scalable_Agentic_3D_Scene_Generation_for_Embodied_AI_CVPR_2026_paper.pdf)

* Repurposing 3D Generative Model for Autoregressive Layout Generation (CVPR'26) [[Paper]](https://openaccess.thecvf.com/content/CVPR2026/papers/Feng_Repurposing_3D_Generative_Model_for_Autoregressive_Layout_Generation_CVPR_2026_paper.pdf)

* Generative Floor Plan Design with LLMs via Reinforcement Learning with Verifiable Rewards (ACL'26) [[Paper]](https://aclanthology.org/2026.findings-acl.1326.pdf)

* FloorPlan-DeepSeek (FPDS): A Multimodal Approach to Floorplan Generation using Vector-based Next Room Prediction (Arxiv'25) [[Paper]](https://arxiv.org/pdf/2506.21562)

* Direct Numerical Layout Generation for 3D Indoor Scene Synthesis via Spatial Reasoning (Arxiv'25) [[Paper]](https://arxiv.org/pdf/2506.05341)

* Global-Local Tree Search in VLMs for 3D Indoor Scene Generation (CVPR'25) [[Paper]](https://openaccess.thecvf.com/content/CVPR2025/papers/Deng_Global-Local_Tree_Search_in_VLMs_for_3D_Indoor_Scene_Generation_CVPR_2025_paper.pdf)

* Text-to-Layout: A Generative Workflow for Drafting Architectural Floor Plans Using LLMs (Arxiv'25) [[Paper]](https://arxiv.org/pdf/2509.00543)

* Language Guided Generation of 3D Embodied AI Environments (CVPR'24) [[Project]](https://yueyang1996.github.io/holodeck/) [[Paper]](https://yueyang1996.github.io/papers/holodeck.pdf) [[Code]](https://github.com/allenai/Holodeck)

* DiffuScene: Denoising Diffusion Models for Generative Indoor Scene Synthesis (CVPR'24) [[Project]](https://tangjiapeng.github.io/projects/DiffuScene/) [[Paper]](https://arxiv.org/pdf/2303.14207) [[Code]](https://github.com/tangjiapeng/DiffuScene?tab=readme-ov-file)

* InstructScene: Instruction-Driven 3D Indoor Scene Synthesis with Semantic Graph Prior (ICLR'24) [[Project]](https://chenguolin.github.io/projects/InstructScene/) [[Paper]](https://arxiv.org/pdf/2402.04717) [[Code]](https://github.com/chenguolin/InstructScene)

* Open-Universe Indoor Scene Generation using LLM Program Synthesis and Uncurated Object Databases (Arxiv'24) [[Paper]](https://arxiv.org/pdf/2403.09675)

* I-Design: Personalized LLM Interior Designer (Arxiv'24) [[Project]](https://atcelen.github.io/I-Design/) [[Paper]](https://arxiv.org/pdf/2404.02838)

* LayoutGPT: Compositional Visual Planning and Generation with Large Language Models (NeurIPS'23) [[Project]](https://layoutgpt.github.io/) [[Paper]](https://arxiv.org/pdf/2305.15393) [[Code]](https://github.com/weixi-feng/LayoutGPT)
  
### Texture Design

* Surf-Style: Surface-Based Scene Stylization (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2611.34062)

* SceneHI: High-Resolution 3D-Consistent Scene Texturing with Controllable Illumination (ECCV'26) [[Paper]](https://arxiv.org/pdf/2609.10363)

* RoomPainter: View-Integrated Diffusion for Consistent Indoor Scene Texturing (CVPR'25) [[Paper]](https://openaccess.thecvf.com/content/CVPR2025/papers/Huang_RoomPainter_View-Integrated_Diffusion_for_Consistent_Indoor_Scene_Texturing_CVPR_2025_paper.pdf)

* DreamSpace: Dreaming Your Room Space with Text-Driven Panoramic Texture Propagation (VR'24) [[Project]](https://ybbbbt.com/publication/dreamspace/) [[Paper]](https://ybbbbt.com/publication/dreamspace/media/dreamspace.pdf) [[Code]](https://github.com/ybbbbt/dreamspace)

* SceneTex: High-Quality Texture Synthesis for Indoor Scenes via Diffusion Priors (CVPR'24) [[Project]](https://daveredrum.github.io/SceneTex/) [[Paper]](https://daveredrum.github.io/SceneTex/static/SceneTex.pdf) [[Code]](https://github.com/daveredrum/SceneTex)

* MVDiffusion: Enabling Holistic Multi-view Image Generation with Correspondence-Aware Diffusion (NeurIPS'23) [[Project]](https://mvdiffusion.github.io/) [[Paper]](https://mvdiffusion.github.io/assets/mvdiffusion_paper.pdf) [[Code]](https://github.com/Tangshitao/MVDiffusion)

* Text2Scene: Text-Driven Indoor Scene Stylization With Part-Aware Details (CVPR'23) [[Paper]](https://arxiv.org/pdf/2308.16880)

## City Scale

### Mesh Design

* Caladan: Multimodal 3D World Generation (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2612.32502)

* Planopolis: From a Single Layout to a Realistic 3D Urban World (Arxiv'26) [[Project]](https://cvlab-kaist.github.io/Planopolis/) [[Paper]](https://arxiv.org/pdf/2612.16851) [[Code]](https://github.com/cvlab-kaist/Planopolis)

* EditableWorlds: Editing Infinite Diffusion Worlds Without Retraining (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2612.05581)

* Wayfarer: Expanding Explorable 3D Worlds via Consistency-Driven Image Generation (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2612.04915)

* WorldBridge: Bridging Scattered Views for Coherent 3D World Generation (Arxiv'26) [[Project]](https://davidyan2001.github.io/WorldBridge/) [[Paper]](https://arxiv.org/pdf/2611.34079)

* World-delta: Continually Integrating Observations for Incremental 3D Scene Generation (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2611.25802)

* GSExplorer: Interactive World Generation with a Persistent 3D Gaussian World State (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2611.01543)

* L3G-World: Real-Time Infinite World Generation with Latent 3D Gaussian Memory (Arxiv'26) [[Project]](https://cvlab-kaist.github.io/L3G-World/) [[Paper]](https://arxiv.org/pdf/2610.40614)

* LivingWorld: Interactive 4D World Generation with Environmental Dynamics (ECCV'26) [[Project]](https://cvsp-lab.github.io/LivingWorld/) [[Paper]](https://arxiv.org/pdf/2604.01641)

* Puffin-World: Scaling a Unified Multimodal Model with Native 3D World States (Arxiv'26) [[Project]](https://kangliao929.github.io/projects/puffin-world/) [[Paper]](https://arxiv.org/pdf/2609.04196)

* OctWorld: Long-Range World-Consistent Video Generation with Octree-Based 3D Mapping (Arxiv'26) [[Project]](https://maxtirerror.github.io/octworldpage/) [[Paper]](https://arxiv.org/pdf/2609.03919)

* Map2World: Segment Map Conditioned Text to 3D World Generation (ECCV'26) [[Paper]](https://arxiv.org/pdf/2605.00781)

* WorldAgents: Can Foundation Image Models be Agents for 3D World Models? (ECCV'26) [[Project]](https://ziyaerkoc.com/worldagents/) [[Paper]](https://arxiv.org/pdf/2603.19708)

* ShellMaker: Language-Guided Exterior Completion under Structural Constraints (ECCV'26) [[Project]](https://ruiqixu37.github.io/ShellMaker_web/) [[Paper]](https://arxiv.org/pdf/2606.31680)

* GS-Voxel: Fitting-Free Structured Latents for Large-Scale 3DGS Generation (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2608.17988)

* StateFlow: Building, Evolving, and Accessing 3D World States for Previsualization (Arxiv'26) [[Project]](https://yuyangyin.github.io/StateFlow/) [[Paper]](https://arxiv.org/pdf/2608.12314)

* To See a World in a Living Context: Unified Indoor-Outdoor Urban World Generation (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2608.05879)

* WorldClaw: Agentic 3D Open-World Generation at Scale (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2608.05248)

* PrITTI: Primitive-based Generation of Controllable and Editable 3D Semantic Urban Scenes (CVPR'26) [[Paper]](https://openaccess.thecvf.com/content/CVPR2026/papers/Tze_PrITTI_Primitive-based_Generation_of_Controllable_and_Editable_3D_Semantic_Urban_CVPR_2026_paper.pdf)

* Extend3D: Town-Scale 3D Generation (CVPR'26) [[Paper]](https://openaccess.thecvf.com/content/CVPR2026/papers/Yoon_Extend3D_Town-Scale_3D_Generation_CVPR_2026_paper.pdf)

* ScenDi: 3D-to-2D Scene Diffusion Cascades for Urban Generation (CVPR'26) [[Paper]](https://openaccess.thecvf.com/content/CVPR2026/papers/Guo_ScenDi_3D-to-2D_Scene_Diffusion_Cascades_for_Urban_Generation_CVPR_2026_paper.pdf)

* WonderTurbo: Generating Interactive 3D World in 0.72 Seconds (ICCV'25) [[Project]](https://wonderturbo.github.io/) [[Paper]](https://arxiv.org/pdf/2504.02261) [[Code]](https://github.com/GigaAI-research/WonderTurbo)

* HunyuanWorld 1.0: Generating Immersive, Explorable, and Interactive 3D Worlds from Words or Pixels (Arxiv'25) [[Paper]](https://arxiv.org/pdf/2507.21809) [[Code]](https://github.com/Tencent-Hunyuan/HunyuanWorld-1.0)

* Controllable 3D Outdoor Scene Generation via Scene Graphs (ICCV'25) [[Paper]](https://arxiv.org/pdf/2503.07152)

* Large Scene Generation with Cube-Absorb Discrete Diffusion (ICCV'25) [[Paper]](https://openaccess.thecvf.com/content/ICCV2025/papers/Hu_Large_Scene_Generation_with_Cube-Absorb_Discrete_Diffusion_ICCV_2025_paper.pdf)

* XCube: Large-Scale 3D Generative Modeling using Sparse Voxel Hierarchies (CVPR'24 highlight) [[Project]](https://research.nvidia.com/labs/toronto-ai/xcube/) [[Paper]](https://research.nvidia.com/labs/toronto-ai/xcube/assets/paper.pdf)

* Sat2Scene: 3D Urban Scene Generation from Satellite Images with Diffusion (CVPR'24 highlight) [[Project]](https://shinkyo0513.github.io/Sat2Scene/) [[Paper]](https://arxiv.org/pdf/2401.10786) [[Code]](https://github.com/shinkyo0513/Sat2Scene)

* WonderJourney: Going from Anywhere to Everywhere (CVPR'24) [[Project]](https://kovenyu.com/wonderjourney/) [[Paper]](https://arxiv.org/pdf/2312.03884) [[Code]](https://github.com/KovenYu/WonderJourney)

* BlockFusion: Expandable 3D Scene Generation using Latent Tri-plane Extrapolation (Arxiv'24) [[Paper]](https://arxiv.org/pdf/2401.17053)

### Parametric Design

* CANDO: Cooperative Agentic Network for Layout Design Optimization (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2610.10044)

* Greenscapes: Optimized Vegetation Configurations in Cities (Arxiv'26) [[Project]](https://greenscapes-project.github.io/) [[Paper]](https://arxiv.org/pdf/2610.40007) [[Code]](https://github.com/greenscapes-project/greenscapes)

* WorldStream: Streaming Interactive 3D Worlds with Hierarchical Planning and Persistent State (Arxiv'26) [[Paper]](https://arxiv.org/pdf/2610.28827)

* InfiniDream: Open-Ended Photorealistic 3D Worlds Through Procedural Generation (Arxiv'26) [[Project]](https://yichuanh.github.io/infinidream-page/) [[Paper]](https://arxiv.org/pdf/2610.26853) [[Code]](https://github.com/yichuanH/InfiniDream)

* WorldWeave: Growing Persistent Geometric Worlds for Video Generation (Arxiv'26) [[Project]](https://laiyindagm.github.io/WorldWeave/) [[Paper]](https://arxiv.org/pdf/2609.34221)

* MajutsuCity: Language-driven Aesthetic-adaptive City Generation with Controllable 3D Assets and Layouts (CVPR'26) [[Project]](https://longhz140516.github.io/MajutsuCity/) [[Paper]](https://arxiv.org/pdf/2511.20415) [[Code]](https://github.com/LongHZ140516/MajutsuCity)

* CityDreamer: Compositional Generative Model of Unbounded 3D Cities (CVPR'24) [[Project]](https://www.infinitescript.com/project/city-dreamer/) [[Paper]](https://arxiv.org/pdf/2309.00610) [[Code]](https://github.com/hzxie/CityDreamer)

* SceneX: Procedural Controllable Large-scale Scene Generation via Large-language Models (Arxiv'24) [[Project]](https://scenex-lab.github.io/) [[Paper]](https://arxiv.org/pdf/2403.15698) [[Code]](https://github.com/SceneX-LAB/SceneX-LAB)

* Infinite Photorealistic Worlds using Procedural Generation (CVPR'23) [[Project]](https://infinigen.org/) [[Paper]](https://arxiv.org/pdf/2306.09310) [[Code]](https://github.com/princeton-vl/infinigen)