# 面向相关性感知细节层次的神经预过滤
# Neural Prefiltering for Correlation-Aware Levels of Detail

> **发表刊物**：*ACM Transactions on Graphics (Proceedings of SIGGRAPH 2023)*, Vol. 42, No. 4, Article 1 (August 2023), 16 pages  
> **DOI**：https://doi.org/10.1145/3592443  
> **开源代码**：https://github.com/WeiPhil/neural_lod  
> **作者**：
> - **Philippe Weier**（萨尔大学 / Saarland University, Germany；德国人工智能研究中心 / DFKI, Germany）
> - **Tobias Zirr**（英特尔公司 / Intel Corporation, Germany）
> - **Anton Kaplanyan**（英特尔公司 / Intel Corporation, USA）
> - **Ling-Qi Yan（闫令琪）**（加州大学圣塔芭芭拉分校 / University of California, Santa Barbara, USA）
> - **Philipp Slusallek**（萨尔大学 / Saarland University, Germany；德国人工智能研究中心 / DFKI, Germany）

---

## 核心专有名词中英对照表（Glossary）

| 英文术语（English Term） | 中文译名（Chinese Translation） |
| :--- | :--- |
| Level of Detail (LoD) | 细节层次（LoD） |
| Neural Prefiltering | 神经预过滤 |
| Correlation-Aware | 相关性感知 |
| Physically-Based Rendering (PBR) | 基于物理的渲染（PBR） |
| Path Tracing | 路径追踪 |
| Light Transport | 光传输 |
| Intra-Voxel / Inter-Voxel Light Transport | 体素内光传输 / 体素间光传输 |
| Generalised Voxel Path Space | 广义体素路径空间 |
| Null-Scattering Event | 空散射事件 |
| Sparse Multi-Level Voxel Grid | 稀疏多级体素网格 |
| Sparse Voxel Octree (SVO) | 稀疏体素八叉树（SVO） |
| Visibility Aggregation / Correlated Visibility | 可见性聚合 / 相关性可见性 |
| Light Leaks | 漏光 |
| Appearance Prefiltering | 外观预过滤 |
| Microflake / SGGX Distribution | 微片 / SGGX 微片分布 |
| Non-Exponential Transmittance | 非指数透射率 |
| Precomputed Light Transport | 预计算光传输 |
| BRDF / BSDF / SVBRDF | 双向反射分布函数 / 双向散射分布函数 / 空间变化 BRDF |
| Implicit Neural Representation (INR) | 隐式神经表示 |
| Neural Radiance Fields (NeRF) | 神经辐射场（NeRF） |
| Neural Field / Binary Neural Field | 神经场 / 二值神经场 |
| Multi-Layer Perceptron (MLP) / Fused MLP | 多层感知机（MLP） / 融合多层感知机（Fused MLP） |
| Hash-Grid Encoding | 哈希网格编码 |
| Optimal Classification Threshold | 最优分类阈值 |
| Ray Traversal / Ray Marching | 光线遍历 / 光线步进 |
| Importance Sampling | 重要性采样 |
| Monte Carlo Estimator | 蒙特卡洛估计器 |
| Unstructured / Structured Geometry | 非结构化几何 / 结构化几何 |

---

## 摘要（Abstract）

我们提出了一种面向基于物理的渲染（Physically-Based Rendering, PBR）的实用通用神经外观过滤（Neural Appearance Filtering）管线。我们攻克了此前极具挑战性的难题：仅利用局部信息在多个细节层次（Levels of Detail, LoD）之间聚合可见性（Aggregating Visibility），而无需依赖对整个场景学习全局可见性。神经表示（Neural Representations）的高度自适应性使我们能够沿着光线保留几何相关性（Geometric Correlations），从而避免漏光（Light Leaks）。常见的预过滤（Prefiltering）方法通常将场景外观分解为具有物理动机参数的体表示（Volumetric Representations），但这类拟合模型缺乏灵活性，从而限制了渲染精度。我们避免对特定类型的几何或材质做先验假设，绕开了所有针对特定情形的分解方式；相反，我们直接学习体素内光传输（Intra-Voxel Light Transport）的压缩表示。事实证明，神经网络（Neural Networks）对于这类高维函数而言是极具成效的表示形式。为了同时满足预过滤外观（Prefiltered Appearance）与保相关性点对点可见性（Correlation-Preserving Point-to-Point Visibility）这两种相互制约的约束条件，我们在稀疏多级体素网格（Sparse Multi-Level Voxel Grid）上使用了两个独立的小型神经网络。每个网络只需 10–20 分钟的训练，即可学习一个资产跨多个细节层次的外观。我们的方法实现了 70–95% 的压缩率，相较于先前工作取得了约 25% 的质量提升，并依据细节层次的不同达到了交互级至实时级帧率（Interactive to Real-Time Framerates）。

**CCS 分类概念（CCS Concepts）**：计算方法论 → 光线追踪（Computing methodologies → Ray tracing）。  
**关键词（Additional Key Words and Phrases）**：细节层次（levels of detail）、预过滤（prefiltering）、预计算光传输（precomputed light transport）、神经表示（neural representations）、基于物理的渲染（physically-based rendering）。

> **图 1（Fig. 1）说明**：我们基于物理的预过滤技术能够精确表征不同尺度下的细节，同时适用于非结构化几何（Unstructured Geometry）**(a)** 与相关性（结构化）几何（Correlated / Structured Geometry）**(b)**。我们通过利用本神经方法在不同细节层次（LoD）下渲染两个资产来展示这一能力。最高分辨率以 $512 \times 512$ 像素渲染，局部放大图对应于在合适分辨率下渲染的较低分辨率 LoD；存储开销包含了 LoD 0–6 的总成本。我们的神经管线近似了完整的体素内光传输（Intra-Voxel Light Transport），从而实现高压缩率，并在不对材质或几何做任何先验假设的前提下，为广泛资产提供可预测的渲染性能。

---

## 1 引言（INTRODUCTION）

基于物理的渲染（Physically-Based Rendering）近年来的进展使越来越多的用户能够创作出逼真的图像与动画，这也催生了对高效处理复杂虚拟场景、渲染高度精细的基于物理外观的日益增长的需求。实现均匀收敛（Uniform Convergence）的渲染仍然是主要挑战：一方面希望避免在内容简单的像素上进行不必要的采样，另一方面又要避免包含植被、毛发等需要更充分光传输模拟（Light Transport Simulation）的复杂像素产生过高的延迟。渲染领域的终极目标（Holy Grail）之一，是实现无论底层场景复杂度如何、每像素均具有*恒定渲染开销（Constant Rendering Cost）*的方法。此外，尽管图形处理器（Graphics Processing Units, GPUs）在渲染算法的许多环节带来了加速与效率提升，但其有限的板载显存（Onboard Memory）制约了复杂场景的实际渲染，使得压缩变得愈发重要。

细节层次（Level of Detail, LoD）技术家族将渲染中处理复杂度的部分工作转移到预处理（Preprocessing）阶段。在某种程度上，这可以通过识别并裁剪对最终图像影响微乎其微的细节来实现。然而，这类简化技术容易显著改变结果图像的频率成分（Frequency Content），导致画面呈现令人不悦的扁平感或人工痕迹。更先进的预过滤（Prefiltering）技术通过预先解析或拟合部分外观（例如像素内聚合的细微几何细节所产生的外观）来解决这一问题。因此，通常可以在减少渲染时需存储与处理的数据量的同时，保留复杂资产的精细外观。

在基于物理的渲染中，外观属性的预聚合（Preaggregation）不仅降低了着色样本（Shading Samples）的计算开销，还能转化为最终像素更快的渲染收敛速度。然而，预过滤往往会引入明显的新问题，尤其是在更大场景中将多个预过滤组件的外观组合在一起时。先前工作的一个常见局限在于：当光线穿过分别预过滤的区域时，会丢失精确的可见性（Visibility）。当几何结构跨越多个区域分布并需要追踪长程可见性（Long-Range Visibility）时，组合多个预过滤区域的外观往往会产生歧义。

解决这一问题的一种稳健方案，是在预过滤几何的分布中保留可见性相关性（Visibility Correlations）。迄今为止，这类方案要么依赖手工设计的启发式规则（Hand-Crafted Heuristics），要么依赖代价高昂的全局场景结构非局部（Non-Local）分析。我们提出了一种保相关性（Correlation-Preserving）的方法，仅聚合区域内部的局部可见性（Local Intra-Regional Visibility）。我们利用近期多尺度神经表示（Multiscale Neural Representations）的高度自适应性，最大限度地减少可见性追踪过程中空间局部化（Spatial Localisation）信息的损失。

可见性是预过滤的重要方面，我们的方法借助神经表示的最新进展在此取得了显著改进。此外，我们还利用神经表示来拟合外观这一高维函数。由此，我们在不牺牲图像质量的前提下实现了前所未有的场景压缩率（对最复杂资产可节省高达 96% 的空间），并通过紧凑、固定尺寸的神经构建模块控制了计算开销（参见图 1）。而且，即使在高图像分辨率下，我们的管线也能达到交互级帧率。具体而言，我们的主要贡献如下：

- 提出一种模块化预过滤技术，可兼容现有渲染系统与管线，其可扩展的外观分解仅依赖于对单个体素内局部信息的预过滤（第 3 节）；
- 提出一种紧凑、固定尺寸的神经表示，用于精确表征单个体素内的预过滤外观，且无需对底层材质做先验假设（第 4.2 节）；
- 提出一种可见性分类器（Visibility Classifier），能够良好地横跨从无相关性的类体（Volume-Like）非结构化几何，到具有严格结构与空间分离的相关性类表面（Surface-Like）几何（第 4.3 节）；
- 提出一种通过计算逐体素最优分类阈值（Per-Voxel Optimal Classification Thresholds）来提升二值神经场（Binary Neural Fields）容量的方法（第 4.4 节）。

我们实现的源代码已公开发布于 https://github.com/WeiPhil/neural_lod 。

---

## 2 相关工作（RELATED WORK）

我们的技术汲取了计算机图形学多个长期研究领域的洞见，并结合了神经图形学（Neural Graphics）的最新进展。

**几何细节层次（Geometric Level of Detail）**。现代影视与工业渲染系统采用了大量网格简化（Mesh Simplification）算法。保轮廓与保形减面技术（Silhouette and Shape-Preserving Decimation Techniques）[Garland and Heckbert 1997; Kobbelt et al. 1998; Puppo and Scopigno 1997] 被广泛使用，但通常需要美术人员的监督；随机减面（Stochastic Decimation）[Cook et al. 2007] 亦是如此，它通过对保留的三角形重新缩放和重新着色以维持不同尺度下的外观。这类算法尽管是近似的，但能够提供快速实用的方案，适用于大规模生产场景。为了减少保真外观的损失并降低对美术监督的依赖，将自动化质量评估纳入闭环的方案包括自动神经网格简化管线（Automatic Neural Mesh Simplification Pipeline）[Potamias et al. 2022] 与可微网格简化管线（Differentiable Mesh Simplification Pipeline）[Hasselgren et al. 2021]。后者虽然需要简化几何的初始猜测，但能够使用基于图像的损失函数联合优化形状与材质参数。

**细节的宏观聚合（Macroscopic Aggregation of Details）**。近似的宏观聚合外观（Macroscopic Aggregate Appearance）隐含地出现在众多渲染技术中。高效的实时全局光照（Real-Time Global Illumination）方法 [Crassin et al. 2011; Ritschel et al. 2012] 在虚拟场景的粗采样集或代理表示（Proxy Representations）上进行近似。针对直接可见的高频聚合细节的高质量外观，Heitz 等人 [2012] 在多个尺度上将场景表面划分为包含局部几何与聚合分布信息的稀疏体素八叉树（Sparse Voxel Octree, SVO）。为使着色结果与初始聚合细节的外观相匹配而改进的分布模型——如 SGGX 微片法线分布（SGGX Microflake Normal Distribution，*原文此处误拼为 SSGX*）[Heitz et al. 2015] 与遮蔽分布（Shadowing Distribution）[Loubet and Neyret 2018]——使得树叶、类毛发纤维等许多复杂聚合现象的高效保外观降采样成为可能。然而，这些源于体表示动机的方法在表征较简单不透明结构的聚合（如成角度连接的墙面或交叉梁柱）时存在局限：由于跨多个区域的可见性结构相关性未被追踪，会导致由视角相关可见性或遮挡所体现的空间相关性外观特征丢失。

为了更好地保留宏观结构化几何（Macroscopic Structured Geometry），Loubet 等人 [2017] 将几何分类为宏观表面（Macro-Surfaces）与微观表面（Micro-Surfaces）。虽然这种分离使他们可以分别应用相应的简化技术，但他们依赖于体（Volume）与网格（Mesh）之间的二元区分——这在实践中可能并不准确，因为跨尺度下同一区域内同时存在二者的连续混合非常常见。Vicini 等人 [2021] 引入了一种非指数透射率模型（Non-Exponential Transmittance Model）来覆盖这一连续谱，通过一个连续参数定义区域内无相关性类体行为与相关性类表面行为的程度。拟合该模型的一个缺点是，为了在多个方向上刻画大片相连体素间的相关性行为，需要进行代价高昂的*非局部（Non-Local）*优化。与先前工作类似，其着色模型也依赖于拟合 SGGX 分布，限制了向更广泛材质的泛化能力。

**预计算光传输（Precomputed Light Transport）**。对场景进行预处理以捕获局部光传输算子（Local Light Transport Operator）——即将任意入射光分配为多次弹射间接光散射所产生的反射辐射度（Reflected Radiance）——是在渲染时应对变化光照条件并实现快速着色评估的流行手段 [Lehtinen 2007; Sloan et al. 2002]。该技术衍生出许多变体，其中一些侧重于可组合性（Composability），例如查表式漫反射散射（Tabulated Diffuse Scattering）[Blumer et al. 2016] 和密度引导神经预测（Density-Informed Neural Predictions）[Kallweit et al. 2017]。神经表示普遍被证明非常适合捕获整个场景 [Rainer et al. 2022; Ren et al. 2013]、物体周围 [Lyu et al. 2022] 的高维传输函数，乃至包含强烈视差效应的空间变化 BRDF（Spatially Varying BRDFs）[Kuznetsov et al. 2021, 2022]。我们进一步扩展了其模块化特性：将预过滤资产周围的光传输分解为不同尺度上串联的神经函数，从而得到一种可压缩的多尺度外观隐式神经表示（Implicit Neural Representation）。

**外观预过滤（Appearance Prefiltering）**。预先解析微几何（Micro-Geometry）和材质的外观以实现快速运行时评估，长期以来一直是深入研究的课题。Bruneton 与 Neyret [2011] 综述了适用于多种常见现象的方法：从凹凸表面导致的平滑反射、微表面遮挡引起的色偏，到稳健的高频阴影，再到分解为（经典）可过滤表示的通用工具。通过精心组合多种此类经典表示以描述宏观几何的远场外观（Far-Field Appearance），研究者实现了从特写到行星尺度俯瞰无缝稳健过渡的真实感植被覆盖 [Bruneton and Neyret 2012]。针对高分辨率法线贴图（Normal Maps）所表示的、容易被漏采的中尺度几何（Meso-Scale Geometry）产生的闪烁高光（Glinty Highlights），利用定制化分解进行预解析 [Yan et al. 2014] 及压缩 [Deng et al. 2022] 的经典方法已证明十分有效。而对于范围没那么狭窄的问题——例如动物毛发的聚合外观 [Zhu et al. 2022]、多层表面 [Wang et al. 2022a] 以及多频着色现象 [Xu et al. 2022]——神经构建模块展现出了显著优势。

**隐式神经表示（Implicit Neural Representations）**。神经辐射场（Neural Radiance Fields, NeRF）[Mildenhall et al. 2020] 及其面向交互与实时图形学的近期改进 [Müller et al. 2022] 属于用于新视角合成（Novel View Synthesis）的相关外观捕获方法，它们使用构成神经场（Neural Fields）[Xie et al. 2022] 的隐式神经表示。神经表示的高自适应性与稀疏坐标编码 [Chan et al. 2021; Müller et al. 2022] 及压缩坐标编码 [Takikawa et al. 2022] 相结合，已被证明能高效存储高维函数，并在空间域与角度域表征高频内容。我们的神经表示基于 Müller 等人 [2022] 提出的哈希网格编码（Hash-Grid Encoding）与融合多层感知机（Fused MLP）实现。我们通过在对参数化网格编码（Parametric Grid Encodings）考虑体素几何时利用尺度的隐式编码，补充了先前面向无网格编码（Grid-Free Encodings）的多尺度神经表示 [Barron et al. 2021, 2022]。用于纹理化的神经反射场（Neural Reflectance Fields）[Baatz et al. 2021] 与前述经典表示 [Heitz et al. 2015; Loubet and Neyret 2018] 类似，主要捕获较低维度的类体外观。我们同样采用神经场来表征可见性与反射率信息，但即使在粗糙的细节层次上也能保留长程相关性可见性。此外，我们直接从单条光传输路径样本（Light Transport Path Samples）中捕获外观，而非从预生成的图像数据集中间接学习。由于这些训练中的间接环节对我们的工作并无必要，我们在此不做赘述，感兴趣的读者可参阅近期综述 [Tewari et al. 2022]，其中讨论了为重光照（Re-Lighting）或编辑真实世界捕获外观而对类 NeRF 表示进行的分解方法。

**神经细节层次（Neural Level of Details）**。近期，Bako 等人 [2023] 提出了一种深度外观预过滤（Deep Appearance Prefiltering）方法，与我们的方法类似，也能同时处理表面和体积并考虑表面相关性。他们的方法依赖于训练反照率（Albedo）、相函数（Phase Function）、相位切片（Phase Slice）与可见性掩码（Visibility Mask），共需四个编码器-解码器（Encoder-Decoder）网络。其表示随后被编码为逐体素潜向量（Per-Voxel Latent Vector），并在渲染时于体光束追踪器（Volumetric Beam-Tracer）中解码。为了实现精确重建，他们每个体素需存储 256 个标量（约 1 KB），并报告称在 256 块 NVIDIA V100 GPU 集群上需要训练 0.5–2 天。相比之下，我们的方法平均每个体素仅需存储约 7 个标量，且在单张消费级 GPU 上训练两个 MLP 及其各自的特征网格仅需 10–20 分钟。

---

## 3 基于体素的传输分解（VOXEL-BASED TRANSPORT DECOMPOSITION）

为了在不同细节与尺度的区域内预先解析并压缩光传输（Light Transport），我们用体素网格（Voxel Grid）对预过滤资产周围的空间进行细分（第 3.1 节）。我们相应地拆分 Veach [1997] 提出的路径积分（Path Integral），使得包含在单个体素内的所有子路径上的光传输可以单独积分。这清晰地区分了*体素内传输（Intra-Voxel Transport）*——表征单个体素内部传输的光线，以及*体素间传输（Inter-Voxel Transport）*——表征体素之间以及与场景中其他非体素化部分的交互（第 3.2 节）。对于外观预过滤（Appearance Prefiltering）技术而言，分析这种分解后的光传输有助于我们理解典型远场假设（Far-Field Assumption）所引入的近似（第 3.3 节）。我们的分析自然地将渲染过程分离为外观（Appearance）和可见性（Visibility）两个分量，并分别用对应的神经表示进行近似（第 4 节）。

### 3.1 广义体素路径空间（Generalised Voxel Path Space）

路径空间（Path Space）$\mathcal{P}$ 包含所有经由任意数量内部顶点 $\boldsymbol{p}_j$ 交互、将点 $\boldsymbol{p}_{k-1}$ 处的光源连接到点 $\boldsymbol{p}_0$ 处相机的传输路径 $\bar{\mathbf{p}} = (\boldsymbol{p}_0, \dots, \boldsymbol{p}_{k-1}) \in \mathcal{P}$ [Veach 1997]。给定路径吞吐量函数（Path Throughput Function）$T(\bar{\mathbf{p}})$、相机灵敏度（Camera Sensitivity）$W(\bar{\mathbf{p}})$ 和光源辐射函数（Light Emission Function）$L(\bar{\mathbf{p}})$，计算像素值 $I_j$ 的路径积分定义为：

$$I_j = \int_{\mathcal{P}} W(\bar{\mathbf{p}}) T(\bar{\mathbf{p}}) L(\bar{\mathbf{p}}) \, d\mu(\bar{\mathbf{p}}), \quad \mathcal{P} = \bigcup_{k=2}^{\infty} \mathcal{M}^k,$$

$$\mu(P) = \sum_{k=2}^{\infty} \mu^{(k)}(P \cap \mathcal{M}^k), \quad d\mu^{(k)}(\bar{\mathbf{p}}) = \prod_{j=0}^{k-1} dA(\boldsymbol{p}_j).$$

其中，$\mathcal{M}^k$ 表示长度为 $k$ 的路径所对应的场景表面集合的 $k$ 次笛卡尔积，乘积测度（Product Measure）$\mu^{(k)}(P)$ 通过将流形 $\mathcal{M}$ 上的标准面积测度（Area Measure）$A$ 相乘来度量路径子集 $P \subseteq \mathcal{P}$。

为了将光传输划分为彼此清晰分离的区域，我们将预过滤资产周围的空间细分为包含 $m$ 个互不相交体素的网格，每个体素 $\mathcal{V}$ 代表一个具有边界 $\partial \mathcal{V}$ 的虚拟体积（Virtual Volume）。随后，我们通过引入空散射交互（Null-Scattering Interactions）——正如在建模跨体积过渡时通常采用的方法 [Woodcock 1965]（如图 2 所示）——将路径空间 $\mathcal{P}$ 扩展为包含位于体素边界 $\partial \mathcal{V}$ 上的体素间交互。对流形 $\mathcal{M}$ 乃至路径空间 $\mathcal{P}$ 的这一扩展不会改变计算像素值 $I_j$ 的路径积分值。简而言之，体素内顶点属于原始场景流形（Scene Manifold）$\mathcal{M}$，而跨越体素边界的体素间连接则位于 $\partial \mathcal{V}$ 上。

为了基于体素内预聚合的传输来描述完整的光传输，我们定义将体素化几何替换为体素网格的流形 $\mathcal{M}'$，分别记所有体素内部表面的并集为 $\mathcal{M}_{\overline{\mathcal{V}}} = \bigcup_{i=1}^{m} (\mathcal{M} \cap \mathcal{V}_i)$，所有体素边界的并集为 $\overline{\partial \mathcal{V}} = \bigcup_{i=1}^{m} \partial \mathcal{V}_i$：

$$\mathcal{M}' = (\mathcal{M} \setminus \mathcal{M}_{\overline{\mathcal{V}}}) \cup \overline{\partial \mathcal{V}}.$$

为了在该流形上定义路径空间，最简便的做法是直接沿路径追踪正确的光线方向，而不是依赖相邻路径顶点的相对位置（它们在内部体素边界上会重合）。因此，我们在角度路径参数化（Angular Path Parameterisation）上构建广义体素路径空间（Generalised Voxel Path Space）$\mathcal{X}$。然而，当用体素边界散射事件取代 $\mathcal{M}_{\overline{\mathcal{V}}}$ 上的任意体素内散射时，我们需要考虑一个额外的自由度：散射不仅可能改变光线在体素边界处通过的方向，还可能改变其位置。针对此类散射，我们将相应顶点 $\boldsymbol{x}_j \in \mathcal{X}$ 扩展为同时包含入射光方向 $\boldsymbol{\omega}_j$ 与散射前入射位置 $\boldsymbol{p}'_j \in \partial \mathcal{V}$。借鉴 Jakob [2013] 的思想，我们使用配置指示变量（Configuration Indicator Variable）$\boldsymbol{c}$ 来区分不同类型的散射事件：当 $\boldsymbol{c}_j = 0$ 时（位于外部几何 $\mathcal{M} \setminus \mathcal{M}_{\overline{\mathcal{V}}}$ 上，或无散射穿过体素），$\boldsymbol{x}_j = \boldsymbol{\omega}_j$；当 $\boldsymbol{c}_j = 1$ 时（用于聚合体素散射事件），$\boldsymbol{x}_j = (\boldsymbol{p}'_j, \boldsymbol{\omega}_j)$。由此，每条路径 $\bar{\boldsymbol{x}} = (\boldsymbol{x}_0, \dots, \boldsymbol{x}_{l-1}) \in \mathcal{X}$ 都伴随着对应的配置向量（Configuration Vector）$\bar{\boldsymbol{c}} = (\boldsymbol{c}_0, \dots, \boldsymbol{c}_{l-1}) \in \{0, 1\}^l$。路径空间 $\mathcal{X}$ 及其相应测度的严格定义见附录 A。值得注意的是，尽管采用了角度路径参数化，流形 $\mathcal{M}'$ 上顶点 $\boldsymbol{x}_j$ 的空间位置 $\boldsymbol{p}_j$ 仍可轻松恢复——只需从各自的前驱点 $\boldsymbol{p}_{j-1}$ 和 $\boldsymbol{p}'_{j-1}$ 出发，沿方向 $-\boldsymbol{\omega}_j$ 对 $\mathcal{M}'$ 进行递归光线追踪（Recursive Raytracing）即可。图 2 展示了恢复出的顶点位置 $\boldsymbol{p}_j$ 以及广义路径空间中从相机到光源的一条完整路径。

> **图 2（Fig. 2）说明**：我们的广义体素路径空间定义在流形 $\mathcal{M}'$ 上，其中仅存在体素边界与非体素化几何作为光传输中的散射表面。图中标示了由 $\mathcal{M}'$ 替代的原始流形 $\mathcal{M}$ 上的聚合传输，并展示了一条长度为 4 的路径：其中三个顶点为体素散射事件（即 $\boldsymbol{c}_j = 1$），而一个内部顶点 $\boldsymbol{x}_3$ 为空散射事件（Null-Scattering Event，即 $\boldsymbol{c}_3 = 0$）。

### 3.2 拆分体素内与体素间传输（Splitting Intra- and Inter-Voxel Transport）

在广义体素路径空间 $\mathcal{X}$ 的基础上，我们定义相应的基于体素的吞吐量函数 $T'(\bar{\boldsymbol{x}})$ 与路径积分：

$$T'(\bar{\boldsymbol{x}}) = \prod_{j=1}^{l-2} \begin{cases} T_{\mathcal{V}}(\boldsymbol{p}_j, \boldsymbol{\omega}_{j-1}; \boldsymbol{p}'_j, -\boldsymbol{\omega}_j) |\boldsymbol{\omega}_j \cdot \mathbf{n}'_j| & \text{if } \boldsymbol{c}_j = 1, \\ f(\boldsymbol{\omega}_{j-1}, \boldsymbol{p}_j, -\boldsymbol{\omega}_j) |\boldsymbol{\omega}_j \cdot \mathbf{n}_j| V_{\mathcal{M}}(\boldsymbol{p}_j, \boldsymbol{p}_{j+1}) & \text{otherwise.} \end{cases}$$

$$I_j = \int_{\mathcal{X}} W(\bar{\boldsymbol{x}}) T'(\bar{\boldsymbol{x}}) L(\bar{\boldsymbol{x}}) \, d\mu'(\bar{\boldsymbol{x}}). \tag{1}$$

吞吐量 $T'(\bar{\boldsymbol{x}})$ 由我们推导中的两个核心项组成：*点对点可见性函数（Point-to-Point Visibility Function）* $V_{\mathcal{M}}$ 和*体素内传输函数（Intra-Voxel Transport Function）* $T_{\mathcal{V}}$。图 3 展示了广义路径空间中的两种可能配置。

对于体素边界点 $\boldsymbol{p}_i$ 与 $\boldsymbol{p}_o$，光线从方向 $\boldsymbol{\omega}_i$ 在 $\boldsymbol{p}_i$ 处入射，并从 $\boldsymbol{p}_o$ 处沿方向 $\boldsymbol{\omega}_o$ 出射时的体素内传输度量如下：

$$T_{\mathcal{V}}(\boldsymbol{p}_o, \boldsymbol{\omega}_o; \boldsymbol{p}_i, \boldsymbol{\omega}_i) := \int_{\mathcal{P}_{\mathcal{V}}} T_{\boldsymbol{\omega}_i, \boldsymbol{p}_i \to \boldsymbol{p}_o, \boldsymbol{\omega}_o}(\bar{\mathbf{v}}) \, d\mu(\bar{\mathbf{v}}), \tag{2}$$

$$\mathcal{P}_{\mathcal{V}} := \bigcup_{n=1}^{\infty} (\mathcal{M} \cap \mathcal{V})^n,$$

其中 $\bar{\mathbf{v}}$ 表示一条体素内路径。我们在 $\partial \mathcal{V}$ 上添加边界顶点 $\mathbf{v}_0 = \boldsymbol{p}_o$ 和 $\mathbf{v}_{n+1} = \boldsymbol{p}_i$，以便简洁地定义体素内吞吐量函数 $T_{\boldsymbol{\omega}_i, \boldsymbol{p}_i \to \boldsymbol{p}_o, \boldsymbol{\omega}_o}(\bar{\mathbf{v}})$，它包含体素入射事件与出射事件之间路径空间度量贡献函数（Path-Space Measurement Contribution Function）的标准项：

$$T_{\boldsymbol{\omega}_i, \boldsymbol{p}_i \to \boldsymbol{p}_o, \boldsymbol{\omega}_o}(\bar{\mathbf{v}}) = f(\boldsymbol{\omega}_o, \boldsymbol{p}_o, -\boldsymbol{\omega}_0) \prod_{j=1}^{n+1} G(\mathbf{v}_{j-1}, \mathbf{v}_j) f(\boldsymbol{\omega}_{j-1}, \mathbf{v}_j, -\boldsymbol{\omega}_j),$$

其中 $G$ 和 $f$ 分别对应几何项（Geometric Term）和反射率分布函数（Reflectance Distribution Function）。注意，对于体素边界点 $\mathbf{v}_{n+1} = \boldsymbol{p}_i, \mathbf{v}_0 = \boldsymbol{p}_o \in \partial \mathcal{V}$，空散射分布为狄拉克 $\delta$ 函数（Delta Functions），从而实现对端点位置与方向的边缘化（Marginalisation）。

从式 (1) 可以看出，我们的广义体素路径空间自然地导出了完整光传输的分解。点对点可见性函数完整描述了任意体素的几何内容并保留了内部相关性。这一性质对于防止长程自由飞行路径（Long-Range Free Flight Paths）上的漏光（Light Leaks）尤为重要——而漏光正是先前 LoD 几何聚合方法的典型痛点。我们在第 4.3 节引入的*可见性网络（Visibility Network）* 为 $V_{\mathcal{M}}(\boldsymbol{p}_o, \boldsymbol{p}_i)$ 学习隐式神经表示；同时，我们在第 4.2 节引入的专用*外观网络（Appearance Network）* 中学习体素内吞吐量 $T_{\mathcal{V}}(\boldsymbol{p}_o, \boldsymbol{\omega}_o; \boldsymbol{p}_i, \boldsymbol{\omega}_i)$ 的神经表示。

> **图 3（Fig. 3）说明**：广义体素路径空间中存在两种可能配置。**(a)** 若 $\boldsymbol{c}_j = 0$，后续交互完全由单一方向定义。**(b)** 若 $\boldsymbol{c}_j = 1$，则需追踪散射前入射位置的额外空间偏移 $\boldsymbol{p}'_j$。后续顶点位置 $\boldsymbol{p}_{j+1}$ 要么落在下一个体素边界上，要么落在 $(\mathcal{M} \setminus \mathcal{M}_{\overline{\mathcal{V}}})$ 中的非体素化几何上。

### 3.3 远场光传输简化（Far-field light transport simplifications）

在实践中，对于较大的体素，学习完全保留全局空间相关性的体素内传输 $T_{\mathcal{V}}(\boldsymbol{p}_o, \boldsymbol{\omega}_o; \boldsymbol{p}_i, \boldsymbol{\omega}_i)$ 过于复杂：随着 LoD 降低、体素尺寸增大，所学习信号的空间分辨率并未降低，而单个体素的表示容量却是固定的，这会挤占用于学习高质量角度反射率表示的剩余容量。因此，我们采用典型的远场（Far-Field）处理方式，将体素边界点上的散射简化为仅依赖方向的位置不变（Position-Invariant）体素传输函数。需要注意的是，虽然这种做法移除了多次弹射间接散射路径的体素间位置相关性，但我们单独学习的体素内可见性函数 $V_{\mathcal{M}}(\boldsymbol{p}_j, \boldsymbol{p}_{j+1})$ 仍然完全保留相关性。对于具有入射方向 $\boldsymbol{\omega}_i$ 和出射方向 $\boldsymbol{\omega}_o$ 的体素边界点 $\boldsymbol{p}_i, \boldsymbol{p}_o \in \partial \mathcal{V}$，体素 $\mathcal{V}$ 所捕获的（投影）散射表面 $\mathcal{M} \cap \mathcal{V}$ 的平均吞吐量（Average Throughput）$\varphi_{\mathcal{V}}(\boldsymbol{\omega}_o, \boldsymbol{\omega}_i)$ 定义为：

$$\varphi_{\mathcal{V}}(\boldsymbol{\omega}_o, \boldsymbol{\omega}_i) := \frac{\iint_{\partial \mathcal{V}} T_{\mathcal{V}}(\boldsymbol{p}_o, \boldsymbol{\omega}_o; \boldsymbol{p}_i, \boldsymbol{\omega}_i) |\boldsymbol{\omega}_o \cdot \mathbf{n}_o| |\boldsymbol{\omega}_i \cdot \mathbf{n}_i| \, dA(\boldsymbol{p}_i, \boldsymbol{p}_o)}{\int_{\partial \mathcal{V}} \big(1 - V_{\mathcal{M}}(\boldsymbol{p}_o, \mathcal{R}_{\partial \mathcal{V}}(\boldsymbol{p}_o, -\boldsymbol{\omega}_o))\big) |\boldsymbol{\omega}_o \cdot \mathbf{n}_o| \, dA(\boldsymbol{p}_o)}. \tag{3}$$

此处，光线追踪算子（Raytracing Operator）$\mathcal{R}_{\partial \mathcal{V}}(\boldsymbol{p}_o, \boldsymbol{\omega}_o)$ 用于查找从 $\boldsymbol{p}_o$ 出发沿方向 $-\boldsymbol{\omega}_o$ 的光线与体素边界的下一个交点。

由此，位置无关的平均体素内吞吐量的行为就非常类似于常规双向散射分布函数（Bidirectional Scattering Distribution Function, BSDF），从而使实用的吞吐量函数简化回单一情形：

$$T(\bar{\boldsymbol{x}}) = \prod_{j=1}^{l-2} \Big( \varphi_{\mathcal{V}_j}(\boldsymbol{\omega}_{j-1}, -\boldsymbol{\omega}_j) \big(1 - V_{\mathcal{M}}(\boldsymbol{p}_j, \boldsymbol{p}_{j+1})\big) + f(\boldsymbol{\omega}_{j-1}, \boldsymbol{p}_j, -\boldsymbol{\omega}_j) |\boldsymbol{\omega}_j \cdot \mathbf{n}_j| V_{\mathcal{M}}(\boldsymbol{p}_j, \boldsymbol{p}_{j+1}) \Big) 1_{\boldsymbol{c}_j = 0},$$

$$I_j = \int_{\mathcal{X}} W(\bar{\boldsymbol{x}}) T(\bar{\boldsymbol{x}}) L(\bar{\boldsymbol{x}}) \, d\mu'(\bar{\boldsymbol{x}}). \tag{4}$$

综上，在远场假设下，我们仅需让外观网络学习平均吞吐量 $\varphi_{\mathcal{V}}(\boldsymbol{\omega}_o, \boldsymbol{\omega}_i)$。正如第 5.2 节所示，为该网络生成训练样本就归结为生成式 (3) 的蒙特卡洛估计（Monte Carlo Estimates）。

---

## 4 相关性感知神经预过滤（CORRELATION-AWARE NEURAL PREFILTERING）

基于上一节的理论基础，下面我们介绍用于在不同尺度下预过滤场景的神经方法。

### 4.1 管线概览（Pipeline Overview）

我们的管线包含多个阶段：首先在预处理阶段完成场景体素化（Voxelisation）、训练外观网络与可见性网络，并通过优化分类阈值对可见性网络进行微调；最后执行预过滤场景的渲染。图 4 展示了整个管线的概览。

> **图 4（Fig. 4）说明**：我们的神经资产预过滤管线包含两部分：预处理部分（对输入资产执行局部光线与路径采样，以训练用于可见性与外观的神经 LoD 表示），以及集成到渲染器中的运行时评估部分。流程为：`输入场景 (Input Scene)` → `训练 (Training)`（`外观网络`、`可见性网络`、`最优阈值`、`稀疏体素网格`）→ `渲染 (Rendering)` → `渲染出的 LoD (Rendered LoD)`。

**表示方式（Representation）**。管线的第一步是体素化过程，将场景空间划分为互不相交的体素网格。针对给定的体素尺度，我们将每个体素的二值占据状态（Binary Occupancy）存储在稀疏网格（Sparse Grid）中。我们定义最小细节层次 LoD 0 对应最高体素分辨率，并将其设为 $512^3$；后续 LoD 按几何级数递减，直至 $8^3$ 分辨率为止。针对所有体素及底层场景几何，我们分别为第 3 节定义的基于体素的全局光传输的两个分量训练两个网络：外观网络学习式 (3) 定义的体素内光传输过滤表示 $\varphi_{\mathcal{V}}(\boldsymbol{\omega}_o, \boldsymbol{\omega}_i)$，而可见性网络负责学习无偏可见性函数 $V_{\mathcal{M}}(\boldsymbol{p}_o, \boldsymbol{p}_i)$。两个网络的架构分别在第 4.2 节和第 4.3 节详述。两个网络均采用表现出卓越性能的多分辨率哈希网格编码（Multi-Resolution Hash Grid Encoding）[Müller et al. 2022]；然而，哈希网格编码也可能因潜在的哈希冲突（Hash Collisions）引入不良伪影。第 4.4 节将展示如何通过向可见性分类器应用一组优化阈值来识别并解决这些冲突。

**训练（Training）**。为了充分利用该方法的多尺度特性，我们在所有体素和所有细节层次上*同时（Simultaneously）*训练每个网络，即单个网络即可查询任意尺度下任意体素的函数值。第 5 节详细阐述了我们在特定尺度下采样体素的策略，以及如何采样网络输入以计算参考值。

**渲染（Rendering）**。一旦外观网络与可见性网络训练完成，我们通过如下蒙特卡洛积分步骤估计式 (4)：

1. 对每条方向为 $-\boldsymbol{\omega}_o$ 的相机光线，查询稀疏体素网格以找到下一个非空体素 $\mathcal{V}$。
2. 对该非空体素，获取其对应的入射与出射边界点 $\boldsymbol{p}_o$ 和 $\boldsymbol{p}_i$，并查询可见性网络以评估可见性线段 $V_{\mathcal{M}}(\boldsymbol{p}_o, \boldsymbol{p}_i)$。
3. 若该线段被遮挡（Occluded），则采样一个方向 $\boldsymbol{\omega}_i$，查询外观网络以评估 $\varphi_{\mathcal{V}}(\boldsymbol{\omega}_o, \boldsymbol{\omega}_i)$ 并更新路径吞吐量；否则，返回步骤 (2) 继续遍历网格。
4. 随后从 $\boldsymbol{p}_o$ 出发递归追踪光线，直至光线最终逃逸出场景或击中光源，并将其贡献累加到最终图像中。

注意，步骤 (4) 中将光线起点设为 $\boldsymbol{p}_o$ 直接源于我们的理论，因为它对应于在定义广义体素路径空间的场景流形 $\mathcal{M}'$ 上通过光线追踪所恢复出的顶点。

### 4.2 外观学习（Appearance Learning）

本节介绍外观网络的结构，以及如何在每个体素与尺度上学习平均吞吐量函数 $\varphi_{\mathcal{V}}(\boldsymbol{\omega}_o, \boldsymbol{\omega}_i)$。

**网络架构（Network Architecture）**。外观网络的输入包括朝向传感器的出射光方向 $\boldsymbol{\omega}_o$、入射光方向 $\boldsymbol{\omega}_i$ 以及其关联体素 $\mathcal{V}$ 的中心位置。体素中心位置隐式编码了细节层次（LoD），因为不同层次的体素中心构成永不重叠的三维位置几何序列。网络输出对应预积分吞吐量（Pre-Integrated Throughput）$\varphi_{\mathcal{V}}(\boldsymbol{\omega}_o, \boldsymbol{\omega}_i)$。网络主体是一个包含 4 个隐藏层的全连接多层感知机（Dense Multilayer Perceptron, MLP），采用线性整流单元（Rectified Linear Unit, ReLU）激活函数，每层包含 128 个神经元，输出层不设激活函数。完整架构如图 5 所示。

> **图 5（Fig. 5）说明**：我们的外观网络架构，其中 $c(\mathcal{V})$ 表示体素 $\mathcal{V}$ 的中心。输入 $\mathcal{V} \to c(\mathcal{V})$ 经 `Hash Grid` 编码，$\boldsymbol{\omega}_o, \boldsymbol{\omega}_i$ 经 `Spherical Harmonics` 编码，拼接后送入 4 层 128 神经元 ReLU `MLP`，输出 $\varphi_{\mathcal{V}}(\boldsymbol{\omega}_o, \boldsymbol{\omega}_i)$。

**输入编码（Input Encodings）**。两个方向采用最高 8 阶的球谐函数（Spherical Harmonics, SH）系数进行编码；球谐函数的优势在于计算与评估速度快 [Sloan 2008]。体素位置则采用多分辨率哈希网格（Multiresolution Hash Grid）[Müller et al. 2022] 进行编码。我们将网格层级数设为与细节层次（LoD）数量一致，将哈希网格的基础分辨率（Base Resolution）设为所处理的最低分辨率，并将每层缩放因子设为 2。为控制性能与质量之间的权衡，我们将每层学习的特征数（Learned Features per Level）调整为 2、4 或 8。实验中我们发现，哈希表大小（Hash Table Size）取 $S = 2^{19}$ 始终表现良好，当然也可通过调整哈希表大小进一步微调这一权衡。

**损失函数（Loss Function）**。尽管我们的目标是学习仅依赖于 $\boldsymbol{\omega}_o$ 和 $\boldsymbol{\omega}_i$ 的平均吞吐量函数，但为网络生成参考样本仍涉及完整体素内吞吐量的计算。如第 3 节所示，这包括对体素内所有表面进行积分。我们可以利用路径追踪器估计该积分，获得可直接用于网络训练的蒙特卡洛样本（第 5.2 节构造式 (3) 的估计器）。我们采用 Lehtinen 等人 [2018] 提出的噪声到噪声（Noise-to-Noise）*相对 $L_2$ 损失（Relative $L_2$ Loss）*，使得即使计算出的吞吐量估计值含噪，网络也能正确学习其期望值。如图 6 所示，我们的网络能够学习单个体素内出现的各种不同材质及其混合组合。

> **图 6（Fig. 6）说明**：左侧对比了参考图与本神经预过滤管线最高分辨率（LoD 0）的效果；局部放大图可视化了学习到的吞吐量函数 $\varphi_{\mathcal{V}}(\boldsymbol{\omega}_o, \boldsymbol{\omega}_i)$（将离散化二维球坐标 $(\theta, \phi)$ 展平至一维轴，横轴为 $\phi_o$，纵轴为 $\phi_i$）。第一组放大图展示漫反射灰墙体素，橙色框代表椅子上的光泽材质（Glossy Material），最后一组展示漫反射棕色与光泽红色材质之间发生多次散射聚合的体素。

### 4.3 可见性学习（Visibility Learning）

本节深入探讨可见性网络的架构细节，并引入我们新颖的循环复合编码（Recurrent Composite Encoding），可将可训练特征参数数量减半。第 4.4 节则讨论如何为二值可见性分类器计算最优阈值，并展示其如何显著提升重建稳定性。

**网络架构（Network Architecture）**。我们的目标是为每个体素 $\mathcal{V}$ 学习可见性项 $V_{\mathcal{M}}(\boldsymbol{p}_o, \boldsymbol{p}_i)$ 的神经表示。因此，网络输入仅由体素边界上的两个顶点组成。下文将看到，可见性网络无需显式存储细节层次或体素位置信息。其网络结构与外观网络类似，由 4 个全连接层组成，每层 128 个神经元并采用 ReLU 激活；唯一区别是输出层采用 Sigmoid 激活函数，将输出值约束在 0 到 1 之间。我们将输出解释为点 $\boldsymbol{p}_o$ 与 $\boldsymbol{p}_i$ 相互可见的概率，即线段 $\boldsymbol{p}_o, \boldsymbol{p}_i$ 未被遮挡的概率。可见性网络的最终架构见图 7。

> **图 7（Fig. 7）说明**：我们的可见性网络架构。循环复合编码（Recurrent Composite Encoding）使两个输入 $\boldsymbol{p}_o, \boldsymbol{p}_i$ 能够共享同一个哈希网格（Hash Grid），拼接后的编码送入 4 层 128 神经元 ReLU MLP 并经 Sigmoid 输出 $V_{\mathcal{M}}(\boldsymbol{p}_o, \boldsymbol{p}_i)$。

**循环复合编码（Recurrent Composite Encoding）**。为了将两个位置编码到含可训练特征参数的数据结构中，自然做法是使用两个独立编码。在大多数应用中，输入之间缺乏精确映射；但在我们的问题中，即便为两个输入分别学习编码，推理时互换 $\boldsymbol{p}_o$ 与 $\boldsymbol{p}_i$ 对推断出的可见性也毫无影响（互易性）。我们利用这一简单观察，为*两个*输入共同学习*单个*哈希网格编码，从而将学习权重的显存占用直接减半。为此，我们实现了一种新颖的*循环复合编码（Recurrent Composite Encoding）*，令多个输入共享同一个可学习表示（如多分辨率哈希网格）。这意味着训练期间，重复输入的梯度通过该共享表示反向传播；推理时，循环输入查询同一数据结构。注意，这仅在我们所选的特定输入参数化方式下才可行——例如，若将可见性参数化为体素边界上的一个点加一个方向，就无法采用此方法。

**物体空间编码 vs. 局部体素空间编码（Object Space vs. Local Voxel Space Encoding）**。外观网络的输入方向天然定义在局部体素空间（Local Voxel Space）中，而对可见性网络而言，局部空间与物体空间（Object Space）编码都是合法候选方案。经实验对比，我们发现对边界位置使用物体空间编码效果更佳。这消除了查询可见性时对细节层次的显式依赖，因为边界上的入射与出射位置本身就已完整编码了所有相关信息；同时，这也带来了跨细节层次共享可见性信息的机会，如图 8 所示。

> **图 8（Fig. 8）说明**：在物体空间编码边界点时共享可见性信息的三种情形。若两边界点间的查询可见性线段在两个层次间重合，网络学习完全相同的信息 **(a)**；若该线段仅存在于高分辨率层次中，则无信息共享 **(b)**；当一条线段跨越多个高分辨率体素时存在多种情况 **(c)**——只要高分辨率子段之一被遮挡，低分辨率线段必被遮挡；反之，若低分辨率线段未被遮挡，两个高分辨率子段也不可能被遮挡。

**损失函数（Loss Function）**。获取可见性网络的参考数据只需在体素边界生成两点并追踪从 $\boldsymbol{p}_o$ 到 $\boldsymbol{p}_i$ 的光线以检查可见性。如第 5.2 节所述，此过程与外观训练联合执行。由于可见性网络本质上是分类器，我们采用二元交叉熵（Binary Cross-Entropy, BCE）损失——Simard 等人 [2003] 证明其相比默认 $L_2$ 损失具有更快的收敛速度与更好的泛化能力。

### 4.4 面向相关性感知可见性的最优阈值化（Optimal Thresholding for Correlation-Aware Visibility）

为了保留遮挡事件的空间局部化特性以支持保相关性可见性追踪，我们将可见性网络训练为预测二值点对点可见性的分类器。为了得到二值预测结果，寻找最优阈值（Optimal Threshold）可显著提升分类器性能 [Manning et al. 2008]。*加权 F 度量（Weighted F-Measure）*[Harbecke et al. 2022] 用于量化样本不平衡条件下模型的性能；我们*逐体素（Per Voxel）*最大化该指标，以针对每个体素各自的遮挡与可见分布找到最优阈值。阈值确定后，预测结果落入*正类（Positive）*或*负类（Negative）*[Bishop 2006]。对包含参考值的测试样本集，我们可以计算真正例（TP）、真负例（TN）、假正例（FP）与假负例（FN）的比例。精确率（Precision）与召回率（Recall）[Manning et al. 2008] 分别为 $\frac{\text{TP}}{\text{TP}+\text{FP}}$ 和 $\frac{\text{TP}}{\text{TP}+\text{FN}}$。二者的调和平均即（无权）F 度量：

$$F_\beta = (1 + \beta^2) \cdot \frac{\text{precision} \cdot \text{recall}}{(\beta^2 \cdot \text{precision}) + \text{recall}}, \tag{5}$$

其中 $0 \le \beta < 1$ 更看重精确率（避免 FP），而 $\beta > 1$ 更看重召回率（避免 FN），常见取值为 $1$、$0.5$ 或 $2.0$。由于该 F 度量取决于哪一类被标记为正类，在我们这样的不平衡数据集上直接最大化它可能导致严重偏差 [Branco et al. 2016]。常见解法是交替指定正类计算 F 度量，并依据相应正类训练样本的频率最大化加权和。不同的加权策略对应不同的权衡 [Harbecke et al. 2022]。在我们的应用中，避免结构化不透明几何出现*漏光（Light Leaks）*至关重要。因此，我们调整加权 F 度量，使将遮挡记为正类时的 F 度量对召回率赋予更高权重：

$$F_{\text{weighted}} = \frac{F_2^{\text{occ}} \cdot n_{\text{occ}} + F_1^{\text{vis}} \cdot n_{\text{vis}}}{n_{\text{occ}} + n_{\text{vis}}}, \tag{6}$$

其中每类的度量均按式 (5) 计算，$n_{\text{occ}}$ 与 $n_{\text{vis}}$ 分别表示采样参考中遮挡线段与可见线段的数量。实践中，在区间 $(0, 1]$ 内对 100 个等距阈值进行网格搜索、每个体素采样 1000 个可见性样本，便足以找到逐体素最优阈值。根据场景稀疏程度不同，所有 LoD 的联合阈值优化耗时在 20–120 秒之间。图 9 展示了利用计算出的阈值在不同细节层次上学习到的可见性。最优阈值显著提升了重建质量，尤其有效消除了归因于哈希网格编码中可见哈希冲突的相关性压缩伪影。如果不使用该方法，则需要增大哈希表尺寸以减少冲突，但这会带来更高的显存开销。无论哪种情形，图 10 均表明阈值优化能有效减少漏光。

> **图 9（Fig. 9）说明**：我们的最优阈值自动处理由哈希网格冲突引起的相关性伪影，并显著提升跨细节层次可见性重建的稳定性。对计算出的阈值进行可视化还能揭示*跨 LoD* 的相关性，表明网络成功利用了联合多分辨率学习。本例采用哈希表大小 $S = 2^{19}$ 及每层 2 个特征；如最后一列 LoD 0 所示，将 $S$ 增至 $2^{25}$ 虽能减少冲突伪影，但对重建质量并无进一步提升。

> **图 10（Fig. 10）说明**：对比使用全局固定可见性阈值 0.5 与应用逐体素最优阈值的渲染差异。在较强常值 $[6, 4, 2]$ RGB 光照下以更高像素分辨率渲染 LoD 0 时，固定阈值方案暴露出多处相关性漏光，而我们计算出的最优阈值成功解决了这一问题。

### 4.5 高效光线遍历（Efficient Ray Traversal）

为了使第 4 节所述的渲染过程具备实用性，我们在管线中应用了两项关键优化。

**保相关性随机遍历（Correlation-Preserving Stochastic Traversal）**。与在每个遍历的体素边界都以一定概率产生碰撞的随机方法相比，我们的保相关性二值阈值方法对长程无遮挡光路自然需要更多遍历步数。在保留遮挡的前提下重新引入少量随机成分，可大幅缩短渲染时间。为此，我们基于网格遍历过程中推断出的连续可见性，应用传统俄罗斯轮盘赌（Russian Roulette）方法的变体：我们将每个体素内推断出的无碰撞概率作为光线穿过该体素时存活概率（Survival Probability）的下界。当网络对查询线段推断出的遮挡概率很低时，存活概率很高，路径绝不应在该体素内终止。为限制此方法引入的方差，我们整体上采用极低的终止概率（极高的存活概率）：通过计算上界，使得在最高网格分辨率下，沿对角线穿过所有体素的光线中至多 0.001% 被终止。对于 $512^3$ 分辨率，这对应约 99.25% 的存活概率，在方差与加速比之间取得了良好平衡。图 11 展示了该随机遍历策略带来的收益。

> **图 11（Fig. 11）说明**：我们的随机遍历以极小方差换取显著效率提升。在 LoD 2 下与不采用随机遍历的方法对比（均在较高像素分辨率下等时渲染 10 秒以更清晰展示噪点差异）：无随机遍历耗时 `83.5 ms / frame`，采用随机遍历后降至 `41.2 ms / frame`，从而在相同时间预算内一致地获得更低方差。

**流压缩（Compaction）**。在我们的框架中，到达下一个散射事件需要遍历多个非空体素，在查询线段被遮挡之前可能需要执行多次可见性推理。在波前（Wavefront）渲染架构中，这会造成单条长光线成为性能瓶颈。因此，为均衡 GPU 负载，我们在每批可见性推理之后均执行流压缩（Compaction）；同时，与标准波前路径追踪器（Wavefront Path Tracer）一样，在每次散射事件之后也执行压缩。关于并行流压缩（Parallel Stream Compaction）的更多细节可参阅 Billeter 等人 [2009]。

---

## 5 表示训练（TRAINING THE REPRESENTATIONS）

本节介绍如何在特定细节层次上选择体素，以及如何采样外观网络与可见性网络的输入以生成所需训练数据。

### 5.1 训练分布（Training Distribution）

我们的训练数据是在线实时生成（Generated on the Fly）的：在所有细节层次的完整定义域上进行采样，并为所有训练输入生成蒙特卡洛（MC）估计值。为避免生成收敛真值参考数据的高昂代价，我们采用噪声到噪声训练（Noise-to-Noise Training）[Lehtinen et al. 2018]。训练输入的采样包含两步：离散采样 LoD 与体素索引，以及对所选体素定义域进行连续采样。

**体素与 LoD 采样（Voxel and LoD Sampling）**。为了选择用于学习的体素，我们先从最高分辨率中均匀采样一个稀疏体素，并均匀采样一个细节层次（LoD）。若该 LoD 并非最高分辨率，则确定其在对应低分辨率下的父体素。这一做法会自动为包含更多高分辨率活跃体素的低分辨率体素分配更多样本。我们发现，相比于在所有细节层次的体素上完全均匀采样，该方法能显著改善收敛速度。我们也尝试过在各细节层次间非均匀分配样本的方案，但不同场景间性能波动很大，而上述方案的泛化能力更佳。

**积分域采样（Sampling the Integration Domain）**。无论学习所选体素的可见性还是外观，都需要在体素边界上采样顶点。为网络生成参考样本的唯一硬性要求是覆盖整个输入域，但样本密度决定了它们在损失函数最小化过程中的权重。一种朴素做法是在边界上均匀采样两点，并丢弃落在同一面上的样本对；然而图 12a 表明，这并不能带来体素内部几何的均匀采样。因此，我们优化了 $\boldsymbol{p}_o$ 与 $\boldsymbol{p}_i$ 所构成线段的密度：如图 12b 所示，当从单位球面上均匀采样方向 $\boldsymbol{\omega}_o$、并依据体素各面沿该方向的投影面积（Projected Area）对边界采样时，内部线段密度将变为均匀分布。

具体而言，给定随机方向 $\boldsymbol{\omega}_o$，为按投影面积采样体素各面，我们计算每个面的法线 $\mathbf{n}$ 与 $\boldsymbol{\omega}_o$ 的点积，并丢弃结果为负的面；随后按点积大小的比例从剩余面中采样一个面，并在该面上随机均匀采样一点 $\boldsymbol{p}_o$。相对的入射点 $\boldsymbol{p}_i$ 则由从 $\boldsymbol{p}_o$ 出发沿方向 $-\boldsymbol{\omega}_o$ 追踪的光线与体素边界的交点给出。

> **图 12（Fig. 12）说明**：对比在边界上均匀采样两点（排除同面点对）**(a)** 与本文方法 **(b)** 所产生的采样密度。每张子图中，左侧插图显示体素内部线段密度，右侧插图显示边界上点 $\boldsymbol{p}_o$ 和 $\boldsymbol{p}_i$ 的密度（(a) 均匀点密度导致内部线段密度不均，(b) 实现了均匀线段密度）。

**学习域正则化（Learning Domain Regularisation）**。对于某些资产，原始几何可能恰好落在体素边界上。此时，由于浮点精度误差，网络可能会学习到错误的可见性。为在不引入偏差的前提下避免该问题，我们通过将体素边界向外轻微挤出（Extruding）来学习一个略大的定义域（参见图 13）。对前述采样过程而言，这仅相当于在体素向外扩展的范围内额外做一次均匀采样。实践中我们发现，将定义域沿原体素尺寸向外扩展 0.5% 即可解决该问题。注意，推理时仍仅查询原始体素边界，仅学习域被略微扩展。

> **图 13（Fig. 13）说明**：我们的采样域正则化（将 $\partial \mathcal{V}$ 扩展至 $\partial \mathcal{V} + \epsilon$）解决了表面紧贴原始体素边界时可能引发的浮点精度误差。

### 5.2 构造外观估计器（Constructing the Appearance Estimator）

我们结合无偏蒙特卡洛（MC）估计与噪声到噪声训练 [Lehtinen et al. 2018] 来训练式 (3) 中的平均体素吞吐量函数 $\varphi_{\mathcal{V}}(\boldsymbol{\omega}_o, \boldsymbol{\omega}_i)$（其中涉及路径积分）。对每个体素，我们均匀采样用于训练的入射与出射方向 $\boldsymbol{\omega}_o$ 和 $\boldsymbol{\omega}_i$。式 (3) 分母给出的体素 $\mathcal{V}$ 内几何的可见几何面积通过拒绝采样（Rejection Sampling）进行采样：如前一节所述，我们沿方向 $\boldsymbol{\omega}_o$ 的光线视角在体素投影边界上按提议分布（Proposal Distribution）$p_{\boldsymbol{\omega}_o}(\boldsymbol{p}_o) \propto |\boldsymbol{\omega}_o \cdot \mathbf{n}_o|$ 均匀生成点 $\boldsymbol{p}_o$，并对体素内部几何进行光线追踪，以检验采样点是否落在可见几何面积内并决定是否接受。注意，所有采样的 $\boldsymbol{p}_o$（无论被接受还是被拒绝）均可用于可见性训练，因为拒绝准则直接决定了任意采样位置对的参考可见性。未与内部几何相交的点样本在外观训练中被拒绝，从而得到被接受样本的训练分布 $p_{\boldsymbol{\omega}_o}^{\Phi}(\boldsymbol{p}_o)$：

$$p_{\boldsymbol{\omega}_o}^{\Phi}(\boldsymbol{p}_o) := \frac{p_{\boldsymbol{\omega}_o}(\boldsymbol{p}_o)}{\int_{\partial \mathcal{V}} \big(1 - V_{\mathcal{M}}(\boldsymbol{p}_o, \mathcal{R}_{\partial \mathcal{V}}(\boldsymbol{p}_o, -\boldsymbol{\omega}_o))\big) p_{\boldsymbol{\omega}_o}(\boldsymbol{p}_o) \, dA(\boldsymbol{p}_o)}.$$

由此，我们可以采样出射点 $\boldsymbol{p}_o$，并用基于 $p_{\boldsymbol{\omega}_o}^{\Phi}(\boldsymbol{p}_o)$ 的蒙特卡洛估计替换式 (3) 中的外层积分，得到简化等式：

$$\varphi_{\mathcal{V}}(\boldsymbol{\omega}_o, \boldsymbol{\omega}_i) = \mathbb{E}\left[ \int_{\partial \mathcal{V}} T_{\mathcal{V}}(\boldsymbol{p}_o, \boldsymbol{\omega}_o; \boldsymbol{p}_i, \boldsymbol{\omega}_i) |\boldsymbol{\omega}_i \cdot \mathbf{n}_i| \, dA(\boldsymbol{p}_i) \right].$$

注意，由于吞吐量 $T_{\mathcal{V}}(\boldsymbol{p}_o, \boldsymbol{\omega}_o; \boldsymbol{p}_i, \boldsymbol{\omega}_i)$ 中体素边界上的空散射分布为 $f(\boldsymbol{\omega}_n, \boldsymbol{p}_i, \boldsymbol{\omega}_i) = \delta(\boldsymbol{\omega}_n - \boldsymbol{\omega}_i) / |\mathbf{n}_i \cdot \boldsymbol{\omega}_n|$，入射点 $\boldsymbol{p}_i$ 完全由体素内部的光线交互与固定入射方向 $\boldsymbol{\omega}_i$ 决定。同样，$T_{\mathcal{V}}(\boldsymbol{p}_o, \boldsymbol{\omega}_o; \boldsymbol{p}_i, \boldsymbol{\omega}_i)$ 路径积分中的第一次交互也由出射路径顶点处的空散射交互所表示的已采样 $\boldsymbol{p}_o$ 和 $\boldsymbol{\omega}_o$ 唯一确定。为估计剩余的嵌套积分，我们从出射方向开始执行标准路径追踪，并按对应的 BSDF 重要性采样密度（Importance Sampling Densities）$p(\boldsymbol{\omega}_j \mid \boldsymbol{\omega}_{j-1}, \mathbf{v}_j)$ 采样内部入射方向。将所有方向分布转换至面积测度，并将相应的雅可比行列式（Jacobian Determinants）与几何项的对应部分相消，即可得到最终的蒙特卡洛估计式：

$$\varphi_{\mathcal{V}}(\boldsymbol{\omega}_o, \boldsymbol{\omega}_i) = \mathbb{E}\left[ \sum_{n=1}^{\infty} \frac{\prod_{j=1}^{n} f(\boldsymbol{\omega}_{j-1}, \mathbf{v}_j, \boldsymbol{\omega}_j) |\boldsymbol{\omega}_j \cdot \mathbf{n}_j|}{\prod_{j=1}^{n-1} p(\boldsymbol{\omega}_j \mid \boldsymbol{\omega}_{j-1}, \mathbf{v}_j)} V_{\mathcal{M}}(\mathbf{v}_n, \boldsymbol{p}_i) \right].$$

实践中该求和并不会包含无穷多项，因为路径在若干次交互后会穿出体素边界，使后续所有项归零。如图 14 所示，推导出的估计器通过递归光线追踪实现：从采样点 $\boldsymbol{p}_o$ 沿方向 $\boldsymbol{\omega}_o$ 出发，在每个击中点若来自方向 $\boldsymbol{\omega}_i$ 的入射光未被体素内其他几何遮挡，则累加其吞吐量，并按击中点散射分布的比例重要性采样新的光线追踪方向。重复该过程直至采样光线穿出当前训练体素的边界。阴影测试（Shadow Testing）通过在体素内每次遇到的交互点沿方向 $\boldsymbol{\omega}_i$ 向体素边界发射一条额外的阴影光线（Shadow Ray），以检测是否存在内部遮挡几何。

> **图 14（Fig. 14）说明**：为获取外观网络的参考样本，我们可以在单次遍历中为不同边界位置 $\boldsymbol{p}_i$ 聚合多个吞吐量样本（$T_{\mathcal{V}}(\boldsymbol{p}_o, \boldsymbol{\omega}_o; \boldsymbol{p}_i^k, \boldsymbol{\omega}_i)$）。图中红色叉号表示阴影测试失败（被内部遮挡），橙色叉号表示路径在体素边界处终止。

---

## 6 实验结果（RESULTS）

我们展示了将神经预过滤管线应用于不同结构与复杂度的场景所取得的结果。我们分析了方法的内存占用与运行性能，以及感知 ꟻLIP 误差（Perceptual ꟻLIP Error）[Andersson et al. 2020]——该指标近似人类在交替查看渲染图像与对应真值图时所感知到的视觉差异。除本文展示的结果外，我们还在补充材料中提供了更详尽的对比和展示方法时间稳定性（Temporal Stability）的视频。我们在 GPU 波前路径追踪器（GPU Wavefront Path Tracer）中实现了本方法：使用 *nanovdb* [Museth 2021] 表示为每个体素存储一个可见性阈值的稀疏网格，使用 *tiny-cuda-nn* 库 [Müller 2021] 并将标量设为半精度浮点数（Half-Precision Floats）以优化网络训练与推理，同时在其中加入了二元交叉熵损失与我们的循环网格编码。所有实验均在单张 NVIDIA RTX 3080 GPU 上完成。

**训练时间（Training Times）**。为了使用第 4.2 节与第 4.3 节所述的损失函数训练表示，我们对两个网络及其各自的网格编码均使用 Adam 优化器 [Kingma and Ba 2014]，学习率设为 $\eta = 0.005$。单步优化的计算时间随场景复杂度变化，其中大部分开销用于体素内的光线与传输路径追踪。为了提升外观训练中的路径追踪效率，我们应用了标准的基于反照率的俄罗斯轮盘赌（Albedo-Based Russian Roulette），以无偏方式截断理论上无限长的散射事件序列。

表 1 报告了图 16 所示全部测试场景的训练时间。由于使用了更多编码参数，可见性网络的训练通常收敛较慢。可见性与外观两种表示均可在分钟级别完成训练——相较于先前需要数小时乃至数天训练的工作 [Bako et al. 2023; Vicini et al. 2021]，这使预处理阶段的神经表示向真实资产管线的实用化迈进了一大步。值得注意的是，我们将外观分解为两个独立表示的设计允许在仅修改材质时进行局部重新训练（Partial Re-Train）；而对于快速、低质量预览，则可减少参数量。

> **表 1（Table 1）**：所有场景每 100 步的平均训练时间与总训练时间。视场景复杂度不同，收敛需 8000–12000 步。与其他场景相比，FRACTAL 场景在训练期间采样的路径在几何内部滞留时间更长，导致外观网络训练耗时增加。

| 场景（Scene） | 可见性网络（100 步 / 总计） | 外观网络（100 步 / 总计） | 总计（Total） |
| :--- | :---: | :---: | :---: |
| ARCADE | 2.52s / 5.04m | 1.08s / 2.16m | **7m12s** |
| BAY CEDAR | 5.48s / 10.96m | 4.93s / 9.86m | **20m49s** |
| ROVER | 3.12s / 6.24m | 1.66s / 3.32m | **9m33s** |
| PANDANUS | 6.13s / 12.26m | 4.41s / 8.82m | **21m4s** |
| FRACTAL | 8.11s / 16.22m | 12.03s / 24.06m | **40m16s** |

**LoD 效率（LoD Efficiency）**。按设计初衷，本方法在应用于海量几何图元或具有高分辨率微观细节的材质时能够实现极高的压缩率。如表 2 所示，对于具有高频几何细节的资产，我们测得 80% 至 90% 以上的存储空间节省。然而，压缩存储并非我们的首要目标。尽管原则上所有细分程度足够高的场景都可以用这种方式压缩，但本方法的高效表示主要瞄准涉及多次弹射间接散射的高频外观（例如树叶间的光线散射）。图 15 表明，我们的方法有效地将多次弹射的着色评估坍缩（Collapse）为更少次数的体素外观评估（代表完整、聚合后的光传输）。因此，我们在像素间获得了更高的路径长度均匀性，仅在相应 LoD 尺度下尚无法预解析长程相关性的位置存在较小的残留差异。

为了评估运行时效率，我们以固定分辨率渲染了图 15 所示的所有细节层次，并绘制了平均渲染时间随最大路径长度变化的关系曲线。尽管当前原型实现中还不能宣称渲染耗时随细节层次降低呈完美的指数缩放，但在最高与最低细节层次之间我们已经观察到高达 $5\times$ 的加速比。在当前原型中，我们还无法与原生实时路径追踪性能直接竞争；但随着神经表示硬件/软件加速的进一步发展以及更优采样技术的引入，我们预期这一平衡将在未来发生改变。关于方差缩减（Variance Reduction）能力的初步分析将在本节稍后给出。

> **图 15（Fig. 15）说明**：上方展示了 LoD 4 下的平均路径长度与暴力路径追踪（Brute-Force Path Tracing）的对比，证明了本方法压缩光传输的有效性。下方对比了固定 $1024^2$ 图像在各细节层次及路径追踪参考下的性能：曲线给出 128 samples/pixel、不同最大路径长度下的平均渲染时间，虚线表示最高 LoD 在最大深度 $10^3$ 时的耗时。我们在各分辨率下实现了交互级至实时级性能。

**重建质量（Reconstruction Quality）**。我们在不同复杂度的场景上评估了方法的重建质量，并逐一讨论图 16 所示各场景带来的独特挑战；各场景的内存占用见表 2。所有参与对比的场景均以无限路径深度（Unlimited Path Depth）渲染，即路径仅通过俄罗斯轮盘赌终止。这是与参考图进行公平对比的唯一合理方式，因为我们的预过滤技术压缩了光传输，广义体素路径空间中的弹射次数并不对应于常规路径追踪器中的路径深度。

> **表 2（Table 2）**：各网络的内存占用及与各 LoD 关联的稀疏体素网格总大小。原始场景大小按包含纹理与几何的二进制文件大小计量。

| 场景（Scene） | 可见性网络（$S=2^{19}$）每层特征 | 可见性网络可训练参数 | 外观网络（$S=2^{19}$）每层特征 | 外观网络可训练参数 | 体素网格稀疏度（LoD 0 / 6） | 体素网格总大小 | LoD 总内存占用 | 原始场景大小 | 空间节省率 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| ARCADE | 2 | 3.81M (7.63 MB) | 2 | 3.80M (7.60 MB) | 99.43% / 71.48% | 4.08 MB | 19.31 MB | 68.28 MB | **71.72%** |
| BAY CEDAR | 8 | 15.04M (30.09 MB) | 4 | 7.56M (15.12 MB) | 98.71% / 78.71% | 8.93 MB | 54.14 MB | 752.92 MB | **92.81%** |
| ROVER | 4 | 7.54M (15.10 MB) | 4 | 7.56M (15.12 MB) | 98.62% / 72.07% | 9.45 MB | 39.67 MB | 187.41 MB | **78.83%** |
| PANDANUS | 8 | 15.04M (30.09 MB) | 4 | 7.56M (15.12 MB) | 98.91% / 54.69% | 8.60 MB | 53.81 MB | 1.40 GB | **96.16%** |
| FRACTAL | 8 | 15.04M (30.09 MB) | 4 | 7.56M (15.12 MB) | 87.74% / 29.69% | 86.23 MB | 131.44 MB | 1.92 GB | **93.15%** |

- **ARCADE**（图 16）几何相对简单，但包含大片平坦表面及多张高分辨率纹理（含变化粗糙度参数）。本方法无需对大尺度类表面几何做任何特殊处理即可高精度重建几何。墙上的海报因跨体素反射率剧烈变化而较难预过滤；得益于场景的高稀疏性（最高分辨率下 99.43% 的体素为空），我们依然能用较小的网络在所有尺度下取得良好效果（见表 2）。
- **BAY CEDAR** 是结构化几何与非结构化几何混合的典型案例：树干、中等枝干与顶部树叶呈现出不同类型的空间相关性。本方法精确捕获了这一连续谱，即使在低分辨率下体素占据比例很低的细枝也能准确重建；在高分辨率下，这些特征则由稀疏编码自然捕获。
- **ROVER** 具有更复杂的类表面结构组合，并呈现多尺度细节（例如车顶的细天线以及大量光泽材质与漫反射材质混合的微小部件）。这对外观网络极具挑战，在 LoD 0 处尤为明显；随着分辨率降低，过滤后外观中的高频成分减弱，重建误差随之下降。
- **PANDANUS** 是对本方法最具挑战性的场景。其叶片由大量细长类毛发结构构成，导致跨体素的外观高频剧烈变化。在某些细节层次上，我们发现很难稳健地学习可见性与外观以确保整体传输能量完全守恒（Energy Conserved）。在多次重新训练间精度有所波动，且每次受影响的细节层次不同，而其余层次的误差则大幅降低。这提示了一个值得后续研究的有趣课题：如何设计最优训练策略，在所有细节层次间平衡能量损失。
- **FRACTAL** 包含无数错综复杂的细节，形成了极其致密的几何（可从表 2 中 LoD 0 和 LoD 6 的稀疏度看出）。尽管如此，本方法在所有细节层次均实现了高质量重建。注意，该场景仅使用单一漫反射材质，所有着色均源于被高频遮挡所调制的多次散射，而这些效果在低分辨率下必须由外观网络学习出来。

> **图 16（Fig. 16）说明**：本方法在一组具有不同材质与几何相关性的场景上的对比。为了在同一分辨率下与标准路径追踪器对比，每个场景均在体素大小约等于像素大小的细节层次下渲染。平均 ꟻLIP 误差排除空白背景像素；报告的耗时对应 $512^2$ 图像以 1024 spp 渲染至收敛的结果。
>
> | LoD | ARCADE (耗时 / ꟻLIP) | BAY CEDAR (耗时 / ꟻLIP) | ROVER (耗时 / ꟻLIP) | PANDANUS (耗时 / ꟻLIP) | FRACTAL (耗时 / ꟻLIP) |
> | :--- | :---: | :---: | :---: | :---: | :---: |
> | LoD 0 | 71s / 0.0687 | 96s / 0.1520 | 50s / 0.1894 | 74s / 0.1899 | 57s / 0.0903 |
> | LoD 1 | 52s / 0.0618 | 84s / 0.1022 | 36s / 0.1556 | 71s / 0.1843 | 49s / 0.0857 |
> | LoD 2 | 40s / 0.0559 | 72s / 0.0826 | 26s / 0.1517 | 70s / 0.2055 | 37s / 0.1168 |
> | LoD 3 | 26s / 0.0480 | 52s / 0.1152 | 18s / 0.1307 | 65s / 0.0987 | 24s / 0.0973 |
> | LoD 4 | 17s / 0.0387 | 32s / 0.0982 | 15s / 0.1071 | 43s / 0.1706 | 15s / 0.0708 |
> | LoD 5 | 11s / 0.0341 | 18s / 0.0815 | 12s / 0.0490 | 28s / 0.0908 | 12s / 0.0557 |
> | LoD 6 | 8s / 0.0407 | 11s / 0.0438 | 9s / 0.0426 | 18s / 0.0447 | 11s / 0.0388 |

**方差分析（Variance Analysis）**。相比于未过滤的路径追踪（随着视距增加、单个像素覆盖越来越多的聚合细节，方差会随之上升），本方法中的预过滤外观表示如预期般降低了方差。图 17 对比了多个场景在“体素匹配像素足迹”分辨率下各细节层次的方差。即使对于具有复杂可见性的资产，我们的预过滤技术也能有效降低方差。

> **图 17（Fig. 17）说明**：本方法尚未应用任何重要性采样，因此在较高细节层次上单像素方差较高；但随着细节层次降低，本方法的方差显著减小，而传统路径追踪因追踪相同光路其复杂度保持恒定。我们的随机遍历仅引入微小的额外方差。

**与先前工作的对比（Comparisons to Previous Work）**。我们首先在图 18 中针对 OAK TREE 和 BARE TREE 两个场景，将本神经预过滤方法与 Loubet 等人 [2017] 提出的先进混合 LoD（Hybrid LoD）技术进行对比。与他们的方法相比，我们的方法显著降低了误差，尤其是在聚合细节增多、几何从相关性向无相关性过渡时。在最高分辨率下，他们的 OAK TREE 重建除边缘轻微模糊外仍接近参考图；但随着分辨率降低，其模糊在 ꟻLIP 误差图中演变为明显缺陷，并伴随不良的整体变亮（Brightening）。即便在无相关性假设较为合理的树叶区域，其在低分辨率下应保留的高频细节也出现了精度损失。对于仅由树干和树枝构成、具有简单类表面结构的 BARE TREE，他们的分割流程过早切换到了体近似，导致树枝遭受典型的体表示过度模糊（Overblurring）。相比之下，本方法在所有尺度与几何构型下均保持了低误差。在内存占用方面，我们的神经方法相比他们提升了 27% 的压缩率：Hybrid LoD 存储 OAK TREE 需要 3.72 MB 纹理与网格加 79.22 MB 稀疏体数据，总计 **82.94 MB**；而我们的方法仅需 22.64 MB 体素网格与 37.72 MB 双网络参数，总计 **60.36 MB**。

> **图 18（Fig. 18）说明**：本神经预过滤管线与 Hybrid LoD [Loubet et al. 2017] 在低、中、高三种细节层次下的对比（OAK TREE 使用可见性 8 特征/外观 4 特征；BARE TREE 均为 4 特征）。平均 ꟻLIP 误差：
> - **OAK TREE**：LoD 1（本文 `0.0944` vs Loubet `0.1968`）、LoD 3（本文 `0.0897` vs Loubet `0.2315`）、LoD 5（本文 `0.0604` vs Loubet `0.2236`）。
> - **BARE TREE**：LoD 1（本文 `0.0445` vs Loubet `0.1352`）、LoD 3（本文 `0.0593` vs Loubet `0.1029`）、LoD 5（本文 `0.0195` vs Loubet `0.0924`）。

我们还在图 19 中与 Bako 等人 [2023] 提出的深度外观预过滤（Deep Appearance Prefiltering）方法进行了对比。他们当前的实现仅支持直接光照（Direct Lighting），我们在外观训练时通过将路径深度限制为 2 来模拟该设定。他们需要在 GPU 集群上耗时 0.5–2 天进行昂贵训练，而我们的整条管线在单张 GPU 上不到 1 小时即可完成训练，并取得更优的整体重建质量。

> **图 19（Fig. 19）说明**：本方法与 Bako 等人 [2023] 在 LoD 1 下的对比。受方向光照明的光泽树木材质呈现出大量极具挑战性的镜面高光（两个网络均采用每层 8 特征的哈希网格以应对）。平均 ꟻLIP 误差：本文 `0.0645` vs Bako `0.0836`。

**相关性可见性（Correlated Visibility）**。在第 4.4 节中，我们提出了优化逐体素阈值以提升可见性精度的方法。图 20 在两种不同哈希表尺寸下，对比了我们的“二值相关性感知可见性追踪最优阈值法”与简单的“随机可见性（Stochastic Visibility）”替代方案。在随机替代方案中，可见性网络的输出被直接解释为概率。对于类体细节，它有时能够超越二值分类，且免去了阈值优化步骤（注意，即使点对点可见性变为随机的，部分学习到的相关性仍被保留）。如果哈希表尺寸可以充分增大且场景具有强类体特征，随机方案是有效的；但对于一般场景，这种简化的随机方案极易出现漏光，而我们发现完全保相关性的最优阈值方案在整体上更为稳健。

> **图 20（Fig. 20）说明**：最优阈值与随机阈值化（Stochastic Thresholding）在 LoD 1 下的对比。将可见性网络的哈希表大小增至 $S = 2^{21}$ 会改善随机阈值在类体特征上的表现，但代价是类表面特征误差增大并可能引入漏光（上方橙框 ꟻLIP：Optimal $S=2^{21}$ `0.1072` / Stoc. `0.1246`，Optimal $S=2^{19}$ `0.1111` / Stoc. `0.1337`；下方绿框 ꟻLIP：Optimal $S=2^{21}$ `0.2475` / Stoc. `0.2341`，Optimal $S=2^{19}$ `0.2559` / Stoc. `0.2512`）。

**局限性与未来工作（Limitations and Future Work）**。我们展示出，在部分剩余的困难案例中，仍需进一步研究能够在所有细节层次上确定性控制误差的优化外观学习策略——尤其在需要用精度换取压缩率时，应优先保障稳健的能量守恒（Energy Conservation）。关于复杂外观的通用表达容量：基于球谐函数的方向编码虽高效，但可能无法完整捕获复杂高频外观；当过滤后的外观需要保留锐利光泽高光时，可能需要全频率（潜在参数化）编码的方向适配版本（如优化哈希网格、三平面（Tri-Planar）或八面体贴图（Octahedral Maps））。此外，还需定制化重要性采样以稳健训练此类现象，从而可靠地覆盖所有关键角度构型。借鉴主动探索（Active Exploration）[Diolatzis et al. 2022] 思想自动适配训练分布，是极具前景的未来方向。如方差分析中所讨论的，在运行时为复杂聚合分布设计高效的重要性采样策略，是进一步提升神经表示在实际渲染应用中效率的关键下一步。动态内容的高效压缩正成为神经表示的研究热点 [Park et al. 2021; Pumarola et al. 2021; Wang et al. 2022b]，近期也有针对我们所用参数化编码类型的有趣探索 [Song et al. 2023]。在性能方面，随着图形学中神经组件软件生态的成熟，将遍历逻辑优化为在单个核函数（Kernel）中融合可见性推理与体素步进（Voxel Stepping），将是一个极佳的优化契机。

---

## 7 结论（CONCLUSION）

随着真实感渲染（Photorealistic Rendering）日益逼近实时效率——尤其是在存储容量有限的 GPU 上——能够保留复杂外观的细节层次技术比以往任何时候都更加重要。我们证明了面向局部外观的神经表示是极具潜力的构建模块，能够在实现高精度重建的同时，带来更均匀的渲染收敛与高压缩率。我们的方法在设计上可与现有基于物理的渲染器良好集成，高效地将问题分解为可见性与外观两大表示。我们展示了用分类神经场（Classifying Neural Fields）表示可见性的优势，能够统一处理从不透明表面到聚合表面的可见性相关性；同时也证明了借助最优分类器理论（Optimal Classifier Theory）提升其效率的有效性，从而直接控制漏光问题。对于高维外观，我们验证了隐式神经表示存储对应高维神经场的有效性。通过本方法，我们涵盖了预过滤的核心要素，并在多样资产上较先前工作取得了显著提升。进一步发展稳健的多尺度学习策略，以及面向复杂聚合分布的高效重要性采样策略，是神经表示在计算机图形学中众多新兴研究方向里极具价值的代表。

---

## 致谢（ACKNOWLEDGMENTS）

我们感谢 Steve Bako 提前提供其深度外观预过滤（Deep Appearance Prefiltering）技术的访问权限，感谢 Johannes Meng 与 Sebastian Herholz 的审校，感谢 Christoph Peters 早期提供的数学洞见，以及匿名审稿人为改进论文提出的宝贵意见与建议。我们也感谢慷慨提供测试场景资产的艺术家与机构：PolyHaven（环境贴图）、华特迪士尼动画工作室（Walt Disney Animation Studio，提供来自 Moana Island Scene 的 BAY CEDAR 和 PANDANUS）以及 vajrablue（ROVER）。本项目获得欧盟“地平线 2020”（Horizon 2020）研究与创新计划玛丽·居里项目（Marie Skłodowska-Curie Grant Agreement No. 956585，https://prime-itn.eu）的资助。

*(注：原文第 15–16 页共收录 59 篇参考文献，此处保留正文引用编号与作者年份，完整参考文献列表可参阅本地原版 PDF。)*

---

## 附录 A：广义体素路径空间测度（GENERALISED VOXEL PATH SPACE MEASURES）

在第 3.1 节中，我们引入了广义体素路径空间 $\mathcal{X}$；此处展示如何借助配置向量 $\bar{\boldsymbol{c}} = (\boldsymbol{c}_0, \dots, \boldsymbol{c}_{l-1}) \in \{0, 1\}^l$ 对其进行严格构造。回顾当 $\boldsymbol{c}_j = 0$ 时 $\boldsymbol{x}_j = \boldsymbol{\omega}_j$，当 $\boldsymbol{c}_j = 1$ 时 $\boldsymbol{x}_j = (\boldsymbol{p}'_j, \boldsymbol{\omega}_j)$。由此，广义体素路径空间定义为：

$$\mathcal{X} = \bigcup_{l=1}^{\infty} \bigcup_{\bar{\boldsymbol{c}} \in \{0, 1\}^l} \mathcal{X}_{\bar{\boldsymbol{c}}}^{(l)}, \quad \mathcal{X}_{\bar{\boldsymbol{c}}}^{(l)} = \times_{i=0}^{l-1} \begin{cases} \mathcal{M}' \times \Omega & \text{if } \boldsymbol{c}_i = 1, \\ \Omega & \text{otherwise.} \end{cases}$$

其对应的测度（Measures）定义为：

$$\mu'(X) = \sum_{l=1}^{\infty} \sum_{\bar{\boldsymbol{c}} \in \{0, 1\}^l} \mu'^{(l)}\!\left(X \cap \mathcal{X}_{\bar{\boldsymbol{c}}}^{(l)}\right),$$

$$d\mu'^{(l)}(\bar{\boldsymbol{x}}) = \prod_{j=0}^{l-1} \begin{cases} dA(\boldsymbol{p}'_j) \, dS(\boldsymbol{\omega}_j) & \text{if } \boldsymbol{c}_j = 1, \\ dS(\boldsymbol{\omega}_j) & \text{otherwise.} \end{cases}$$
