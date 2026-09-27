### 说明部分
# 1. 文档目的
Shape Shifter Curse 并不是一个只依赖普通 Minecraft API 的模组。其主要玩法建立在多个互相关联的系统之上，包括：
- Form / 阶段系统
- Power 系统
- 玩家动画
- GeckoLib 形态模型
- 玩家状态与同步
- 变身生命周期
- 饰品与附加 Power
- Mixin 修改
- 数据驱动资源
- 客户端渲染与服务端逻辑
因此，对 SSC 进行跨版本或跨 Loader 移植时，最大的困难通常不是编译错误，而是：
代码能够运行，但行为已经与原版本不同。

例如，一个 Power 的 JSON 可以成功读取，但真正对应的事件、Mixin 或运行时状态没有实现；一个动画可以成功播放，但多人同步、动画优先级、fade 或装备模型姿势可能已经不同。
本文件主要记录这些“可以编译但容易移植错”的系统。
# 2. 移植时最大的原则：移植行为，而不是移植代码
SSC 的很多系统不能简单地进行：
Fabric API A
→ 找 Forge API B
→ 方法名改一下
→ 完成

正确流程应当是：
原版代码
↓
确认它真正实现的游戏行为
↓
确认这个行为依赖哪些生命周期、状态与第三方库
↓
在目标平台寻找等价机制
↓
没有等价机制时自行实现
↓
最后进行行为回归测试

例如 Fabric 中：
Origin
→ PowerHolderComponent
→ Apoli Power

到了 Forge 版，并不存在一个可以直接一一替换的系统。
所以最终形成的是：
FormPowerRegistry
FormActivePowerService
FormPowerEvents
MissingPowerEvents
各种专用 Service / Mixin

这已经不是 API 替换，而是重新实现 Power Runtime。
因此在本项目中：
“代码存在”不能作为“移植完成”的判断标准。

至少应区分：
✓ 行为等价
△ 部分实现
✗ 未实现
⚠ 行为错误
? 尚未进行运行时验证
# 3. 玩家动画系统
这是整个 SSC 中最需要单独审计的系统之一。
目前几个主要版本使用的玩家动作播放实现并不相同：
分支 | Minecraft | 玩家动作播放 | 形态模型
-- | -- | -- | --
原版 Fabric master | 1.20.1 | KosmX PlayerAnimator / player-animation-lib | GeckoLib 4.8.4
非官方 ver/1.21.1_main | 1.21.1 | ZigyTheBird PlayerAnimationLib | GeckoLib 4.9.2
非官方 ver/1.21.11 | 1.21.11 | PlayerAnimationLib | GeckoLib 5.4.5
非官方 ver/26.1 | 26.1.2 | PlayerAnimationLib | GeckoLib 5.5.1
Forge master | 1.20.1 | 自实现 BedrockAnimationPlayer | GeckoLib 4.8.4

这里必须区分两个概念。
GeckoLib 负责形态模型。
例如：
美西螈身体
蝙蝠身体
狐狸身体
蜘蛛身体

而 PA / PAL / Forge 自实现播放器负责的是：
玩家骨骼动作
走路
奔跑
攻击
挖掘
趴下
攀爬
吸附
Power Animation

因此“模型正常”并不代表“动画正常”。
## 3.1 PA 与 PAL 的问题
原版 1.20.1 使用 KosmX 系 Player Animator。
高版本非官方移植改为 ZigyTheBird PlayerAnimationLib。
SSC 自己的上层接口基本仍然保持：
playAnimationWithCount(...)
playAnimationWithTime(...)
playAnimationLoop(...)
stopAnimation()

所以从 SSC 的角度，两者都承担：
动画选择
动画播放
动画叠加
过渡
骨骼修改

但底层实现并不是完全相同。
例如 PAL 版本已经存在：
EasingType Easing;
boolean skipFade;

因此迁移 PA → PAL 时，不能只检查：
“这个 animation JSON 能不能播放？”

还需要检查：
fade
easing
animation priority
layer behavior
root transform
first-person / third-person
动画中断
动画重复

# 4. Forge 自实现动画的特殊风险
Forge 1.20.1 没有直接使用 PA/PAL，而是自行实现：
FormAnimationSystem
BedrockAnimationPlayer
PowerAnimationService
PowerAnimationClientHandler

因此 Forge 不只是移植 SSC 动画逻辑，还承担了部分“动画库”的职责。
需要自行保证：
动画文件解析
关键帧采样
骨骼旋转
位置变换
循环
COUNT
TIME
fade
easing
动画优先级
客户端播放时钟
多人同步
实体重新 tracking
跨维度
重生
资源重载
装备姿势

这也是为什么动画系统应当视为一个独立子项目进行测试。
当前动画选择优先级为：
Transform Animation
↓
Power Animation
↓
普通 Form locomotion animation

即：
变身动画优先于 Power 动画，Power 动画优先于普通移动动作。

这类优先级必须明确写入文档，否则未来很容易出现：
攻击动画覆盖变身
吸附动画被 walk 覆盖
使用物品动画突然抢占 Power Animation

# 5. Power Animation 的生命周期
Power Animation 不只是：
服务器发一个动画 ID
→ 客户端播放

原 Fabric 实际维护了完整生命周期。
服务端保存：
powerAnimationID
powerAnimationCount
powerAnimationTime
isAnimationLoop

并区分：
COUNT
TIME
LOOP
STOP

COUNT
表示播放 N 次。
服务器发出后不持续保存，客户端自行完成播放。
TIME
服务器保存剩余时间，并负责结束。
LOOP
服务器认为它是持续状态。
但 Fabric 并不是简单让客户端无限循环。
Fabric 使用：
100 tick heartbeat
120 tick client lease

即服务器约每 5 秒重新同步一次，而客户端动画只有约 6 秒有效期。
因此：
服务器正常
→ 每100 tick续期
→ 动画持续

同步中断
→ 最多120 tick
→ 客户端自动停止

这样可以避免：
STOP 包丢失
→ 客户端永远卡在某个动画

Forge 在迁移时必须保留的是这套生命周期语义，而不仅是 LOOP 这个名称。
# 6. 玩家进入视野后的动画同步
这是多人环境中很容易遗漏的问题。
例如：
玩家 A 已经进入蝙蝠吸附动画

随后玩家 B 进入 A 的 tracking range

如果只有：
动画开始时广播一次

那么 B 永远没有收到那个开始包。
Fabric 的解决方案是：
客户端第一次观察 Player Entity
→ 请求该玩家当前动画状态
→ 服务器返回当前 Power Animation

Forge 也必须存在等价逻辑，例如：
PlayerEvent.StartTracking
→ synchronizeTo(target, tracker)

或者客户端：
发现新的 Player Entity
→ RequestPowerAnimationPacket

不能只依赖动画第一次开始时的广播。
# 7. 装备与玩家模型动画
动画不仅影响 Geo 形态模型，也必须影响：
盔甲
手持物品
帽层
玩家附加 Layer
库存预览模型

这是自实现玩家动画时很容易漏掉的地方。
典型错误是：
身体已经进入 SSC 的 crawling pose

但是：
盔甲仍使用 Vanilla crawling pose
手里的剑仍使用 Vanilla arm pose

最终表现为：
身体和装备分离
手臂与手持物错位
盔甲旋转两次

因此形态动画最终得到的玩家 Pose 应该作为统一基准：
SSC prepared pose
↓
PlayerModel
↓
Armor Layer
Held Item Layer
Hat
其他装备层

不能让每个 Layer 再独立重新计算一次动画。
特别需要注意 vanilla 自己的：
swimming rotation
crawling root transform
sleep transform

如果 SSC 的动画已经提供完整 body transform，就必须防止 vanilla 再加一次，否则会出现“双重旋转”。
# 8. Power 系统
Power 是另一个移植中最大的系统。
Fabric 原版大量依赖：
Origins
Apoli
PowerHolderComponent
OriginComponent

因此原版一个 Form 的 Power 生命周期基本是：
Form
→ Origin
→ OriginComponent
→ PowerHolderComponent
→ Apoli Power runtime

换 Form 时：
component.setOrigin(...)

会让 Apoli 帮助完成大量：
卸载旧 Power
安装新 Power
同步
运行条件
资源状态

Forge 版没有这一层。
因此 Forge 必须自己重新实现：
Power definition registry
Power assignment
Power execution
Power runtime state
Power resources
cooldown
toggle
conditions
actions
network sync
client-side effects

# 9. “Power 存在”不代表“Power 已经移植”
这是 Power 移植审查中最重要的一条。
例如：
{
  "type": "apoli:soul_speed"
}

Forge 能够：
读取这个 JSON
在 K 页显示这个 Power

并不能证明它已经正确工作。
真正要检查的是：
JSON 是否加载
↓
Power ID 是否分配给 Form
↓
对应 runtime 是否实现
↓
事件/Mixin 是否正确
↓
条件是否正确
↓
服务器/客户端语义是否正确
↓
多人环境是否正确

历史上已经出现过很多这种情况。
例如：
simple_looting

看起来“实现了 Looting”，但最初其实使用：
Luck Attribute

而 Fabric 是虚拟 Looting enchantment。
两者不是同一个行为。
类似还有：
soul_speed
enhanced_falling_attack
slowdown_percent
always_sweeping
modify_block_drop
bat_block_attach

都属于：
有代码 ≠ 行为已经等价。

# 10. Power Runtime 状态
Power 定义是全局共享的。
因此绝对不能写：
class SomePower {
    int cooldown;
    boolean active;
}

然后把它当每玩家状态。
因为：
Power Definition

不是：
Player Power Instance

所有玩家相关数据必须存储到：
Capability
Attachment
UUID → Runtime State
Player data component

例如：
cooldown
charge
resource
toggle
temporary state

必须是每玩家独立。
这也是高版本迁移时必须优先检查的地方，因为 Forge Capability、NeoForge Attachment、Fabric CCA 的生命周期都不同。
# 11. Form 与 Power 的同步
服务器应该是 Power assignment 的权威来源。
不能长期依赖：
Client:
根据 formId
自己重新读取 origins JSON
自己推导 Power

否则：
动态 Form
Java Power
服务器 datapack
addon
饰品
reload

都可能让客户端与服务器产生不同结果。
Forge 当前已经开始采用：
Server
→ assignedPowerIds
→ Client

的方式。
但还必须区分：
base Power

和：
effective Power

例如：
基础 Form Power
+ Java Power
+ dynamic form Power
+ extra Power
+ accessory add
- accessory remove

最终运行的应该是：
effectivePowerIds(player)

而不是仅：
idsForForm(form)

# 12. 饰品系统
Fabric 原版饰品 Power 的入口包括：
Trinkets
SSC Accessory
其他兼容饰品 API

装备时：
ApplyAccessoryPowerOnEquip

卸下：
ApplyAccessoryPowerOnUnEquip

并且都只在服务端修改 Power。
当 Form 变化时还会：
ReApplyAccessoryPowerOnPlayerFormChange(player)

重新扫描所有饰品。
因为一个饰品可能定义：
所有 Form 添加 Power
所有 Form 移除 Power
指定 Form 添加 Power
指定 Form 移除 Power
指定 layer 修改 Power

所以：
换 Form 后饰品效果必须重新计算。

Forge 如果采用动态 effectivePowerIds()，则必须保证装备状态本身以及最终有效 Power 集合能够正确同步。
13. Transform 生命周期
Transform 也是不能简化成：
setForm(target);

的系统。
Fabric 正常变身包含：
t = 0
开始变身
锁移动
锁跳跃
失明
开始动画
客户端 overlay

t = 60
实际切换 Form
恶心效果
继续锁定

t = 160
结束
解除状态

因此：
变身开始

和：
Form 真正发生变化

是两个不同时间点。
这是一个非常容易引发 bug 的地方。
例如：
forceTransform(...);

if (!FormManager.current(player).equals(old)) {
    ...
}

在 delayed transform 下就是错误逻辑。
因为调用完成时：
Transform 已经成功启动

但：
Form 还没有变

正确判断应该是：
变身是否成功启动

而不是：
当前 Form 是否已经不同

14. Resource Reload 与 Data Reload
这是 Forge 移植中特别危险的一类生命周期问题。
必须明确区分：
Client Resource Reload

与：
Server Data Pack Reload

F3+T / 材质包刷新属于客户端资源生命周期。
/reload 属于 datapack / server data 生命周期。
不能简单把同一个：
SimpleJsonResourceReloadListener

同时注册到两者，再共享：
static Map<ResourceLocation, ...>

否则可能出现：
客户端 F3+T
→ client resource manager 找不到 data/powers
→ loaded = {}
→ replacePowers({})
→ Power Registry 被清空

在 integrated server 中由于同 JVM static 状态共享，甚至可能连逻辑服务器都一起受到影响。
因此开发时必须先判断一个数据属于：
assets/

还是：
data/

以及：
Client
Server
Both

再决定 reload 生命周期。
# 15. Player Data 生命周期
不同 Loader 的玩家数据机制差异很大：
Fabric
→ Cardinal Components

Forge
→ Capability

NeoForge
→ Attachment / Capability-like system

需要特别验证：
Login
Logout
Death / Clone
Respawn
Dimension Change
Disconnect
Reconnect

例如 Forge Capability：
Clone

不能简单直接读旧 capability，因为旧对象可能已经 invalidate。
所以需要类似：
original.reviveCaps();

try {
    copyData(...);
} finally {
    original.invalidateCaps();
}

这种生命周期差异通常不是业务逻辑问题，却很容易产生：
死亡后 Form 丢失
跨维度状态不同步
重进才恢复

# 16. Mixin 是高版本迁移中最危险的部分之一
普通业务逻辑：
Form Registry
Power Registry
Transformation state

往往可以长期保持。
真正容易因为 Minecraft 版本变化而坏的是：
Mixin target
private method
local variable
field
调用顺序
renderer pipeline
vanilla condition

尤其：
Player
LivingEntity
GameRenderer
PlayerRenderer
EnchantmentHelper
FoodData
Entity movement
Block drop

这些类在 1.20 → 1.21 经常发生结构变化。
因此迁移 Mixin 时不能只确认：
Mixin 成功 apply

还必须确认：
注入的位置仍然代表原来的语义。

# 17. GeckoLib 升级
GeckoLib 也不能当作纯版本号升级。
例如：
4.8.x
→ 4.9.x
→ 5.x

可能涉及：
GeoModel API
GeoRenderer
RenderLayer
AnimationController
DataTicket
RenderState
bone APIs
resource path
renderer lifecycle

因此 GeckoLib 升级建议单独完成。
不要一次同时做：
Minecraft 版本升级
Loader 切换
GeckoLib 4 → 5
PA → PAL
Power Runtime 重构

否则出现模型错位时很难判断是哪一层造成的。
# 18. 推荐的跨版本迁移顺序
如果以后从：
Forge 1.20.1
→ NeoForge 1.21.1

我建议按照这个顺序：
1. Form / Registry
2. 玩家持久化数据
3. 网络
4. Transform 生命周期
5. Power definition / assignment
6. Power runtime
7. 饰品
8. Mixin
9. GeckoLib Form rendering
10. 玩家动作系统
11. 多人同步
12. 完整 Form parity regression
不要一开始就追求：
整个模组能进游戏

更好的阶段目标是：
Form 能保存
↓
Form 能同步
↓
Form 能切换
↓
Power 能运行
↓
模型能显示
↓
动画能工作
↓
最后处理精细行为

这样定位 bug 会容易很多。
### 代码部分
# SSC 核心基础设施
SSC 原版并非完全自行实现所有底层系统，而是建立在多个库之上。跨 Loader 或跨大版本移植时，首先需要确定这些库在目标平台是否仍然可用；若不可用，则必须自行重实现其对应职责。
原版依赖 | SSC 中承担的职责 | Forge 1.20.1 对应实现
-- | -- | --
Apoli | Power、Action、Condition、资源、Power Runtime | FormPowerRegistry、FormPowerEvents、FormActivePowerService、各类 Service/Mixin
Calio | JSON/Data 类型解析、数据驱动基础 | Forge 自行解析 JSON / Registry
CCA | 玩家 Form、Skin、Mana、Minion 等组件数据 | Forge Capability
Pehkui | 玩家缩放、碰撞箱、眼高 | 保留 Pehkui
Player Animator / PAL | 玩家动作骨骼播放 | Forge 自实现 BedrockAnimationPlayer + 动画 runtime
GeckoLib | Form 模型和 Geo 渲染 | 保留 GeckoLib

# 1. Power：替代 Apoli / Calio
SSC 原版的 Power 系统主要建立在 Apoli/Calio 上。
原版的大致关系是：
JSON
↓
Calio 解析
↓
Apoli PowerType / Condition / Action
↓
Origin
↓
PowerHolderComponent
↓
玩家运行时 Power

Forge 版本不能直接依赖这套结构，因此需要把它拆成几个独立部分重新实现：
JSON Definition
↓
FormPowerRegistry
↓
Form → Power ID
↓
Power Runtime
↓
Event / Mixin / Service

# 1.1 Power 定义
Power Definition 只描述 Power 本身，不保存玩家状态。
例如：
public record FormPowerDefinition(
        ResourceLocation id,
        String type,
        JsonObject data
) {
}

注册表：
public final class FormPowerRegistry {

    private static Map<ResourceLocation, FormPowerDefinition> POWERS =
            Map.of();

    private static Map<ResourceLocation, List<ResourceLocation>> FORM_POWERS =
            Map.of();

    public static FormPowerDefinition get(ResourceLocation id) {
        return POWERS.get(id);
    }

    public static List<ResourceLocation> idsForForm(ResourceLocation formId) {
        return FORM_POWERS.getOrDefault(formId, List.of());
    }
}

这里对应的是原 Apoli 的：
PowerTypeRegistry
Origin → PowerType

但 Forge 不再创建 Apoli Power 对象，而是保存：
Power ID
Power Type
JSON Data

# 1.2 Calio 替代：自己解析 JSON
Calio 原本负责大量数据类型、SerializableData、Condition/Action 参数读取。
Forge 中可以直接将 JSON 解析成统一 Definition。
例如：
public final class PowerReloadListener
        extends SimpleJsonResourceReloadListener {

    public PowerReloadListener() {
        super(new Gson(), "powers");
    }

    @Override
    protected void apply(
            Map<ResourceLocation, JsonElement> json,
            ResourceManager manager,
            ProfilerFiller profiler
    ) {
        Map<ResourceLocation, FormPowerDefinition> loaded =
                new HashMap<>();

        json.forEach((id, element) -> {
            if (!element.isJsonObject()) {
                return;
            }

            JsonObject object = element.getAsJsonObject();

            String type = object.has("type")
                    ? object.get("type").getAsString()
                    : "";

            loaded.put(
                    id,
                    new FormPowerDefinition(id, type, object)
            );
        });

        FormPowerRegistry.replacePowers(loaded);
    }
}

重点不是完全复刻 Calio API，而是保留：
同一个 JSON
→ 同一个行为

# 1.3 Condition
Apoli 中很多 Power 会引用：
{
  "condition": {
    "type": "apoli:..."
  }
}

Forge 可以统一成一个接口：
@FunctionalInterface
public interface SscCondition {

    boolean test(
            ServerPlayer player,
            @Nullable Entity target,
            JsonObject data
    );
}

注册：
public final class SscConditions {

    private static final Map<ResourceLocation, SscCondition> REGISTRY =
            new HashMap<>();

    public static void register(
            ResourceLocation id,
            SscCondition condition
    ) {
        REGISTRY.put(id, condition);
    }

    public static boolean test(
            ResourceLocation id,
            ServerPlayer player,
            @Nullable Entity target,
            JsonObject data
    ) {
        SscCondition condition = REGISTRY.get(id);

        return condition != null
                && condition.test(player, target, data);
    }
}

例如：
register(
        id("sneaking"),
        (player, target, data) ->
                player.isShiftKeyDown()
);

这样可以替代一部分 Apoli Condition。
# 1.4 Action
Action 同样统一成：
@FunctionalInterface
public interface SscAction {

    void execute(
            ServerPlayer player,
            Entity target,
            JsonObject data
    );
}

例如：
register(
        id("set_on_fire"),
        (player, target, data) -> {
            int seconds = data.has("duration")
                    ? data.get("duration").getAsInt()
                    : 5;

            target.setSecondsOnFire(seconds);
        }
);

复杂 Action 不要全部塞在一个事件类里，而应拆成独立 handler。
# 1.5 Power Runtime
真正执行 Power 时，根据 type 分发。
例如：
public interface PowerRuntime {

    void tick(
            ServerPlayer player,
            FormPowerDefinition definition
    );
}

注册：
private static final Map<String, PowerRuntime> RUNTIMES =
        new HashMap<>();

public static void register(
        String type,
        PowerRuntime runtime
) {
    RUNTIMES.put(type, runtime);
}

服务器 Tick：
public static void tick(ServerPlayer player) {

    FormPowerRegistry.visitActive(
            player,
            definition -> {

                PowerRuntime runtime =
                        RUNTIMES.get(definition.type());

                if (runtime != null) {
                    runtime.tick(player, definition);
                }
            }
    );
}

这种 Power 适合：
resource
cooldown
periodic_action
apply_effect
damage_over_time
mana
toggle

# 1.6 不是所有 Power 都适合 Tick
这是自实现 Apoli 时最重要的一点。
例如：
modify_block_drop
always_sweeping
soul_speed
enhanced_falling_attack

如果全都写成：
PlayerTickEvent

通常会出现行为不等价。
正确做法是找到原版实际修改的位置。
例如掉落：
@Mixin(Block.class)
public abstract class BlockDropMixin {

    @Inject(
            method = "...",
            at = @At("...")
    )
    private static void ssc$modifyDrops(...) {

        if (!FormPowerRegistry.has(
                player,
                id("modify_block_drop")
        )) {
            return;
        }

        // 修改真正的掉落结果
    }
}

类似：
攻击逻辑 → Attack / CriticalHit hook
方块掉落 → Block drop hook
附魔判断 → EnchantmentHelper
移动阻力 → movement / stuck speed

所以：
Power Runtime 不等于“所有 Power 都每 tick 执行”。

# 1.7 玩家状态不能放进 Power Definition
错误：
public final class DashPower {
public final class DashPower {

    private int cooldown;
    private boolean active;
}

如果这个对象由 Registry 共享，那么所有玩家会共用状态。
正确：
private static final Map<UUID, Integer> COOLDOWNS =
        new HashMap<>();

或者放进 Capability：
PlayerFormData data = SscApi.currentForm(player).orElseThrow();

data.setPowerCooldown(id, ticks);

定义和状态必须分开：
FormPowerDefinition
= 全局定义

Player Power State
= 每玩家运行时

# 2. Form 切换后的 Power 刷新
原版 Fabric 换 Form 时会重新应用 Origin，Apoli 会自动重建 Power。
Forge 没有这一层，因此需要显式刷新。
当前思路：
public static void onFormChanged(ServerPlayer player) {

    FormActivePowerService.onFormChanged(player);

    BatAttachService.clear(player);

    PowerAnimationService.stop(player);

    player.refreshDimensions();

    FormPowerEvents.onFormChanged(player);

    MissingPowerEvents.onFormChanged(player);

    FormActivePowerService.synchronizeMana(player);

    InstinctService.synchronizeHud(player);

    ModNetwork.sendFormSync(player);
}

不要让不同入口自己各写一套：
自然成长
催化剂
命令
诅咒之月
Java API

都应该最终进入统一的：
FormManager.setForm()

再由这里刷新 Power。
3. Power 同步
服务器应该是权威来源。
不要让客户端单独根据 Form ID 猜：
List<ResourceLocation> powers =
        FormPowerRegistry.idsForForm(formId);

更稳妥的是由服务器同步当前分配结果：
public record SyncFormPacket(
        ResourceLocation formId,
        List<ResourceLocation> assignedPowerIds
) {
}

服务器：
List<ResourceLocation> ids =
        FormPowerRegistry.idsForForm(form.id());

send(
        new SyncFormPacket(
                form.id(),
                ids
        )
);

客户端：
FormPowerRegistry.applySyncedPowerIds(
        player,
        packet.formId(),
        packet.assignedPowerIds()
);

如果：
Form ID 没变
但 Power 集合变了

同样应该触发刷新：
if (formChanged || powerSetChanged) {
    FormPowerEvents.onFormChanged(player);
}

# 4. 动画：替代 PAL
高版本 SSC 使用 PlayerAnimationLib。
PAL 帮 SSC 做的核心事情可以概括为：
加载动画
↓
控制 PlayerModel 骨骼
↓
动画循环 / 次数 / 时间
↓
fade / easing
↓
动画优先级
↓
客户端播放

Forge 自实现时，不需要复制整个 PAL，只实现 SSC 实际使用到的部分。
当前结构：
AnimationProfile
↓
FormAnimationSystem
↓
BedrockAnimationPlayer

Power Animation 再额外经过：
PowerAnimationService
↓
PowerAnimationPacket
↓
PowerAnimationClientHandler

# 4.1 AnimationProfile
不要把资源路径散落在 renderer 里。
public record Clip(
        String resourceFile,
        String animationId,
        float speed,
        int fade,
        AnimationTransition transition
) {
}

例如：
AnimationProfile profile =
        AnimationProfile.builder()

                .animation(
                        "walk",
                        "form_feral_common_walk",
                        "animation.form.walk",
                        1.2F,
                        2
                )

                .animation(
                        "run",
                        "form_feral_common_run",
                        "animation.form.run",
                        2.3F,
                        2
                )

                .build();
# 4.2 读取 Bedrock 动画
核心是解析：
{
  "animations": {
    "animation.form.walk": {
      "animation_length": 1.0,
      "bones": {
        "rightArm": {
          "rotation": {}
        }
      }
    }
  }
}

读取：
JsonObject root =
        JsonParser.parseReader(reader)
                .getAsJsonObject();

JsonObject animation =
        root.getAsJsonObject("animations")
                .getAsJsonObject(animationId);

Bone：
BoneAnimation bone =
        new BoneAnimation(
                channel(json, "rotation"),
                channel(json, "position"),
                channel(json, "scale")
        );
# 4.3 关键帧采样
private static Vec3 sample(
        Channel channel,
        float time
) {
    if (channel.frames().isEmpty()) {
        return null;
    }

    if (channel.frames().size() == 1) {
        return channel.frames().get(0).value();
    }

    for (int i = 1; i < channel.frames().size(); i++) {

        Keyframe right = channel.frames().get(i);

        if (time <= right.time()) {

            Keyframe left =
                    channel.frames().get(i - 1);

            float span =
                    right.time() - left.time();

            float amount =
                    span <= 0
                            ? 1
                            : (time - left.time()) / span;

            return left.value().lerp(
                    right.value(),
                    applyEasing(
                            right.easing(),
                            amount
                    )
            );
        }
    }

    return channel.frames()
            .get(channel.frames().size() - 1)
            .value();
}

# 4.4 写入 PlayerModel
switch (boneName) {

    case "head" ->
            applyPart(
                    model.head,
                    rotation,
                    position,
                    Pivot.HEAD
            );

    case "torso" ->
            applyPart(
                    model.body,
                    rotation,
                    position,
                    Pivot.TORSO
            );

    case "rightArm" ->
            applyPart(
                    model.rightArm,
                    rotation,
                    position,
                    Pivot.RIGHT_ARM
            );

    case "leftArm" ->
            applyPart(
                    model.leftArm,
                    rotation,
                    position,
                    Pivot.LEFT_ARM
            );
}

Bedrock JSON 中 rotation 是角度：
part.xRot = rotation.x * DEG_TO_RAD;
part.yRot = rotation.y * DEG_TO_RAD;
part.zRot = rotation.z * DEG_TO_RAD;

# 5. PAL 的 body 不能当普通 torso
PAL 中：
torso

和：
body

不是同一个概念。
torso 是：
PlayerModel.body

而 body 是整个玩家 renderer 的 root transform。
因此需要单独返回：
public record BodyTransform(
        float x,
        float y,
        float z,
        float pitch,
        float yaw,
        float roll
) {
}

例如：
case "body" ->
        bodyTransform =
                bodyTransform(rotation, position);

不能把 body 直接写：
model.body.xRot = ...

否则 crawling、swimming、特殊 Form 的整体旋转会错误。
# 6. Fade / Easing
PAL 会处理动画之间的 transition。
Forge 可以自己保存：
public record AnimationTransition(
        Easing easing,
        boolean skipFade
) {
}

Blend：
public float blend(
        double elapsedTicks,
        int fadeTicks
) {
    if (skipFade || fadeTicks <= 0) {
        return 1;
    }

    float progress =
            (float) Math.max(
                    0,
                    Math.min(
                            1,
                            elapsedTicks / fadeTicks
                    )
            );

    return easing.apply(progress);
}

例如：
IN_OUT_SINE

return (float) (
        (1 - Math.cos(x * Math.PI)) / 2
);

# 7. 旋转必须走最短路径
错误：
Mth.lerp(
        amount,
        170,
        -170
);

这可能绕 340°。
正确：
public static float rotationDegrees(
        float from,
        float to,
        float amount
) {
    float delta =
            (to - from) % 360;

    if (delta > 180) {
        delta -= 360;
    } else if (delta < -180) {
        delta += 360;
    }

    return from + delta * amount;
}

JSON Bone 使用 degrees。
模型最终的：
xRot
yRot
zRot

使用 radians。
不要混。
# 8. Power Animation
服务端维护真正的播放状态：
private static final Map<UUID, Playback> PLAYBACKS =
        new HashMap<>();

private record Playback(
        ResourceLocation animationId,
        Mode mode,
        int remainingTicks
) {
}

模式：
public enum Mode {
    TIME,
    COUNT,
    LOOP,
    STOP
}

TIME
public static void playWithTime(
        ServerPlayer player,
        ResourceLocation animationId,
        int ticks
) {
    Playback playback =
            new Playback(
                    animationId,
                    Mode.TIME,
                    ticks
            );

    PLAYBACKS.put(
            player.getUUID(),
            playback
    );

    broadcast(player, playback);
}
服务器每 tick：
if (playback.mode() == Mode.TIME) {

    if (playback.remainingTicks() <= 1) {
        stop(player);
        return;
    }

    playback =
            playback.withRemainingTicks(
                    playback.remainingTicks() - 1
            );
}
COUNT
COUNT 不保存为 persistent state：
public static void playWithCount(
        ServerPlayer player,
        ResourceLocation animationId,
        int count
) {
    PLAYBACKS.remove(player.getUUID());

    ModNetwork.sendPowerAnimation(
            player,
            PowerAnimationPacket.start(
                    animationId,
                    Mode.COUNT,
                    count
            )
    );
}

客户端自行播放 N 次。
LOOP
public static void playLoop(
        ServerPlayer player,
        ResourceLocation animationId
) {
    Playback playback =
            new Playback(
                    animationId,
                    Mode.LOOP,
                    -1
            );

    PLAYBACKS.put(
            player.getUUID(),
            playback
    );

    broadcast(player, playback);
}

但客户端不要永久保存。
# 9. Heartbeat + Lease
public static final int HEARTBEAT_TICKS = 100;
public static final int LOOP_LEASE_TICKS = 120;

服务器：
if (player.tickCount
        % HEARTBEAT_TICKS == 0) {

    ModNetwork.sendPowerAnimation(
            player,
            packet(playback).asRefresh()
    );
}

LOOP 下发：
duration =
        LOOP_LEASE_TICKS;

客户端：
if (clock.expired(now)) {
    PLAYBACKS.remove(player.getId());
    return null;
}

这样即使 STOP 丢失，也不会永久卡动画。
# 10. 客户端时钟
public final class PlaybackClock {

    private final double startedAt;
    private double expiresAt;

    public PlaybackClock(
            double now,
            int duration
    ) {
        this.startedAt = now;
        renew(now, duration);
    }

    public void renew(
            double now,
            int duration
    ) {
        expiresAt =
                duration < 0
                        ? Double.POSITIVE_INFINITY
                        : now + duration;
    }

    public float seconds(
            double now,
            float speed
    ) {
        return (float) (
                (now - startedAt)
                * speed
                / 20.0
        );
    }
}

Heartbeat 只：
renew(...)

不能：
new PlaybackClock(...)

否则每 100 tick 动画都会重新开始。
# 11. Late Tracking
客户端第一次看到玩家：
if (REQUESTED.add(player)) {

    ModNetwork.CHANNEL.sendToServer(
            new RequestPowerAnimationPacket(
                    player.getId()
            )
    );
}

服务器：
PowerAnimationService.synchronizeTo(
        target,
        receiver
);

只恢复：
TIME
LOOP

不要恢复已经发出去的 COUNT。
# 12. 动画优先级
最终动画选择保持固定顺序：
Selection selection(Player player) {

    Selection transform =
            transformSelection(player);

    if (transform != null) {
        return transform;
    }

    ActiveAnimation power =
            PowerAnimationClientHandler.active(
                    player,
                    partialTick
            );

    if (power != null) {
        return power.selection();
    }

    return locomotionSelection(player);
}

即：
Transform
>
Power
>
Locomotion

不要让普通 walk/run 把 Power Animation 覆盖。
# 13. 装备模型必须复用同一份 Pose
不要让：
Form Body
Armor
Held Item
Hat

分别重新采样动画。
正确做法：
PlayerModelPose prepared =
        PlayerModelPose.capture(model);

之后：
prepared.apply(playerModel);
prepared.apply(armorModel);

这样：
手
盔甲
帽子
手持物

才能跟身体完全一致。
同时，如果 SSC 已经提供：
body root rotation

就应该阻止 vanilla 再叠：
swim rotation
crawl rotation

否则会发生双重旋转。