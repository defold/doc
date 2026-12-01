---
title: Defold 3D模型动画
brief: 本手册介绍了如何在 Defold 中使用 3D 模型动画。
---

# 3D 模型动画

模型组件可以播放从 glTF 文件导入的骨骼动画和变形目标动画。骨骼动画使用模型的骨骼对模型中的顶点应用变形。变形目标动画，也称为混合形状动画，通过对备用顶点位置的权重进行动画处理来改变模型的形状。

关于如何将 3D 数据导入到模型中以进行动画的详细信息，请参阅[模型文档](/manuals/model)。

  ![Blender animation](images/animation/blender_animation.png)
  ![Wiggle loop](images/animation/suzanne.gif)


## 播放动画

使用 [`model.play_anim()`](/ref/model#model.play_anim) 播放模型动画。省略图层选项时，动画在基础层上播放：

```lua
function init(self)
    -- 在 #model 上来回播放 "wiggle" 动画
    model.play_anim("#model", "wiggle", go.PLAYBACK_LOOP_PINGPONG)
end
```

::: important
Defold 目前仅支持烘焙的骨骼动画。骨骼动画需要为每个动画骨骼的每个关键帧设置矩阵，而不是将位置、旋转和缩放作为单独的键。

动画也是线性插值的。如果您进行更高级的曲线插值，动画需要从导出器进行预烘焙。
:::

### 变形目标 {#morph-targets}

变形目标是同一网格的替代形状。每个目标都会存储位置、法线和切线增量，并且每个目标都有一个混合权重，用来控制应用该形状的程度。权重为 `0` 表示该目标没有效果，权重为 `1` 表示应用完整的目标形状。如果着色器和资源按此方式制作，超出该范围的值也可用于夸张效果。

Defold 会从 glTF 模型数据导入变形目标和初始变形权重。对变形权重进行动画处理的 glTF 动画会导入到模型动画集中，并且可以像骨骼动画一样使用 [`model.play_anim()`](/ref/model#model.play_anim) 播放：

```lua
function init(self)
    model.play_anim("#model", "smile", go.PLAYBACK_LOOP_FORWARD)
end
```

变形目标数据可以单独使用，也可以与骨骼动画配合使用。变形权重由基础层驱动。[附加动画层](#playing-multiple-animations)只作用于骨架，忽略变形权重轨道，因此无法在附加层上单独播放变形目标片段。可以在基础层播放变形目标片段，同时在附加层播放骨骼动画片段。如果模型有动画数据但没有骨架，则只能使用变形目标动画数据，也无法使用附加层。

仍然可以将骨骼动画播放与来自其他来源的变形目标变化结合，例如从脚本中使用 `model.set_blend_weights()` 设置变形目标权重。

也可以从脚本读取并覆盖变形目标权重。[`model.get_blend_weights()`](/ref/model#model.get_blend_weights) 会返回模型中第一个带有变形目标的网格的当前权重。[`model.set_blend_weights()`](/ref/model#model.set_blend_weights) 会将脚本覆盖应用到模型中每个带变形的网格：

```lua
function init(self)
    local weights = model.get_blend_weights("#model")
    weights[1] = 0.75
    weights[2] = 0.25
    model.set_blend_weights("#model", weights)
end
```

权重表使用 Lua 从 1 开始的索引，顺序与网格中的变形目标相同。额外的值会被忽略；对于变形目标数量多于表中值数量的网格，缺失的值会按零处理。脚本覆盖会在每帧动画之后应用，直到被清除：

```lua
model.set_blend_weights("#model")     -- 清除覆盖值
model.set_blend_weights("#model", nil) -- 同样会清除覆盖值
```

### 着色器支持

要渲染变形目标，模型材质的顶点着色器需要采样生成的 `morph_targets` 纹理，并将加权增量应用到顶点数据。变形目标纹理是一个 2D 数组纹理，每个变形目标使用三个数组层：位置增量、法线增量和切线增量。

引擎会把当前的变形权重提供给名为 `morph_targets_weights` 的顶点着色器 uniform。每个 `vec4` 存储四个权重，因此 `morph_targets_weights[2]` 可以容纳八个变形目标。

下面的示例展示了非实例化模型材质中相关的顶点着色器部分：

```glsl
#version 140

in highp vec4 position;
in mediump vec2 texcoord0;
in mediump vec3 normal;
in mediump vec4 tangent;

out mediump vec2 var_texcoord0;
out mediump vec3 var_normal;
out mediump vec4 var_tangent;

uniform vs_uniforms
{
    mediump mat4 mtx_worldview;
    mediump mat4 mtx_proj;
    mediump mat4 mtx_normal;
    // Each vec4 stores four blend weights. Use morph_targets_weights[1]
    // for up to 4 morph targets, [2] for up to 8, [3] for up to 12, etc.
    mediump vec4 morph_targets_weights[2];
};

uniform sampler2DArray morph_targets;

vec2 get_morph_uv(int vertex_index, int width, int height)
{
    int x = vertex_index % width;
    int y = vertex_index / width;
    return vec2(
        (float(x) + 0.5) / float(width),
        (float(y) + 0.5) / float(height)
    );
}

void apply_morph_target(vec2 uv, float weight, int target,
    inout vec3 position_delta, inout vec3 normal_delta, inout vec3 tangent_delta)
{
    if (weight == 0.0) {
        return;
    }

    int position_layer = target * 3 + 0;
    int normal_layer = target * 3 + 1;
    int tangent_layer = target * 3 + 2;

    position_delta += weight * texture(morph_targets, vec3(uv, position_layer)).xyz;
    normal_delta += weight * texture(morph_targets, vec3(uv, normal_layer)).xyz;
    tangent_delta += weight * texture(morph_targets, vec3(uv, tangent_layer)).xyz;
}

void get_morph_target_data(int vertex_index,
    out vec3 position_delta, out vec3 normal_delta, out vec3 tangent_delta)
{
    position_delta = vec3(0.0);
    normal_delta = vec3(0.0);
    tangent_delta = vec3(0.0);

#ifndef EDITOR
    ivec3 texture_size = textureSize(morph_targets, 0);
    vec2 uv = get_morph_uv(vertex_index, texture_size.x, texture_size.y);

    apply_morph_target(uv, morph_targets_weights[0].x, 0, position_delta, normal_delta, tangent_delta);
    apply_morph_target(uv, morph_targets_weights[0].y, 1, position_delta, normal_delta, tangent_delta);
    apply_morph_target(uv, morph_targets_weights[0].z, 2, position_delta, normal_delta, tangent_delta);
    apply_morph_target(uv, morph_targets_weights[0].w, 3, position_delta, normal_delta, tangent_delta);
    apply_morph_target(uv, morph_targets_weights[1].x, 4, position_delta, normal_delta, tangent_delta);
    apply_morph_target(uv, morph_targets_weights[1].y, 5, position_delta, normal_delta, tangent_delta);
    apply_morph_target(uv, morph_targets_weights[1].z, 6, position_delta, normal_delta, tangent_delta);
    apply_morph_target(uv, morph_targets_weights[1].w, 7, position_delta, normal_delta, tangent_delta);
#endif
}

void main()
{
    vec3 position_delta;
    vec3 normal_delta;
    vec3 tangent_delta;
    get_morph_target_data(gl_VertexIndex, position_delta, normal_delta, tangent_delta);

    vec3 morphed_position = position.xyz + position_delta;
    vec3 morphed_normal = normalize(normal + normal_delta);
    vec3 morphed_tangent = normalize(tangent.xyz + tangent_delta);

    var_texcoord0 = texcoord0;
    var_normal = normalize((mtx_normal * vec4(morphed_normal, 0.0)).xyz);
    var_tangent = vec4(normalize((mtx_normal * vec4(morphed_tangent, 0.0)).xyz), tangent.w);

    gl_Position = mtx_proj * mtx_worldview * vec4(morphed_position, 1.0);
}
```

这里需要 `#ifndef EDITOR` 包装，因为编辑器中尚不支持模型动画预览，所以生成的变形目标纹理数据只在运行时可用。如果网格包含更多变形目标，请增大 `morph_targets_weights` 数组大小，并添加更多 `apply_morph_target()` 调用。

::: important
上面的着色器示例使用了 `textureSize()`，不适用于 OpenGL ES 2.0。
:::

### 骨骼层级

模型骨架中的骨骼在内部表示为游戏对象。

您可以在运行时检索骨骼游戏对象的实例 id。函数[`model.get_go()`](/ref/model#model.get_go)返回指定骨骼的游戏对象的 id。

```lua
-- 获取我们 wiggler 模型的中间骨骼游戏对象
local bone_go = model.get_go("#wiggler", "Bone_002")

-- 现在可以对游戏对象做一些有用的操作...
```

### 游标动画

除了使用`model.play_anim()`来推进模型动画外，*Model*组件还公开了一个`cursor` 属性，可以使用`go.animate()`进行操作（有关[属性动画](/manuals/property-animation)的更多信息）：

```lua
-- 在 #model 上设置动画但不启动它
model.play_anim("#model", "wiggle", go.PLAYBACK_NONE)
-- 将游标设置为动画的开头
go.set("#model", "cursor", 0)
-- 使用 in-out quad 缓动在 0 和 1 之间对游标进行 pingpong 补间。
go.animate("#model", "cursor", go.PLAYBACK_LOOP_PINGPONG, 1, go.EASING_INOUTQUAD, 3)
```

## 同时播放多个动画 {#playing-multiple-animations}

使用动画层可以让同一个模型同时播放多个骨骼动画。例如，角色在基础层上播放跑步动画，同时在只影响上半身的图层上播放挥手动画。各层有各自的动画、播放进度、播放速率和完成回调。

用 [`model.animation_layer()`](/ref/model#model.animation_layer) 创建图层定义，再通过 `model.play_anim()` 的 `layer` 选项传入其数值句柄。仅创建定义不会开始播放，也不会将图层附加到模型上。

下面的示例假设模型的动画集含有 `run` 和 `wave`，且骨架中有一根名为 `spine` 的骨骼。请替换为自己资源中的名称：

```lua
local function wave_done(self, message_id, message, sender)
    if message.layer == hash("upper_body") then
        -- Reveal the running animation beneath the upper-body layer.
        model.cancel("#model", { layer = self.upper_body })
    end
end

function init(self)
    self.upper_body = model.animation_layer("upper_body", {
        order = 1,
        weight = 1,
        bones = { "spine" }
    })

    -- Run on the base layer.
    model.play_anim("#model", "run", go.PLAYBACK_LOOP_FORWARD)

    -- Wave with the spine and its descendants while the legs keep running.
    model.play_anim("#model", "wave", go.PLAYBACK_ONCE_FORWARD, {
        layer = self.upper_body,
        blend_duration = 0.15
    }, wave_done)
end

function final(self)
    model.destroy_animation_layer(self.upper_body)
end
```

### 图层定义与骨骼遮罩 {#layer-definitions-and-bone-masks}

图层名可以是字符串或哈希值。传入 `model.animation_layer()` 的选项决定该层如何影响姿势：

| 选项 | 说明 |
|---|---|
| `order` | 必填的正整数。首先计算基础层，然后按顺序值从小到大计算各附加层。 |
| `weight` | 作用权重，范围从 `0` 到 `1`，默认为 `1`。权重为 `0` 时姿势不变，但动画仍会播放并正常完成。 |
| `bones` | 可选的骨骼名称数组，元素可以是字符串或哈希值。选中的每根骨骼及其所有后代都包含在内。省略此选项或传入空数组可作用于所有骨骼。 |

附加到同一模型上的各层，其名称和顺序值都必须分别唯一。骨骼名称必须存在于该模型的骨架中。使用相同句柄播放另一个动画会替换该层当前的动画。如果创建另一份名称或顺序值冲突的定义，并在同一模型上播放，则会报错。

骨骼遮罩选中的是骨骼的局部变换。选中的骨骼仍会继承父骨骼的运动，即使父骨骼的动画来自其他图层。遮罩范围内，若该层的动画缺少某些通道，这些通道将使用骨架的静止姿势变换。

每一层的姿势都会与下方各层的结果混合。权重为 `1` 时，当前层会完全覆盖选中骨骼的姿势；较小的权重会在下层姿势与当前层姿势之间插值。不同层的权重不会相互归一化，各层也不会将动画偏移量相加。遮罩重叠时，后面的层可以覆盖前面的层。

图层定义不可变，创建后修改选项表不会改变该层。同一句柄可以复用于多个模型；即使骨架不同，只要各骨架中都存在选中的骨骼名即可。每个模型独立维护播放状态，因此在某个模型上播放、调整进度或取消图层都不会影响其他模型。请保留共享定义，直到所有使用其句柄的代码都用完它。

### 混合与完成 {#blending-and-completion}

图层首次开始播放时，`blend_duration` 控制其影响如何从零逐渐增大到设定权重。在同一层上播放另一个动画时，`blend_duration` 控制两个片段间的交叉淡化。替换片段不会重新开始图层首次播放时的淡入。基础动画和其他层会继续独立播放。

播放动画时如果不指定 `layer` 选项，只会改变基础动画，已有的附加层仍会保留。

图层上的单次播放动画结束后，该层会保持最后的姿势，直到在它上面播放另一个动画或取消它。播放完成不会自动移除图层。上面的示例在完成回调中取消挥手层，从而重新显示跑步动画。完成消息的字段详见[完成回调](#completion-callbacks)。

### 读取和修改图层播放状态 {#reading-and-changing-layer-playback}

在 `go.get()` 和 `go.set()` 的选项中传入图层的**名称哈希值**：

```lua
local options = { key = hash("upper_body") }
local animation = go.get("#model", "animation", options)
local cursor = go.get("#model", "cursor", options)
local playback_rate = go.get("#model", "playback_rate", options)

go.set("#model", "cursor", 0.5, options)
go.set("#model", "playback_rate", 0.5, options)
```

`animation` 为只读属性。`cursor` 是从 `0` 到 `1` 的归一化进度，`playback_rate` 是播放速率倍数，负值会被限制为 `0`。这些属性描述目标模型的播放状态，与共享的图层定义相互独立。在交叉淡化过程中，它们指向新切入的动画。

省略选项可访问基础动画的属性。访问属性时使用图层名称，而 `model.play_anim()` 和 `model.cancel()` 使用数值句柄。句柄不能用作属性键。访问图层属性前，该层必须已附加到目标模型；访问未知或已取消的层会出错。

### 取消和销毁图层 {#cancelling-and-destroying-layers}

使用句柄取消单个图层：

```lua
model.cancel("#model", { layer = self.upper_body })
```

下一次更新姿势时，该层的效果消失，基础层及其余图层的效果随即显现。此操作不会调用完成回调。句柄仍然有效，可用于再次播放该层。若句柄有效但图层没有附加到模型上，取消操作不会产生影响。

调用不带图层参数的 `model.cancel("#model")` 会取消该模型上的所有动画，冻结基础姿势并移除所有附加层。

不再需要某个定义时，使用 [`model.destroy_animation_layer()`](/ref/model#model.destroy_animation_layer) 释放它。如果希望在下一次姿势更新时移除该层的效果，请先取消图层，再销毁句柄：

```lua
model.cancel("#model", { layer = self.upper_body })
model.destroy_animation_layer(self.upper_body)
self.upper_body = nil
```

销毁句柄后，它随即失效，不能再用于播放、取消或销毁图层。已在模型上播放的动画不会因此停止。只要图层仍附加在模型上（包括保持结束姿势的情况），模型就会保留图层定义，也仍可通过名称访问属性。句柄销毁后，可以调用不带图层参数的 `model.cancel()`，或销毁、重新加载相应的模型，来移除保留的图层。

丢弃数值句柄或运行 Lua 垃圾回收都不会释放图层定义。请像第一个示例的 `final()` 函数那样显式销毁它。未显式销毁的定义会在脚本上下文结束时释放。

## 完成回调 {#completion-callbacks}

`model.play_anim()` 函数的最后一个参数可传入 Lua 回调。单次播放动画结束时会调用该回调。循环动画不调用它，通过 `model.cancel()` 取消动画或在同一层上用另一个动画替换它也不会调用旧回调。可以在回调中触发事件，或让多个动画依次播放。

```lua
local function wiggle_done(self, message_id, message, sender)
    -- 动画完成
end

function init(self)
    model.play_anim("#model", "wiggle", go.PLAYBACK_ONCE_FORWARD, nil, wiggle_done)
end
```

回调收到的 [`model_animation_done`](/ref/model#model_animation_done) 消息含有 `animation_id` 和 `playback`。对于附加层，`message.layer` 包含图层名称的哈希值，因此可以区分同一动画片段在不同层上的播放。对于基础动画，消息没有 `message.layer` 字段（其值为 `nil`）。

若省略回调，消息会发给启动动画的脚本，可以在 `on_message()` 中处理：

```lua
function on_message(self, message_id, message, sender)
    if message_id == hash("model_animation_done") then
        if message.layer == hash("upper_body") then
            -- A once-mode animation finished on the upper-body layer.
        elseif message.layer == nil then
            -- A once-mode animation finished on the base layer.
        end
    end
end
```

## 播放模式

动画可以播放一次或循环播放。动画的播放方式由播放模式决定：

* `go.PLAYBACK_NONE`
* `go.PLAYBACK_ONCE_FORWARD`
* `go.PLAYBACK_ONCE_BACKWARD`
* `go.PLAYBACK_ONCE_PINGPONG`
* `go.PLAYBACK_LOOP_FORWARD`
* `go.PLAYBACK_LOOP_BACKWARD`
* `go.PLAYBACK_LOOP_PINGPONG`
