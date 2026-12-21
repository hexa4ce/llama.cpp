# llama.cpp with Q3_NL

Fork of [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) adding the `Q3_NL` quantization type. Not intended for upstream.

`feat/iq3-nl` is the default branch of this repo (`master` is kept clean as the upstream mirror), so a plain `git clone https://github.com/hexa4ce/llama.cpp` checks out the `Q3_NL` branch automatically.

## What Q3_NL is
- `GGML_TYPE_Q3_NL = 44`, block size `QK3_NL = 64`, 28 bytes per block = **3.50 bits per weight**.
- A non-linear 3-bit quantizer: each weight is a 3-bit index into a non-uniform lookup table, scaled per block.
- Supported on CPU and Vulkan (dequant, mat-vec and mat-mul, including the cooperative-matrix paths).

## Build (Vulkan)

**Linux:**
```bash
git clone https://github.com/hexa4ce/llama.cpp
cd llama.cpp
cmake -B build-vulkan -DGGML_VULKAN=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build-vulkan --target llama-server -j
```

**Windows** (PowerShell, with Vulkan SDK + Visual Studio installed):
```powershell
git clone https://github.com/hexa4ce/llama.cpp
cd llama.cpp
cmake -B build-vulkan -DGGML_VULKAN=ON
cmake --build build-vulkan --config Release --target llama-server -j
```

## Driver
- **Windows:** recent AMD Adrenalin.
- **Linux:** Mesa 26.1 or newer, so RDNA 4 exposes `VK_KHR_cooperative_matrix` (prefill is about 2x faster than on Mesa 25).

## Run: `cascade-3-heretic-Q3_NL.gguf` on a 16 GB RX 9070 XT (512k context)

**Linux:**
```bash
GGML_VK_ALLOW_GRAPHICS_QUEUE=1 ./build-vulkan/bin/llama-server -m cascade-3-heretic-Q3_NL.gguf -ngl 99 -fit off -c 524288 -np 1 -b 4096 -ub 1024 -fa on -ctk q8_0 -ctv q8_0 --jinja
```

**Windows (PowerShell):**
```powershell
$env:GGML_VK_ALLOW_GRAPHICS_QUEUE=1
.\build-vulkan\bin\Release\llama-server.exe -m cascade-3-heretic-Q3_NL.gguf -ngl 99 -fit off -c 524288 -np 1 -b 4096 -ub 1024 -fa on -ctk q8_0 -ctv q8_0 --jinja
```

Uses about 15.2 GiB (16.3 GB decimal) of VRAM.
