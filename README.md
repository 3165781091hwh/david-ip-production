# david ip production 的 introduction

## 简介

### 总序

#### 简介

本skill是一个专门为**非专业、没经验、没预算**的品牌宣传者提供的一个**IP形象资产生成Agent技能。**

更直接地讲，本skill可以傻瓜式地**让您的AI agent托管图像/视频生成模型，**使您在不经过多思考、调试的情况下生成相关资产。这些资产包括**IP形象主视觉、文创概念图、微信公众号素材、表情包、海报、视频素材等。**

更多种类的资产正在创作中。值得一提的是，这些IP资产的版权完全属于您。

#### 实际问题

众所周知，缺乏AI经验或设计技能的使用者，在AI创作中时常会遇到种种问题——  

①**质量、一致性**程度不高。  
②并不清楚“模型可以生成什么风格”的图像。或即使清楚，也不知道**“如何下命令使模型生成特定风格的图像”；**  
③对**“可以用什么风格，生成本IP形象资产”**一事缺乏灵感。

举例来讲，如果告诉某个AI agent“我想做一个IP形象”或“我想生成一些海报”。他可能会：  

· 回复“我不能做到这点，因为我不具有图像生成功能”。  
· 在使用图像生成模型时，使用了通用的，而非该图像生成模型特有的提示词方案。  
· 使用风格化的主视觉图作为后续资产生成的参考图，使他们错误地继承了主视觉图的特征。  
· 使用脚本批量化生成单调的文字海报和表情包。  
· 未经审校即交付作品，因此未能完成勘误工作。  
· 交付丑陋或令人尴尬的作品。  
· 在方案未完全确定的情况下即生成大量产品，因此浪费了大量token。

#### 作用

由是观之，决定AI生成作品质量的关键因素——**充足的经验、成熟的工作流、独特的审美，**如果能一站式地继承给不具有经验、工作历史、审美的使用者，就很可能提高其的创作表现、降低其试错成本。

因此，本团队创作的david-ip-production skill，专门为非专业、没经验、没预算的ai设计者提供，使他们可以**通过三言两语的问答，在不甚动用智识的情况下，轻松地做出一套IP可视化资产。**

---

### 一个初学者的skill使用方法

时至今日，面向初学者的skill部署方法，本团队仅推荐一种：  
①告知您的AI agent——请帮我安装“https://github.com/3165781091hwh/david-ip-production”这个skill。安装好之后，告知我如何使用。  
②按照您的AI agent告知您的使用方法使用这个skill

在您使用这个skill的时候，AI agent会带领您（是的，您并不需要“告知他该做什么”，您只需要拍板下决定就行）依次进行如下工作：

<table>
  <tr><td align="center">①</td><td>决定“应该用哪个模型，生成何种风格的什么IP形象”。</td></tr>
  <tr><td align="center">②</td><td>生成该IP形象的三视图，并将其作为此后资产生成的唯一参考。</td></tr>
  <tr><td align="center">③</td><td>生成主视觉图。</td></tr>
  <tr><td align="center">④</td><td>（可选）生成一大堆表情包。</td></tr>
  <tr><td align="center">⑤</td><td>（可选）生成有趣的创意海报。</td></tr>
  <tr><td align="center">⑥</td><td>（可选）为您推荐该IP形象可以转化的文创产品，并生成文创产品概念图。</td></tr>
  <tr><td align="center">⑦</td><td>（可选）生成以IP形象为主题的微信公众号配色方案。</td></tr>
  <tr><td align="center">⑧</td><td>（可选）生成绿幕视频素材，供您剪辑使用——视频直出功能现正在调试。</td></tr>
  <tr><td align="center">⑨</td><td>（可选）生成更多种类的素材。虽然并未经本团队调试，可能质量相对已有种类的较低，但相对未使用此skill的情况更高。</td></tr>
  <tr><td align="center">⑩</td><td>（可选）按照您的方案，而非本skill的方法来生成产品。如果本skill能帮您打开aigc的大门，那绝对是本团队的极大荣幸。</td></tr>
</table>

---

### 本agent的示例产品

①山小路——济南山大路街道的IP形象。选用了比较大众化的形象和风格。

另外，她并非虚构人物，而是确实存在的生物，是周边居民“想要下班”“想要旅游”“想玩”的意念化作的小精灵。有视频为证。

<br>

<p align="center">
  <img src="assets/case-key-visual.webp" width="320" alt="山小路 · 主视觉">
  <img src="assets/case-turnaround.webp" width="420" alt="山小路 · 三视图">
</p>

<p align="center">
  <img src="assets/stickers.webp" width="720" alt="山小路 · 表情包">
</p>

<p align="center">
  <img src="assets/posters.webp" width="720" alt="山小路 · 海报">
</p>

<p align="center">
  <img src="assets/merch.webp" width="340" alt="山小路 · 文创产品概念图">
  <img src="assets/wechat-kit.webp" width="340" alt="山小路 · 微信公众号组件">
</p>

<p align="center">
  <img src="assets/video-01-green-screen.webp" width="240" alt="山小路 · 绿幕视频素材">
  <img src="assets/video-02-scene.webp" width="240" alt="山小路 · 场景视频素材">
  <img src="assets/video-03-ar.webp" width="240" alt="山小路 · AR 视频素材">
</p>

<br>

②济南市大学城实验狗——济南市大学城实验高级中学的IP形象。它是一个体育生小狗。

<br>

<p align="center">
  <img src="assets/case02-key-visual.webp" width="320" alt="济南市大学城实验狗 · 主视觉">
  <img src="assets/case02-turnaround.webp" width="420" alt="济南市大学城实验狗 · 三视图">
</p>

<p align="center">
  <img src="assets/case02-stickers.webp" width="720" alt="济南市大学城实验狗 · 表情贴纸">
</p>

<p align="center">
  <img src="assets/case02-merch.webp" width="340" alt="济南市大学城实验狗 · 文创产品概念图">
</p>

---

### 一个额外的问题

唯一需要您上心的是：使用什么途径生成图像、视频。

如果您的AI agent本身有多模态生成的能力，那当然可以，您只需要担心额度问题。如果您的AI agent不具有多模态生成能力，那么可能需要您“额外找一个图像、视频生成模型”。

如果是您部署在本地的模型或组件，例如comfyui，您可以命令AI agent来尝试连接。如果是其他AI agent不易操作的闭源模型或组件（如网页端的即梦seedance），您可以让AI agent来为您生成“适用此模型的提示词”，然后您自行输入。
