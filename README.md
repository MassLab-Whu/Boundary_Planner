# Boundary_Planner
Boundary-aware viewpoint planning for urban 3D reconstruction via min-cost flow

Abstract：Accurate and complete 3D reconstruction of complex urban environments remains a formidable challenge in UAV-based oblique photogrammetry. While recent viewpoint planning methods improve facade coverage through optimized camera poses, they often fail in areas with severe self-occlusions or intricate geometries (e.g., narrow alleys, spires, thin features), resulting in incomplete or distorted reconstructions. We posit that the key to this issue is the explicit prioritization of regions with high structural variation during viewpoint planning. Inspired by the piecewise planar nature of urban architecture, we propose a novel heuristic framework that strategically places viewpoints to ensure coverage of both planar surfaces and — critically — their boundaries. The method first constructs a plane-boundary graph to initialize candidate viewpoints. The core innovation lies in formulating the viewpoint selection as a lower-bounded minimum-cost flow optimization on a triplet-based graph. This formulation enforces surrogate reconstructability constraints while reducing the number of selected viewpoints. Comprehensive experiments on synthetic benchmarks demonstrate that our method significantly outperforms state-of-the-art planners in geometric completeness and accuracy, achieving comparable reconstruction quality with up to a 30×reduction in planning time. Real-world experiments further validate its ability to generate photorealistic models with well-preserved fine details. 

Win11 execution:.\Polygonization.exe face_50k.off face_50k.off 

doi:https://doi.org/10.1016/j.isprsjprs.2026.11.038

More features coming soon.
