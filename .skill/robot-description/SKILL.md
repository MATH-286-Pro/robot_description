---
name: robot-description
description: 在 robot_description 仓库新增、重命名或整理机器人和夹爪模型时使用，涵盖 URDF、MJCF 的命名、夹爪 TCP 与轨迹复用、夹爪零位与开合方向、URDF 材质复用、质量与惯量检查、Isaac Lab 导入前检查和资源路径检查。
---

# 模型命名

- 使用小写蛇形命名。成对夹爪使用相同的品牌和型号前缀，手持数采端用 `_handheld`，机械臂执行端用 `_robot`。例如 `genrobot_das_finger_handheld` 和 `genrobot_das_finger_robot`，以及 `specialist_handheld` 和 `specialist_robot`。
- 在模型目录顶层放置同名的 .urdf、.xml 和预览 .png（如有）。URDF 的 robot name 与 MJCF 的 mujoco model 均使用目录名。保留专用变体 `umi_gripper_mjcf.urdf`，其内部名称仍为 `umi_gripper`。
- 改名时更新本地路径引用和 list.md 的本地名称，保留上游网址中的原始路径。保持 link、joint 和 mesh 标识不变。
- 用相机挂载 link 的坐标系原点表示相机位置。第一视角相机使用 `ego_camera_tracking_link`，左腕相机使用 `l_wrist_camera_tracking_link`，右腕相机使用 `r_wrist_camera_tracking_link`。导入 Isaac Lab 等环境后，检查对应的挂载坐标系仍可按名称定位，供后续挂载相机。

# 夹爪 TCP 与轨迹复用

- 每份夹爪 URDF 中的每个夹爪都必须有唯一的 TCP 坐标系，包括手持端、执行端、集成在机械臂上的夹爪及各模型变体。单夹爪使用 `tcp_tracking_link`，需要区分左右时使用 `l_tcp_tracking_link` 和 `r_tcp_tracking_link`。前缀表示整只夹爪的侧别。
- 用 fixed joint 将 TCP 直接连接到该夹爪的刚性基座。把基座到 TCP 的固定变换写入 joint 的 origin，长度用 m，角度用 rad。TCP 相对基座不随开度变化。遥操握持点、相机和法兰各自保留独立坐标系。
- 在 q = 0 的闭合姿态下，将 TCP 原点放在两指尖接触区最前缘的中点。平行夹爪取接触面的前边缘中心，转动夹爪取两指尖首次接触的位置。用闭合几何核对偏移，同系列变体共用基准。局部 +X 从基座指向指尖，+Y 沿张开方向指向左指，+Z 按右手系确定。左右夹爪使用相同的局部轴向约定。
- 跨夹爪复用同一参考系下的 TCP 位姿轨迹。用目标夹爪的固定变换计算基座目标 `tf_world_base = tf_world_tcp @ inverse(tf_base_tcp)`。抓取开度另存为两指间距（m），按目标夹爪的机构和行程换算为关节量。
- 检查每个 TCP 的名称、父节点、固定关系和轴向，按下文辅助 link 规则设置惯量。导出 MJCF 时保留同名同位姿的参考系。导入后验证能按名称定位，开合时基座到 TCP 的变换恒定，并用同一组目标位姿核对不同夹爪的 TCP 位置和朝向。

# 夹爪零位与方向

- 夹爪开度关节用 q = 0 表示空载完全闭合，正值越大，指间距越大。转动关节用 rad，移动关节用 m。区分每指关节量、两指间距和遥操扳机输入。
- 用指垫刚好接触或机构闭合止挡确定零位。把闭合姿态写入 URDF 的 joint origin 和 MJCF 的 body 初始位姿，按张开方向设置关节轴。保留最大张开姿态，重算关节限位和驱动范围。
- 对称双指使用相反的物理开合方向，两指关节量相等且非负。URDF 从动指的 mimic 设为 multiplier=1、offset=0，配套 MJCF 用同号等值约束。同步 URDF mimic、MJCF equality、控制器与复位值，检查单手、双手和网格变体。
- 在零位、中间开度和最大开度检查指垫间距、联动和碰撞，确认零位无穿透、开度单调增大、两种模型几何一致。

# URDF 材质

在 robot 根节点下、第一个 link 前集中声明所有颜色和纹理。材质名用有含义的小写蛇形名称。visual 只按名称引用已有定义。

```xml
<material name="dark_gray">
  <color rgba="0.1 0.1 0.1 1"/>
</material>
```

对应 visual 内使用 `<material name="dark_gray"/>`。

- 在同一文件中合并 RGBA 数值完全相同的纯色，保留原始精度和透明度。不要合并近似色。遇到同名不同色时分别命名。
- 纹理材质保留贴图路径和原有颜色。合并时同时检查纹理和 RGBA，左右 ArUco 贴图分别保留。原本无材质的 visual 保持不变。
- 修改前后逐个比较 visual 解析后的 RGBA 和纹理，确认每个引用都能唯一解析、网格和纹理文件存在。保持几何、关节、惯量、碰撞和其他非材质数据不变。

# URDF 质量与惯量

为避免 Isaac Lab 导入时依赖自动推断的物理参数，逐个检查所有 URDF 变体中的有效 link，包括根节点、固定关节子节点、相机、标记和末端参考坐标系。忽略 XML 注释中的示例。

- 每个 link 显式定义一个 inertial，包含一个 mass 和一个 inertia。质量以 kg 计，必须有限且大于零。单独报告缺失、零值和异常小的质量。
- 以 kg·m² 为单位检查 ixx、iyy、izz、ixy、ixz、iyz 六个有限值。构造对称惯量矩阵，要求三个主惯量均为正，最大主惯量不超过另外两个之和（允许浮点舍入误差）。非对角项可以为零，全零矩阵不合格。
- 对仅表示坐标系、没有独立实体质量的辅助 link，显式设置小正质量和非零正定惯量。仓库已有占位示例为质量 0.001 kg、三个对角项各 1e-9 kg·m²、非对角项为零。根据模型尺度和累计附加质量选择数值，避免重复计入实体质量。实体部件使用实测、CAD 或有依据的估算参数。
- 检查时按文件和 link 列出异常、现值及建议。修复时核对总质量变化、原有质心和关节关系；若能运行 Isaac Lab，检查导入后的刚体质量、惯量和固定关节合并结果。明确区分静态检查和实际导入结果。
