# URA Web 演示(统一渲染抽象层)

URA 是一个自研渲染抽象层(RHI):上层 C++ 代码只面向 `ura.h` 单头接口(**管线状态对象 PSO + 不可变绑定组 + 命令列表**),后端可插拔。本仓库是它的 **Web / WASM 版在线演示**。

## 渲染链路

```
demo 代码(只 include ura.h,零 GL/WebGPU 调用)
  └─ URA 接口层(PSO · 绑定组 · CommandList)
       └─ AngleBackend(GLES 3)
            └─ gles-on-webgpu 转译(GLES3 → WebGPU,着色器 GLSL → WGSL)
                 └─ Emscripten(emdawnwebgpu)
                      └─ 浏览器原生 WebGPU
                           └─ Dawn / wgpu → D3D12 · Metal · Vulkan → 显卡
```

同一份 C++ 场景代码在桌面版经 ANGLE 直达 D3D11/Vulkan,在 Web 版经上述链路直达 WebGPU——这是"一套接口、多后端"的现场证据。页面上会实时显示:

- 状态条(能力门探测 → EGL 就绪 → 帧循环运行中)
- **后端**:ANGLE(GLES3 → WebGPU 转译,由渲染链自报)
- **最终落点**:WebGPU 经浏览器 Dawn 调用系统图形 API——Windows=D3D12 / macOS·iOS=Metal / Linux·Android=Vulkan(Chrome 为防指纹把适配器详情掩码为空,网页拿不到实测名,故按平台推定;显卡名仅在浏览器披露时显示)
- FPS(按 requestAnimationFrame 实测)
- 运行日志(演示提炼版,只上屏关键行;完整日志在浏览器控制台 F12)

## 浏览器要求

WebGPU 支持是硬门槛(约九成设备可用):

| 浏览器 | 版本 |
|---|---|
| Chrome / Edge | 113+(Windows/macOS),Android 121+ |
| Safari | 26+(macOS/iOS) |
| Firefox | 稳定版(Windows) |

不满足时页面会给出具体原因,而不是黑屏。非本机访问需 HTTPS(浏览器对 WebGPU 的安全上下文要求)。

## 本地运行

```bash
cd 本目录   # 需 index.html / ura_web.js / ura_web.wasm 三个文件
python -m http.server 8000
# 浏览器打开 http://127.0.0.1:8000/
```

## 文件

| 文件 | 说明 |
|---|---|
| `index.html` | 页面外壳:WebGPU 能力门、状态条、FPS、日志折叠区 |
| `ura_web.js` / `ura_web.wasm` | Emscripten 构建(demo + URA 接口/核心层 + Angle 后端 + gles-on-webgpu 静态库) |

## 致谢

底层转译库为 [gles-on-webgpu](https://gitee.com/xarray/gles-on-webgpu)(Google ANGLE 的 WebGPU 后端派生,The ANGLE Project Authors,BSD 许可);工具链为 [Emscripten](https://emscripten.org/)。
