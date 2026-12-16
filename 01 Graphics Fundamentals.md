# Module 1.1 — GPU Fundamentals

## 1. Learning objectives

By the end of this lesson, you should understand:

- The fundamental differences between a CPU and a GPU.
- Why GPUs are particularly good at graphics and parallel computation.
- How GPU execution units process data.
- How the CPU communicates with the GPU.
- How GPU memory works.
- What command buffers and GPU queues are.
- How the CPU and GPU execute concurrently.
- Why synchronization is necessary in Vulkan.
- How Qt RHI abstracts these operations.

---

## 2. What is a GPU?

GPU stands for **Graphics Processing Unit**.

A GPU is a specialized processor designed to execute a large number of operations in parallel.

Consider rendering a Full HD image:

$$
1920 \times 1080 = 2{,}073{,}600 \text{ pixels}
$$

At 60 frames per second:

$$
2{,}073{,}600 \times 60 = 124{,}416{,}000
$$

That is over 124 million output pixels per second.

Each pixel may require calculations involving:

- Texture sampling.
- Lighting.
- Material properties.
- Depth testing.
- Transparency.
- Color computation.

The actual workload can be substantially higher because multiple fragments may contribute to a single pixel.

Many of these calculations can be performed independently, making graphics an excellent candidate for parallel processing.

---

## 3. CPU vs GPU architecture

A CPU is generally optimized for **low latency**, whereas a GPU is optimized for **high throughput**.

### 3.1 CPU architecture

A CPU has relatively few powerful cores, designed to handle complex and diverse instructions.

```text
+---------------------------------------+
|                  CPU                  |
|                                       |
|   +-----------+     +-----------+     |
|   |  Core 0   |     |  Core 1   |     |
|   |  Control  |     |  Control  |     |
|   |  ALU      |     |  ALU      |     |
|   |  Cache    |     |  Cache    |     |
|   +-----------+     +-----------+     |
|                                       |
|   +-----------+     +-----------+     |
|   |  Core 2   |     |  Core 3   |     |
|   |  Control  |     |  Control  |     |
|   |  ALU      |     |  ALU      |     |
|   |  Cache    |     |  Cache    |     |
|   +-----------+     +-----------+     |
|                                       |
|             Shared Cache              |
+---------------------------------------+
```

A CPU dedicates substantial hardware resources to:

- Branch prediction.
- Speculative execution.
- Out-of-order execution.
- Instruction decoding.
- Large caches.
- Complex control flow.

These capabilities help it execute individual tasks quickly.

### 3.2 GPU architecture

A GPU has many arithmetic execution units grouped into larger processing units.

```text
+-----------------------------------------+
|                   GPU                   |
|                                         |
|   +---------------+  +---------------+  |
|   | Processing    |  | Processing    |  |
|   | Group 0       |  | Group 1       |  |
|   |               |  |               |  |
|   | ALU ALU ALU   |  | ALU ALU ALU   |  |
|   | ALU ALU ALU   |  | ALU ALU ALU   |  |
|   | ALU ALU ALU   |  | ALU ALU ALU   |  |
|   +---------------+  +---------------+  |
|                                         |
|   +---------------+  +---------------+  |
|   | Processing    |  | Processing    |  |
|   | Group 2       |  | Group 3       |  |
|   |               |  |               |  |
|   | ALU ALU ALU   |  | ALU ALU ALU   |  |
|   | ALU ALU ALU   |  | ALU ALU ALU   |  |
|   | ALU ALU ALU   |  | ALU ALU ALU   |  |
|   +---------------+  +---------------+  |
|                                         |
|          Cache and Memory System        |
+-----------------------------------------+
```

ALU stands for Arithmetic Logic Unit.

These diagrams are simplified representations rather than actual hardware layouts.

### 3.3 Comparison

| Property | CPU | GPU |
|---|---|---|
| Primary objective | Low latency | High throughput |
| Processing units | Relatively few powerful cores | Many arithmetic execution units |
| Control logic | Complex | Shared across groups of execution units |
| Branching | Highly optimized | Divergent branching can be expensive |
| Parallelism | Task-level and data-level | Massively data-parallel |
| Memory bandwidth | Generally lower | Generally higher |
| Operating system execution | Suitable | Not its primary purpose |
| Graphics rendering | Possible | Highly optimized |

A GPU is not necessarily faster than a CPU at executing an individual operation. Its advantage is performing a large number of operations concurrently.

---

## 4. Latency vs throughput

### 4.1 Latency

Latency is the time required to complete an individual task.

$$
\text{Latency}=T_{\text{completion}}-T_{\text{start}}
$$

For example, if an operation takes 5 milliseconds to complete, its latency is 5 milliseconds.

Lower latency is beneficial for:

- User input processing.
- Event handling.
- Application logic.
- Interactive operations.

### 4.2 Throughput

Throughput measures how much work can be completed in a given amount of time.

$$
\text{Throughput}=\frac{\text{Work completed}}{\text{Time}}
$$

Consider two hypothetical processors:

| | CPU | GPU |
|---|---:|---:|
| Independent operations processed concurrently | 8 | 1,024 |
| Time per batch | 1 ms | 4 ms |
| Operations per second | 8,000 | 256,000 |

Although the GPU takes longer to finish an individual operation in this simplified example, its overall throughput is much higher.

This is why GPUs are effective at:

- Vertex transformations.
- Image processing.
- Volume rendering.
- Lighting calculations.
- Matrix computations.
- Machine learning.

---

## 5. Parallel processing

Suppose we have a mesh containing one million vertices, and we want to rotate the entire mesh.

### 5.1 CPU approach

Using C++ and GLM, we might write:

```cpp
for (auto& vertex : vertices)
{
    vertex = rotationMatrix * vertex;
}
```

Conceptually, the loop processes each vertex individually.

```text
Time ---------------------------------------->

CPU:

Vertex 0 -> Vertex 1 -> Vertex 2 -> Vertex 3
         -> Vertex 4 -> Vertex 5 -> ...
```

Of course, we can optimize CPU execution using multithreading, SIMD and compiler vectorization.

### 5.2 GPU approach

On the GPU, the transformation program is invoked independently for many vertices.

```text
Time ---------------------------------------->

GPU:

Execution 0 -> Transform vertex 0
Execution 1 -> Transform vertex 1
Execution 2 -> Transform vertex 2
Execution 3 -> Transform vertex 3
Execution 4 -> Transform vertex 4
Execution 5 -> Transform vertex 5
...
```

Mathematically, every vertex undergoes the same operation:

$$
v'_i = Rv_i
$$

Where:

- $v_i$ is the original vertex.
- $R$ is the rotation matrix.
- $v'_i$ is the transformed vertex.

Transforming vertex 0 does not depend on transforming vertex 1.

This is known as **data parallelism**.

A simple GPU vertex shader performing this operation looks like:

```glsl
#version 450

layout(location = 0) in vec3 position;

layout(binding = 0) uniform Transform
{
    mat4 rotationMatrix;
} ubo;

void main()
{
    gl_Position = ubo.rotationMatrix
                * vec4(position, 1.0);
}
```

Do not worry about the GLSL syntax for now. We will study it in detail when rendering our first triangle.

The important thing is that the shader runs for many vertex invocations in parallel.

---

## 6. GPU processing units

Different GPU manufacturers use different terminology for their processing architecture.

| Manufacturer | Processing group |
|---|---|
| NVIDIA | Streaming Multiprocessor (SM) |
| AMD | Compute Unit (CU) / Work Group Processor (WGP) |
| Intel | Xe-core |

For now, let us consider NVIDIA's architecture since you have an NVIDIA RTX GPU.

### 6.1 Streaming Multiprocessor

A Streaming Multiprocessor contains resources such as:

- Arithmetic execution units.
- Registers.
- Instruction schedulers.
- Shared memory.
- Load/store units.
- Specialized execution units.

```text
+------------------------------------+
|       Streaming Multiprocessor     |
|                                    |
|          Warp Schedulers           |
|                 |                  |
|       +---------+---------+        |
|       |         |         |        |
|      ALUs      ALUs      ALUs      |
|      ALUs      ALUs      ALUs      |
|      ALUs      ALUs      ALUs      |
|                                    |
|             Registers              |
|         Shared Memory / Cache      |
+------------------------------------+
```

### 6.2 Warp

On NVIDIA GPUs, threads are grouped into sets of 32 called warps.

```text
Warp 0:
+----+----+----+----+-----+-----+
| T0 | T1 | T2 | T3 | ... | T31 |
+----+----+----+----+-----+-----+

Warp 1:
+-----+-----+-----+-----+-----+
| T32 | T33 | T34 | ... | T63 |
+-----+-----+-----+-----+-----+
```

The GPU uses a programming model called **SIMT — Single Instruction, Multiple Threads**.

A group executes a common instruction across multiple active threads, with each thread maintaining its own data.

For example:

```glsl
result = input * 2.0;
```

Different invocations receive different inputs:

| Thread | Input | Instruction | Result |
|---|---:|---|---:|
| 0 | 10 | Multiply by 2 | 20 |
| 1 | 20 | Multiply by 2 | 40 |
| 2 | 30 | Multiply by 2 | 60 |
| 3 | 40 | Multiply by 2 | 80 |

In Vulkan, related groups of shader invocations are exposed through the **subgroup** concept.

Do not assume that all GPUs use a subgroup size of 32.

### 6.3 Branch divergence

Consider the following shader code:

```glsl
if (value > 0.5)
{
    result = value * 2.0;
}
else
{
    result = value * 3.0;
}
```

Suppose the threads within a warp take different branches.

```text
Thread:    T0    T1    T2    T3
Branch:    IF    ELSE  IF    ELSE

Execute IF branch:
           ON    OFF   ON    OFF

Execute ELSE branch:
           OFF   ON    OFF   ON
```

When a warp follows different execution paths, some lanes may remain inactive while others execute. This can reduce execution efficiency.

This is called **branch divergence**.

Branching is not inherently bad in GPU programming. Divergent and computationally expensive branches are what we need to pay attention to.

---

## 7. GPU memory architecture

### 7.1 Discrete GPU

A discrete GPU typically has its own dedicated memory, called VRAM.

```mermaid
flowchart LR
    A[CPU] <--> B[System RAM]
    A <-->|PCI Express| C[GPU]
    C <--> D[GPU VRAM]
```

Your NVIDIA RTX 3050 Ti laptop GPU is an example of a discrete GPU.

The CPU typically works with system memory, while the GPU can efficiently access its own device-local memory.

### 7.2 Integrated GPU

An integrated GPU generally shares physical system memory with the CPU.

```mermaid
flowchart TD
    A[CPU] <--> C[Shared System RAM]
    B[Integrated GPU] <--> C
```

Sharing physical memory does not eliminate the need for synchronization or appropriate memory management.

### 7.3 GPU memory hierarchy

```text
         +------------------+
         |    Registers     |  Fastest, smallest
         +------------------+
                  |
         +------------------+
         |  Shared Memory   |
         +------------------+
                  |
         +------------------+
         |     L1 Cache     |
         +------------------+
                  |
         +------------------+
         |     L2 Cache     |
         +------------------+
                  |
         +------------------+
         |   Global Memory  |  Larger
         |      VRAM        |
         +------------------+
```

This is a conceptual representation. Actual memory hierarchies and relationships vary by GPU architecture. Shared memory is explicitly managed by shaders and is not necessarily a sequential cache level.

| Memory type | Typical purpose |
|---|---|
| Registers | Per-invocation temporary variables |
| Shared memory | Communication within compute workgroups |
| Cache | Faster access to recently accessed data |
| Global memory | Meshes, textures, buffers and render targets |
| Host memory | Application data on the CPU |

### 7.4 Host-visible vs device-local memory

Vulkan makes different memory properties available explicitly.

| Memory property | Description |
|---|---|
| `VK_MEMORY_PROPERTY_DEVICE_LOCAL_BIT` | Memory local to the device, generally suitable for GPU access |
| `VK_MEMORY_PROPERTY_HOST_VISIBLE_BIT` | Memory that can be mapped into the CPU address space |
| `VK_MEMORY_PROPERTY_HOST_COHERENT_BIT` | Eliminates the need for explicit flushing and invalidation of mapped memory for host cache management; synchronization is still needed |
| `VK_MEMORY_PROPERTY_HOST_CACHED_BIT` | Memory cached on the CPU side |

These properties can be combined. For example, some memory may be both device-local and host-visible.

In Vulkan, VK_MEMORY_PROPERTY_HOST_VISIBLE_BIT means that memory allocated from that memory type can be mapped into the CPU's virtual address space using vkMapMemory().

However, HOST_VISIBLE does not necessarily mean GPU VRAM.

1. On a discrete GPU

A discrete GPU typically has two relevant memory configurations:

| Memory Type | Physical Location | CPU Accessible | GPU Accessible |
|---|---|---|---|
| DEVICE_LOCAL | GPU VRAM | Usually no | Yes |
| HOST_VISIBLE | System RAM | Yes | Yes |
| DEVICE_LOCAL + HOST_VISIBLE | GPU VRAM (typically) | Yes | Yes |

The third case is particularly interesting.

Some discrete GPUs expose a portion, or potentially all, of their VRAM through a CPU-accessible PCIe BAR (Base Address Register).

For example:

* GPU has 12 GB VRAM.
* A CPU-accessible BAR window exposes some or all of that VRAM.
* Vulkan may expose a memory type with both DEVICE_LOCAL and HOST_VISIBLE.
The CPU can map allocations from that memory type using vkMapMemory().

With Resizable BAR enabled, a larger portion of VRAM may be CPU-addressable.

2. Does Vulkan use mmap() internally?

On Linux, the Vulkan driver may use mmap() or another kernel-supported mapping mechanism internally.

Conceptually:

```mermaid
flowchart TD
    A["CPU Virtual Address"]
    B["vkMapMemory()"]
    C["CPU Page Tables"]
    D["PCIe BAR Address Range"]
    E["GPU VRAM"]

    A --> B --> C --> D --> E
```


The important distinction is:

* mmap() is an operating-system mechanism.
* vkMapMemory() is the Vulkan API.
* The Vulkan driver manages the underlying mapping.

You should not directly call mmap() on ordinary Vulkan device memory.

3. How do you know whether VRAM is CPU-mappable?

Inspect VkPhysicalDeviceMemoryProperties.

```cpp
VkPhysicalDeviceMemoryProperties props;
vkGetPhysicalDeviceMemoryProperties(device, &props);

for (uint32_t i = 0; i < props.memoryTypeCount; ++i)
{
    const auto flags = props.memoryTypes[i].propertyFlags;

    if ((flags & VK_MEMORY_PROPERTY_DEVICE_LOCAL_BIT) &&
        (flags & VK_MEMORY_PROPERTY_HOST_VISIBLE_BIT))
    {
        // Device-local memory that can be mapped by CPU
    }
}
```

Also inspect the memory heap associated with each memory type:

```cpp
const auto heapIndex = props.memoryTypes[i].heapIndex;
const auto& heap = props.memoryHeaps[heapIndex];
```

A heap with VK_MEMORY_HEAP_DEVICE_LOCAL_BIT indicates device-local memory. On a discrete GPU, that typically means VRAM.

4. Important performance consideration

Even when VRAM is CPU-mappable, CPU access is not necessarily fast.

For example:

* GPU accessing local VRAM: high bandwidth.
* CPU accessing system RAM: high bandwidth.
* CPU accessing VRAM over PCIe: significantly lower bandwidth and potentially higher latency.

Also, HOST_VISIBLE does not imply HOST_COHERENT. You may need vkFlushMappedMemoryRanges() or vkInvalidateMappedMemoryRanges() and appropriate synchronization.

5. What about integrated GPUs?

Integrated GPUs typically share physical system RAM with the CPU.

Consequently, memory may simultaneously be:

```cpp
VK_MEMORY_PROPERTY_DEVICE_LOCAL_BIT |
VK_MEMORY_PROPERTY_HOST_VISIBLE_BIT |
VK_MEMORY_PROPERTY_HOST_COHERENT_BIT
```

No PCIe transfer is required between separate RAM and VRAM devices because the CPU and integrated GPU share physical memory.

#### Key takeaway

VK_MEMORY_PROPERTY_HOST_VISIBLE_BIT means CPU-mappable memory, not necessarily CPU-mappable VRAM.

If a Vulkan memory type has both:

```cpp
VK_MEMORY_PROPERTY_DEVICE_LOCAL_BIT |
VK_MEMORY_PROPERTY_HOST_VISIBLE_BIT
```

then, on a typical discrete GPU, it represents VRAM that the CPU can map, often through a PCIe BAR.

One subtle but important distinction: CPU-mappable VRAM does not mean zero-copy access is equally efficient for the CPU and GPU. The CPU may still have to access that VRAM across PCIe.

Qt RHI abstracts most of these memory allocation decisions.

---

## 8. How the CPU transfers data to the GPU

Suppose we have a mesh loaded from an STL file.

Initially, its vertices exist in CPU memory.

```cpp
std::vector<float> vertices = {
    0.0f,  0.5f, 0.0f,
   -0.5f, -0.5f, 0.0f,
    0.5f, -0.5f, 0.0f
};
```

For the GPU to process this geometry, the vertex data must be available through an appropriate GPU resource.

A common upload strategy on discrete GPUs is:

```mermaid
flowchart TD
    A[STL File] --> B[CPU Memory]
    B --> C[Host-visible Staging Buffer]
    C -->|GPU Copy Operation| D[Device-local Vertex Buffer]
    D --> E[Vertex Shader]
    E --> F[Rendering Pipeline]
```

The staging buffer acts as an intermediate resource accessible to the CPU.

The data can then be transferred into memory optimized for GPU access.

### Qt RHI equivalent

```cpp
QRhiBuffer* vertexBuffer = rhi->newBuffer(
    QRhiBuffer::Immutable,
    QRhiBuffer::VertexBuffer,
    sizeof(vertexData)
);

vertexBuffer->create();

QRhiResourceUpdateBatch* updates =
    rhi->nextResourceUpdateBatch();

updates->uploadStaticBuffer(
    vertexBuffer,
    vertexData
);
```

This is an illustrative code fragment, not yet a complete executable application. Here, vertexData is assumed to be a fixed-size C++ array, rather than the std::vector above.

Qt RHI handles the backend-specific details of allocating and uploading the buffer. The upload is scheduled through a resource update batch rather than necessarily occurring immediately.

---

## 9. CPU and GPU communication

The CPU does not directly execute graphics shaders.

Instead, the CPU prepares instructions for the GPU.

```mermaid
flowchart TD
    A[C++ Application] --> B[Qt RHI]
    B --> C[Vulkan Backend]
    C --> D[Vulkan Driver]
    D --> E[GPU Command Processing]
    E --> F[Graphics Pipeline]
    F --> G[Framebuffer]
    G --> H[Presentation]
```

### CPU responsibilities

- Loading assets.
- Managing scene objects.
- Computing application state.
- Updating camera parameters.
- Creating GPU resources.
- Recording rendering commands.
- Submitting work to the GPU.

### GPU responsibilities

- Transforming vertices.
- Processing primitives.
- Rasterization.
- Executing shaders.
- Texture sampling.
- Depth testing.
- Blending.
- Writing rendered results.

Some of the GPU responsibilities use programmable shaders, while others use specialized fixed-function hardware.

---

## 10. What is a command buffer?

A command buffer is a recorded sequence of operations intended for execution by the GPU.

A conceptual command buffer might contain:

```text
Command Buffer
|
+-- Begin Render Pass
+-- Bind Graphics Pipeline
+-- Bind Vertex Buffer
+-- Bind Shader Resources
+-- Set Viewport
+-- Draw 3 Vertices
+-- End Render Pass
```

The CPU records these instructions and submits the recorded work.

### Native Vulkan

```cpp
vkBeginCommandBuffer(commandBuffer, &beginInfo);

// Record rendering commands.
vkCmdBindPipeline(...);
vkCmdBindVertexBuffers(...);
vkCmdDraw(commandBuffer, 3, 1, 0, 0);

vkEndCommandBuffer(commandBuffer);

// Submit the recorded work.
vkQueueSubmit(...);
```

### Qt RHI

```cpp
commandBuffer->beginPass(...);

commandBuffer->setGraphicsPipeline(pipeline);

commandBuffer->setVertexInput(...);

commandBuffer->draw(3);

commandBuffer->endPass();

rhi->endFrame(swapChain);
```

The examples intentionally omit initialization and other required parameters. They demonstrate the equivalent sequence of operations.

**Important:** Calling draw() does not mean that rendering has completed on the GPU. It records a drawing operation to be submitted as part of the frame.

---

## 11. What is a GPU queue?

A GPU queue is an interface through which applications submit work for device execution.

```mermaid
flowchart LR
    A[CPU Application] --> B[Command Buffers]
    B --> C[GPU Queue]
    C --> D[GPU Execution]
```

Vulkan exposes queues with different capabilities.

### 11.1 Graphics queue

Used for graphics-related operations:

- Draw calls.
- Rendering passes.
- Graphics pipeline commands.

### 11.2 Compute queue

Used for general-purpose GPU computations.

Examples:

- Mesh deformation.
- Image processing.
- Volume data processing.
- Parallel reductions.
- Particle simulation.

### 11.3 Transfer queue

Used for data movement.

Examples:

- Buffer-to-buffer copies.
- Buffer-to-image copies.
- Texture uploads.
- GPU-to-CPU readbacks.

```mermaid
flowchart LR
    A[CPU] --> B[Graphics Queue]
    A --> C[Compute Queue]
    A --> D[Transfer Queue]

    B --> E[Graphics Work]
    C --> F[Compute Work]
    D --> G[Memory Transfers]
```

These are logical queues. A GPU is not guaranteed to have separate independent hardware execution resources for every queue.

A single Vulkan queue can support graphics, compute and transfer operations.

### 11.4 Queue families

A queue family is a collection of queues with common capabilities and properties.

A hypothetical GPU might expose:

| Queue family | Graphics | Compute | Transfer | Queue count |
|---|---|---|---|---:|
| Family 0 | Yes | Yes | Yes | 4 |
| Family 1 | No | Yes | Yes | 2 |
| Family 2 | No | No | Yes | 1 |

The actual queue families depend on the GPU and its driver.

Qt RHI manages normal queue selection and submission for us.

---

## 12. CPU-GPU asynchronous execution

The CPU and GPU are separate processors and can execute concurrently.

### Without pipelining

```text
Time ---------------------------------------------->

CPU: [Prepare F0]           [Prepare F1]
GPU:             [Draw F0]              [Draw F1]
```

The CPU waits until the GPU finishes rendering before preparing the next frame.

This creates unnecessary idle time.

### With pipelining

```text
Time ---------------------------------------------------->

CPU: [Prepare F0][Prepare F1][Prepare F2][Prepare F3]
GPU:             [Draw F0]   [Draw F1]   [Draw F2]
```

While the GPU is rendering frame 0, the CPU can prepare frame 1.

This concept is fundamental to **frames in flight**.

### Performance example

Assume:

- CPU frame preparation takes 4 ms.
- GPU rendering takes 10 ms.

Without overlap:

$$
T_{\text{frame}}=T_{\text{CPU}}+T_{\text{GPU}}
$$

$$
T_{\text{frame}}=4+10=14\ \text{ms}
$$

$$
\text{FPS}=\frac{1000}{14}\approx71.4
$$

With ideal pipelining, steady-state frame throughput is determined by the slower processor:

$$
T_{\text{frame}}=\max(T_{\text{CPU}},T_{\text{GPU}})
$$

$$
T_{\text{frame}}=\max(4,10)=10\ \text{ms}
$$

$$
\text{FPS}=\frac{1000}{10}=100
$$

The individual frame still needs both stages. Pipelining improves throughput, not necessarily the end-to-end latency of an individual frame.

---

## 13. Why synchronization is necessary

Imagine the CPU updates a uniform buffer containing a model transformation matrix.

```text
CPU writes rotation matrix A
GPU starts reading rotation matrix A

CPU writes rotation matrix B
GPU is still reading the same memory
```

This creates a resource access hazard.

The GPU might read incorrect or unintended data because the CPU updated the memory too early.

Vulkan provides explicit synchronization mechanisms to avoid such problems.

### 13.1 Fence

A fence commonly allows the CPU to determine whether a submitted GPU operation has completed.

```mermaid
sequenceDiagram
    participant CPU
    participant GPU

    CPU->>GPU: Submit commands with fence
    CPU->>CPU: Prepare other tasks
    GPU->>GPU: Execute commands
    GPU-->>CPU: Fence signals completion
    CPU->>CPU: Safely reuse completed resources
```

Conceptually similar to waiting for an asynchronous task to complete in C++, although GPU fences have their own execution and memory semantics.

### 13.2 Semaphore

A semaphore establishes dependencies between GPU operations or submissions.

```mermaid
sequenceDiagram
    participant T as Transfer Queue
    participant G as Graphics Queue

    T->>T: Upload vertex data
    T-->>G: Signal semaphore
    G->>G: Wait dependency satisfied
    G->>G: Render using vertex data
```

### 13.3 Pipeline barrier

A pipeline barrier establishes execution and memory dependencies between GPU operations. It can also be involved in image layout transitions.

```text
Compute shader writes vertex buffer
                |
         Pipeline barrier
                |
Graphics pipeline reads vertex buffer
```

Without the appropriate dependency, graphics work might access the buffer before the compute writes are ready.

### Comparison

| Mechanism | Common purpose |
|---|---|
| Fence | GPU completion notification to CPU |
| Semaphore | Dependency between GPU submissions |
| Pipeline barrier | Execution and memory dependencies between operations |
| Event | Fine-grained synchronization |

We will cover synchronization in detail with real examples in advanced lessons.

---

## 14. How Qt RHI simplifies Vulkan

When using native Vulkan, developers are responsible for managing many low-level operations.

Qt RHI provides higher-level abstractions for these operations.

| Concept | Native Vulkan | Qt RHI |
|---|---|---|
| Graphics device | `VkDevice` | `QRhi` |
| GPU buffer | `VkBuffer` | `QRhiBuffer` |
| Command recording | `VkCommandBuffer` | `QRhiCommandBuffer` |
| Work submission | `vkQueueSubmit()` | Managed by QRhi |
| Buffer upload | Staging buffer and copy commands | `QRhiResourceUpdateBatch` |
| Synchronization | Fences, semaphores, barriers | Largely managed internally |
| Frame presentation | `vkQueuePresentKHR()` | Normally through `QRhi::endFrame()` |

These are conceptual equivalents rather than exact one-to-one mappings.

A typical Qt RHI rendering frame looks like:

```mermaid
flowchart TD
    A[Prepare Resources] --> B["QRhi::beginFrame()"]
    B --> C[Schedule Resource Updates]
    C --> D["QRhiCommandBuffer::beginPass()"]
    D --> E[Record Draw Commands]
    E --> F["QRhiCommandBuffer::endPass()"]
    F --> G["QRhi::endFrame()"]
    G --> H[GPU Execution and Presentation]
```

Qt RHI uses deferred command recording and manages normal swapchain submission and resource lifetime synchronization internally.

---

## 15. Application to MVX

Consider a medical scene containing:

- Femur mesh.
- Tibia mesh.
- Pelvis mesh.
- Implant mesh.
- Camera.
- Lights.

The application should ideally separate CPU-side and GPU-side responsibilities.

```mermaid
flowchart TD
    subgraph CPU
        A[Scene Graph / ECS]
        A --> B[Scene Extraction]
        B --> C[Render Data]
        C --> D[Command Recording]
    end

    subgraph GPU
        E[Vertex Buffers]
        F[Uniform Buffers]
        G[Graphics Pipeline]
        H[Render Target]

        E --> G
        F --> G
        G --> H
    end

    D --> G
```

For example, if a femur mesh contains one million vertices, rotating the femur should generally not require recalculating and uploading all one million vertices from the CPU.

Instead:

1. Upload the mesh vertices once.
2. Keep the original mesh in GPU memory.
3. Calculate the transformation matrix using GLM.
4. Upload the transformation matrix when it changes.
5. Transform vertices inside the vertex shader.

Assuming each vertex position contains three 32-bit floating-point values:

$$
\text{MeshSize}=1{,}000{,}000\times3\times4
$$

$$
\text{MeshSize}=12{,}000{,}000\ \text{bytes}
$$

A 4x4 floating-point transformation matrix requires:

$$
\text{MatrixSize}=4\times4\times4=64\ \text{bytes}
$$

| Approach | Data uploaded per transformation |
|---|---:|
| Updating all vertex positions | 12 MB |
| Updating a transformation matrix | 64 bytes |

The matrix upload is approximately 187,500 times smaller, excluding resource alignment, additional attributes and transfer overhead.

This is one of the fundamental reasons we perform rendering transformations on the GPU.

---

## 16. Common misconceptions

| Misconception | Reality |
|---|---|
| GPUs are always faster than CPUs | It depends on the workload and its parallelism |
| GPU cores are equivalent to CPU cores | Their architecture and execution models differ |
| A draw call immediately renders an object | GPU execution is generally asynchronous |
| A GPU queue guarantees strictly sequential completion | Operations may overlap unless dependencies restrict them |
| Multiple GPU queues guarantee parallel execution | Actual concurrency depends on hardware and workload |
| Integrated GPUs do not need synchronization | Shared memory still requires correct synchronization |
| Qt RHI eliminates all synchronization concerns | It manages many backend details, but application-level resource correctness is still necessary |

---

## 17. Knowledge check

Try answering these questions before proceeding to the next lesson.

1. Why does a GPU have higher throughput than a CPU?
2. What is the difference between latency and throughput?
3. Why is vertex transformation suitable for parallel execution?
4. What is SIMT?
5. What is branch divergence?
6. What is the difference between VRAM and system RAM?
7. Why do we need staging buffers?
8. What is the difference between a command buffer and a GPU queue?
9. Can the CPU prepare the next frame while the GPU renders the current frame?
10. What is the difference between a fence, semaphore and pipeline barrier?
11. Does calling QRhiCommandBuffer::draw() immediately complete GPU rendering?
12. Why should we upload a transformation matrix instead of transformed mesh vertices?

### Problem-solving exercise

Consider a rendering application where:

- CPU processing takes 8 ms per frame.
- GPU processing takes 12 ms per frame.

Calculate:

1. FPS without CPU-GPU pipelining.
2. Theoretical maximum FPS with pipelining.
3. Which processor is the bottleneck?
4. What happens to the maximum FPS if CPU processing is reduced from 8 ms to 2 ms?

---

## 18. Summary

- CPUs are primarily optimized for low-latency execution.
- GPUs are primarily optimized for high-throughput parallel computation.
- Graphics workloads naturally provide data parallelism.
- GPU commands are recorded and submitted for asynchronous execution.
- CPU and GPU processing can overlap.
- Synchronization ensures correct execution and memory access.
- Qt RHI abstracts many low-level Vulkan resource management and synchronization operations.
- Efficient rendering minimizes unnecessary CPU-to-GPU data transfers.

## 19. References

- [NVIDIA GPU Programming Model](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)
- [NVIDIA SIMT Execution Model](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html)
- [Vulkan Fundamentals](https://docs.vulkan.org/spec/latest/chapters/fundamentals.html)
- [Vulkan Queues](https://docs.vulkan.org/guide/latest/queues.html)
- [Vulkan Synchronization](https://docs.vulkan.org/spec/latest/chapters/synchronization.html)
- [Qt QRhi Documentation](https://doc.qt.io/qt-6/qrhi.html)
- [Qt QRhiCommandBuffer Documentation](https://doc.qt.io/qt-6/qrhicommandbuffer.html)

---

**Next lesson: Module 1.2 — The Graphics Rendering Pipeline: How a Triangle Becomes Pixels.**

We will study every stage of the graphics pipeline, starting from three vertices in CPU memory and ending with a colored triangle on your monitor.
