# MyComfyuiWorkflow
Try to make things simple, easy to read and easy to use👾
---
###  SAM3_Mask (Erode_Expand)
A template for edge processing (expand / shrink) on SAM3 masks

針對SAM3 mask去進行"邊緣處理 (擴展/縮減)"的模板

---
###  Video pre-processing
A template for getting the First / Last Frame faster, and for Crop Video / Reverse Video

更快取得 First/Last Frame 以及 Crop Video / Reverse Video 的模板

---
###  video_INPAINT_minimax_h3_r2v_turbo
Local inpainting with Minimax H3 + Sam3

使用 Minimax H3 + Sam3 進行局部Inpaint處理

---
###  EasyTools
Includes:
- Background removal
- Sequence extraction
- Pose (DWpose) and Depth (MarigoldV2) extraction
- Frame interpolation
- Color match
- Image / Video Upscale (SeedVR)

包含:
- 移除背景
- 提取序列
- 提取pose(DWpose)與Depth(MarigoldV2)
- 補幀
- color match
- Image / Video Upscale (SeedVR)
---
### LumenMatch_Qwen_image_2.1
LMstudio Analyzes the direction and color tone of the background light, then relights and composites the character based on it, so the character truly blends into the scene's lighting instead of only having its colors adjusted

搭配 LMstudio 分析背景的光源方位與色調，再依此重新打光並合成，讓角色真正融入場景光線，而非只調整色調

---
### Ref2V_Minimax_Open-H3 Regenerate 2K
Generates a low-res draft with MiniMax H3, then uses Open-H3 Regenerate 2K to upscale in latent space and redraw fine detail into 2K video, instead of simply enlarging it
先用 MiniMax H3 生成低解析度草稿，再以 Open-H3 Regenerate 2K 在 latent 內放大並重繪細節，輸出 2K 影片，而非單純放大