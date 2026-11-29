# 更新日志

## [0.8.2] - 2026-11-29

修复在自定义 `m-popup` 内直接组合选择面板时，首次打开滚轮停在首项的问题。

### 修复

- **m-picker / m-date-picker / m-time-picker / m-lunar-picker**：滚轮列新增弹层可见性上下文（`m-popup` 打开时按当前值自动重新定位），并把定位校验从单次重发改为按间隔重试（布局未完成 / 容器隐藏时不会耗尽），不再需要宿主在 `@open` 中手动调用 `resetSelection()` + `reposition()`（[#35](https://github.com/MengXi-Studio/unix-ui/issues/35)）

## [0.8.1] - 2026-11-27

修复 `m-status-bar` 在微信小程序端无法自动占位的问题，并补上背景能力。

### 修复

- **m-status-bar 跨端高度与背景能力**：系统状态栏高度改为在 `#ifndef WEB` 下读取 `uni.getWindowInfo().statusBarHeight`，微信小程序等平台不再恒为 0（此前仅 `#ifdef APP`，小程序自定义导航无法占位）；新增默认插槽（内容绝对铺满状态栏区域、不参与高度计算）与 `background` prop，状态栏与业务头部可共享同一背景（[#33](https://github.com/MengXi-Studio/unix-ui/issues/33)）

## [0.8.0] - 2026-11-23

新增手风琴、滑动条、签名、步进器、开关与文件上传组件。

### 新增

- **m-accordion 手风琴容器**：`v-model:value` 绑定展开标识数组（`multiple=false` 时最多一项）；`multiple` 多开、`disabled` 全局禁用、`hide-border` 隐藏分隔线、`inset` 圆角卡片、`duration` 展开收起高度过渡（0 直接显隐）、`lazy-render` 首次展开才渲染；未传 `value` 时容器自持状态（受控 / 非受控双支持）；expose `open()` / `close()` / `toggle()` / `closeAll()`（详见 [Accordion](/components/accordion)）
- **m-accordion-item 手风琴面板**：`title` / `extra` / `name`（缺省以注册序兜底）/ `disabled`（与容器取或）；头部点击恒派发 `click`；`title` / `extra` / `arrow`（作用域参数 `visible`）插槽；组内末项自动隐藏分隔线（详见 [Accordion](/components/accordion)）
- 新增 `$m-accordion-*` 主题变量段（底色 / 分隔线 / 头部与内容内边距 / 标题与扩展文本 / 箭头 / 禁用透明度 / 圆角卡片等 17 项）
- **m-signature 签名**：Canvas 手写签名，`pen-color` / `line-width` / `history-size` / `background-color`；`full-screen` + `v-model:visible` 全屏签名（取消派发 `cancel`）；`tips` 插槽与 `start` / `signing` / `end` / `submit` / `clear` / `cancel` 事件；expose `resize()` / `clear()` / `undo()` / `submit()`（详见 [Signature](/components/signature)）
- 新增 `$m-signature-*` 主题变量段（19 项）
- **m-slider 滑动条**：`v-model:value`（number / number[]），`range` 双滑块、`vertical` / `reverse`、`min` / `max` / `step`；`show-value` 值气泡与 `show-scale` 刻度（位置四向可调）；`bar-height` / `button-size` / `active-color` / `inactive-color` 定制；`button` / `left-button` / `right-button` 作用域插槽；派发 `change` / `drag-start` / `drag-end`（详见 [Slider](/components/slider)）
- 新增 `$m-slider-*` 主题变量段（19 项）
- **m-stepper 步进器**：`v-model:value`（number \| null），`min` / `max` / `step` / `decimal-length` / `integer`；`allow-empty` + `value-on-clear`、`auto-fixed`；`disable-plus` / `disable-minus` / `disable-input`、`show-*`；长按连续增减（`press-time` / `interval`）；`before-change` 支持同步或 Promise；`theme="round"` 与 `variant` / `size`（详见 [Stepper](/components/stepper)）
- 新增 `$m-stepper-*` 主题变量段（20 项）
- **m-switch 开关**：`v-model:value`（boolean / string / number），`checked-value` / `unchecked-value`；`active-color` / `inactive-color` / `size`；`disabled` / `readonly` / `loading`；`before-update` 异步切换（自动 loading + `update:loading`）；`checked-text` / `unchecked-text` 与同名插槽；`node` / `background` 插槽（详见 [Switch](/components/switch)）
- 新增 `$m-switch-*` 主题变量段（11 项）
- **m-uploader 文件上传**：选择区 + 预览格列表，`v-model:value` 绑定图片 / 视频对象数组；`media-type` / `multiple` / `max-count` / `max-size` + `oversize`、`accept`（仅 Web）、`capture`；`upload-url` 非空时内置 `uni.uploadFile` 并回填状态与进度，为空只派发 `after-read`；`setItemStatus()` 回写状态；失败项点击重传；`sortable` 长按拖拽排序；`before-choose` / `before-read` / `before-delete` 支持同步或 Promise；expose `choose()` / `clear()` / `abort()` / `reupload()` / `setItemStatus()`；`default` / `preview-cover` / `preview-delete` 插槽（详见 [Uploader](/components/uploader)）
- 新增 `$m-uploader-*` 主题变量段（20 项）

## [0.7.4] - 2026-11-22

修复微信小程序（VDOM 模式）下弹层未传具名插槽时默认工具栏被静态插槽吞掉、无法确认选择的问题。

### 修复

- **弹层与面板（picker / date-picker / time-picker / lunar-picker / date-range-picker / time-range-picker / calendar / cascader / number-keyboard / password-input / select 的弹层与面板两侧）**：小程序编译会把弹层模板里的具名插槽**静态声明**到面板标签的 `u-s` 属性上（一个包含 `toolbar` 等插槽名的数组），面板侧 `useSlots()` 的对应 key 恒为布尔 `true`，`v-if` 默认内容分支永不渲染，顶部取消 / 标题 / 确认工具栏空白且无法提交。`<template v-if>` 只能控制插槽内容、无法阻止插槽注册，因此不再由面板自行探测：弹层按自己页面级的真实探测结果拼出「已传插槽名」字符串，经内部 prop `slot-presence` 下发给面板，面板统一走新增的 `slotActive`（有标记按标记、无标记回退原探测）；链式组合（弹层 → 日期 / 时间 / 农历面板 → `m-picker`、弹层 → `m-calendar` → `m-calendar-panel`）逐级原样下发。`slot-presence` 为内部使用，业务侧无需设置（[#29](https://github.com/MengXi-Studio/unix-ui/issues/29)）
- **utils/slot.uts**：移除 0.7.3 中仅属推测的「渲染函数视为已传入」分支——多轮运行取证只观察到布尔 / `undefined` / 数组三种形态，保留该分支会把假存在的插槽判为已传入

## [0.7.3] - 2026-11-22

修复 VDOM 模式（uni-app x + 微信小程序）下具名插槽被误判为未传入、调用方内容被整块丢弃的问题（0.7.2 回归）。

### 修复

- **所有经 `slotHasContent` 守卫的具名插槽**（`m-tabs` 的 `nav-left` / `nav-right`，picker-popup 系列的 `toolbar` / `title` / `confirm` / `cancel` / `footer` / `columns-top` / `columns-bottom` / `option`，以及 `m-calendar`、`m-cascader`、`m-search`、`m-checkbox` 等，共 30 个组件文件、121 处判定）：uni-app x VDOM 模式下微信小程序的具名插槽值是布尔 `true`（已传）或 key 不存在（未传），并非节点数组；原实现只按「数组长度 > 0」判定，布尔值取不到 `length` → 判为未传入，插槽内容被模板 `v-if` 整块隐藏。`slotHasContent` 的小程序分支改为按值形态分流——渲染函数视为已传入、布尔直接返回其值，其余仍按数组长度判定，0.7.2「空数组视为未传」的修复不受影响（[#27](https://github.com/MengXi-Studio/unix-ui/issues/27)）

## [0.7.2] - 2026-11-21

修复微信小程序端 picker-popup 系列未传插槽时默认工具栏被空插槽覆盖、弹层首次打开滚轮不定位到传入值、默认插槽判定失效导致的选中态与文案丢失，并将复选框默认形状调整为方形。

### 修复

- **m-picker-popup / m-date-picker-popup / m-time-picker-popup / m-lunar-picker-popup**：微信小程序端未传具名插槽时 `$slots.x` 为空数组而非 null，原判断 `$slots.x != null` 恒真，弹层仍把空插槽转发给面板，面板 `<slot>` 的默认内容（取消 / 标题 / 确认工具栏）不再渲染，导致顶部工具栏空白、无法确认提交；新增 `utils/slot.uts` 的 `slotHasContent` 统一跨端判定插槽是否实际传入，弹层的条件转发与面板的默认内容均改用显式 `v-if / v-else` 渲染（[#24](https://github.com/MengXi-Studio/unix-ui/issues/24)）
- **m-date-range-picker / m-time-range-picker**：同根因的两段标题（开始 / 结束）与底部取消 / 确认按钮改为显式分支渲染
- **m-calendar / m-cascader / m-number-keyboard**：同根因的日历确认按钮与文案、级联标题、数字键盘额外键文字改为显式分支渲染
- **Android 编译**：修复云打包 Kotlin 编译失败——插槽判定原先直接写在模板里（`v-if="slotHasContent($slots['toolbar'])"`），Android 模板编译器会把「导入函数 + `$slots` 入参」生成成 `.invoke` 形式并报 `Unresolved reference 'invoke'`；24 个组件改为在脚本层用计算属性求值，模板只引用布尔值。同时修复 `m-date-picker-column` 中后声明函数被先声明函数调用的问题（Android 端 setup 函数按声明顺序编译为局部函数）
- **m-checkbox / m-checkbox-group / m-checkbox-input / m-checkbox-popup**：`shape` 默认值由 `round` 改为 `square`（圆角方框），需要圆形请显式传 `shape="round"`；同时修复微信小程序端勾选图标为黑色的问题——选中态白勾原用 `custom-class` 着色，小程序端自定义组件样式隔离导致父组件样式无法命中 `m-icon` 内部节点，现改为在图标容器上设置 `color / font-size` 靠继承下发
- **m-checkbox / m-loading / m-toast / m-badge / m-radio / m-number-keyboard-popup**：微信小程序端默认插槽（写在组件标签之间的匿名子节点）不进入 `$slots.default` 数组，原先按数组长度判定的 `slotHasContent` 恒为 `false`，`<slot>` 的 fallback 永不渲染——复选框选中态缺少白勾与 `indeterminate` 横杠、加载 / 轻提示文案缺失、徽标包裹的子元素被丢弃、独立单复选标签缺失、数字键盘弹层内容区缺失。默认插槽改用 `slots['default'] != null` 判定，`slotHasContent` 保留给具名插槽并补充口径说明
- **m-date-picker-popup / m-time-picker-popup**：微信小程序端首次打开（及复开）弹层时滚轮停在首项（`1900-01-01` / `00:00`），不定位到传入的 `value`，点确认还会把首项回写。滚轮列原先把内部镜像位置提前写成目标值，而弹层首帧挂载时滚动视口高度为 0、`scroll-top` 被忽略且不产生 `@scroll`，镜像与真实位置脱节后再次定位被「已到位」判断跳过；现改为镜像只由 `@scroll` 回灌真实位置，同值强制定位的偏移归位改用定时器（小程序端相邻两次 setData 会合帧），布局可用后再补一次校验重发，并在弹层 `open` 时经新增的 `reposition()` 重新对齐（[#25](https://github.com/MengXi-Studio/unix-ui/issues/25)）

## [0.7.1] - 2026-11-19

修复微信小程序端图标字体加载失败。

### 修复

- **m-icon**：微信小程序端 `uni.loadFontFace` 的 `source` 缺少 `url("data:font/ttf;base64,...")` 包装，微信将裸 base64 当作 URL 解析并报 `createDownloadTask:fail invalid url`，导致所有图标回退默认字形；已按 CSS 资源地址格式拼接，并新增模块级加载标记（`global: true` 全局生效只需一次），避免每个图标实例重复调用与重复报错（[#22](https://github.com/MengXi-Studio/unix-ui/issues/22)）

## [0.7.0] - 2026-11-17

新增数字键盘面板与弹层，补齐验证码、支付密码、金额、身份证号等输入场景。

### 新增

- **m-number-keyboard 数字键盘面板**：1-9 + 0 + 删除键的纯按键区，不持有输入值，只派发 `input(key)` / `delete` / `close`；`type` 支持 `number` / `digit` / `idcard` / `random`（挂载与 `type` 切换时重排，也可调用 `shuffle()` 手动重排）；无额外键时 `0` 加宽占两格填满末行，`digit` / `idcard` 或自定义 `extra-keys` 时额外键位于末行左侧（digit 默认 `.`、idcard 默认 `X`）；`theme="custom"` 用右侧栏替代末行删除键，删除键与关闭键上下平分高度；`show-delete-key` / `delete-button-text` / `close-button-text` 控制动作键；`disabled-key` 回调返回 true 的键灰显且不派发事件；`extra-key` 插槽自定义额外键；expose `shuffle()`（详见 [NumberKeyboard](/components/number-keyboard)）
- **m-number-keyboard-popup 数字键盘弹出框**：`m-popup` + 面板组合，默认插槽位于键盘上方承载验证码格 / 金额展示（未传插槽时不渲染内容区）；`title` / `show-toolbar` / `show-cancel` / `show-confirm` / `cancel-button-text` / `confirm-button-text` 控制工具条（标题 16px / 600、按钮 14px），取消 / 完成派发后自动关闭；`transparent` 去掉黑色蒙层、`show-shadow` 用顶部投影条分隔页面；面板 `close` 在弹层拆为 `close-key`，`close` 仅表示弹层生命周期；`type="random"` 每次打开重新打乱；`shuffle()` 经实例转发（详见 [NumberKeyboardPopup](/components/number-keyboard-popup)）
- 新增 `$m-number-keyboard-*` 主题变量段（键高 / 圆角 / 底色 / 按压态 / 工具条 / 投影条等 20 项）
- **m-password-input 密码输入格子**：纯展示不持值，两种视觉风格 `bordered`（圆角方框）/ `underlined`（仅底部 1px 底线）；`mask` 隐藏为圆点、`plain-text` 明文显示；`gap` 格子间距（px number 类型）；`focused` 驱动当前位闪烁光标（setInterval 半周期切换响应式 class，全平台一致）与高亮边框；`disabled` 灰显不派发 `focus`、`readonly` 只读；`info` / `error-info` 下方提示文字（error 优先）（详见 [PasswordInput](/components/password-input)）
- **m-password-input-popup 密码输入弹出框**：`m-popup` + 格子 + `m-number-keyboard` 一体化组合；`v-model:value` 双向绑定，输入自动收敛 `maxlength=length`；弹层打开自动 `focused` 显示光标、`keyboard-type="random"` 每次打开重新打乱；内置 `disabledKey` 填满后数字键自动禁用；透传格子全部 props + 弹层主题工具条 + 透明投影等（详见 [PasswordInputPopup](/components/password-input-popup)）
- 新增 `$m-password-input-*` 主题变量段（高度 / gap / 圆角 / 边框 / 底线 / 圆点 / 光标 / 提示文字等 20 项）
- **m-rate 评分**：单颗星由「未选字形 + 宽度百分比裁切层」叠成，`allow-half` 裁切 50% 实现半星；`v-model:value` 绑定 `number`（0 = 未评分），交互分值吸附 0.5 网格；`readonly` + `allow-half` 按小数位裁切，可展示 3.3 这类任意小数；`icon` / `void-icon` 接 m-icon 字形名（默认 `star` / `star-o`）并提供同名插槽（作用域 `{ index, active }`）；`count` / `size` / `gap` / `color` / `void-color` / `disabled-color` 定制视觉；`clearable` 再次点击当前分值清零；`touchable` 默认开启，按住横向拖动连续选分（Web 桌面 click 与触摸共用同一套坐标换算）；`disabled` 灰显、`readonly` 视觉正常，均不响应交互但照常派发 `click`；MP 端 `v-for` 内不声明同名插槽，回退内置字形（详见 [Rate](/components/rate)）
- 新增 `$m-rate-*` 主题变量段（图标尺寸 / 间距 / 选中色 / 未选色 / 禁用色 5 项）
- **m-search 搜索**：组合 `m-input`（inlaid 形态）承载输入 / 清空 / 聚焦 / 只读禁用 / 格式化，自身负责搜索框外观与附加区域；`v-model:value` 绑定输入值，`change` 值变即派发；`shape`（round）+ `background` / `input-background` 定制外观；`label` / `left-icon`（默认 search）/ `right-icon` + 同名插槽承载框内元素；`show-action` + `action-text` + `action-type`（cancel / search）统一右侧按钮语义，`action` 插槽自定义后不再自动派发；键盘确认键派发 `search`；`error` / `error-message` 渲染红框与提示行；`left` / `action` 外部插槽；`focus()` / `blur()` 实例方法（详见 [Search](/components/search)）
- **m-input 增强**（纯新增，默认行为不变）：新增 `confirm` 事件（键盘确认键回传当前值）与 `input-align` 属性（`left` / `center` / `right` 输入文字对齐）
- 新增 `$m-search-*` 主题变量段（内边距 / 外部与输入区背景 / 高度 / 圆角 / 左侧文本 / 图标 / 右侧按钮 / 错误提示等 20 项）
- **m-segmented 分段控制器**：`options` + `fieldNames` 驱动的等分单选，`v-model:value` 受控；`size`（三档）/ `shape`（胶囊）/ `direction`（纵向）全量支持；选中滑块按等分百分比定位，切换时走 `UniElement.animate` 平移（小程序端直接落位），`duration` 可关闭；`item` 作用域插槽（`{ option, index, active, disabled }`）支持图标 + 文本 / 仅图标等自定义内容；`ellipsis` 默认单行省略；组件级 `disabled` / 选项级 `disabled` / `readonly` 三态语义明确；同值点击不派发事件（详见 [Segmented](/components/segmented)）
- 新增 `$m-segmented-*` 主题变量段（内边距 / 背景 / 圆角 / 滑块 / 三档高度与字号与内边距 / 三态文字色等 20 项）
- **m-select 列表选择**：`options` 驱动单选（`children` 为分组标题），`v-model:value` 受控；本地 / 远程筛选、整体与单项禁用、空态、勾选选中态、`option` 作用域插槽、`bottom` 插槽、`scrollTop()` 回顶（详见 [Select](/components/select)）
- **m-select-popup 列表选择弹层**：`m-popup` + `m-select` 组合，`title` 标题、`v-model:show`、`confirm-on-select` 选中后自动关闭（详见 [SelectPopup](/components/select-popup)）
- **m-select-input 列表选择输入框**：只读触发器 + 弹层，标签按 `options` → `map-label` → 值字符串解析，自绘清除按钮，支持只读 / 禁用与受控显隐（详见 [SelectInput](/components/select-input)）
- 新增 `$m-select-*` 主题变量段（面板 / 筛选 / 标题 / 选项 / 勾选 / 分组 / 空态 / 输入框清除等 24 项）
- **Select 三件套支持多选**：`multiple` / `multiple-limit` / `show-toolbar`；多选时 `value` 为数组，点击已选项取消，达上限后其余项不可选；多选弹层选中不自动关闭；输入框新增 `max-labels` 标签折叠（详见 [Select](/components/select)）
- 新增 `$m-select-toolbar-*` 主题变量段（内边距 / 字号 / 文字色 / 清空色 4 项）

### 修复

- **微信小程序端打开 `m-color-picker-popup` 抛 `reading 'proxy'`**（issue #20）：`m-color-picker` 的 `measureNode` 在调用时取 `getCurrentInstance()`，经父组件 `$callMethod('refresh')` 调用时已脱离 setup 上下文而返回 null。改为 setup 期一次性捕获实例（`#ifdef MP`），与 `m-fab` / `m-tabs` 写法一致；`m-rate` 的同类调用时取值一并修正
- **m-checkbox 未选中态误渲染为实色勾**：未选与选中渲染同一个 `m-icon` 'success' 字形，m-icon 字体修复后勾形显形暴露。未选态改为标准描边空框（`round` 圆环 / `square` 圆角方框），选中态实心填充（`$m-checkbox-icon-color` / `checked-color`）+ 白勾，indeterminate 实心底 + 白横杠；新增 `$m-checkbox-box-border-color` / `$m-checkbox-box-border-width` / `$m-checkbox-box-radius` / `$m-checkbox-check-icon-size` 主题变量
- **m-input `inlaid` 嵌入 m-cell 时值区宽度不拉伸、点击区缺失**：0.6.0 的控件层 `min-height` 只解决了高度塌陷，inlaid 根节点未参与 flex 拉伸，标题与输入框之间的值区空隙点击无反应。inlaid 根节点新增 `flex-grow: 1`（`flex-basis` 保持 auto，column 容器高度不塌陷、cell 内兄弟节点不被挤压），body / 控件随之填满 value 区；演示页移除用户侧补偿的 `custom-style="flex: 1"`（组件层已内建）
- **Android 云打包 Kotlin 编译错误第二轮**（rate / search / segmented / select / select-input / select-popup 演示页与 5 个组件，Web 端行为不变）：UTS 函数声明有提升但生成 Kotlin 后失效，被其他函数调用的函数调整声明顺序（`m-select` / `m-select-input` / `m-password-input`）；`m-select-input` / `m-select-popup` 的值透传函数形参展开为具体联合类型并改为内联事件绑定（type alias 与数组联合的组合会让 codegen 静默丢弃函数）；watch 单表达式 source 补显式返回类型注解；`m-number-keyboard-popup` 的 `$slots.default` 改索引访问（`default` 为 Kotlin 保留字）；演示页事件日志形参放宽为 `any | null`、插槽作用域变量经页面函数内部 cast

## [0.6.0] - 2026-11-15

新增日期、日期范围、时间、时间范围、通用选择器与农历选择等系列组件，并完成日期 / 时间面板向 `m-picker` 的内部迁移（对外契约不变）。

### 新增

**日期选择**

- **m-date-picker 日期选择面板**：年 / 月 / 日三列滚轮，滚动停止后吸附到最近选项并派发 `change(date, columnIndex)`；`columns-type` 支持 `year` / `month` / `day` 任意顺序组合（未包含的分量按 1 月 1 日归一）；`min-date` / `max-date` 默认前后十年，年界决定月界、已选年月决定日界，越界自动收敛；`filter(type, options, values)` 过滤选项、`formatter(type, option)` 改写文案；`option-height` / `visible-option-num` 调整滚轮，`swipe-duration` 为滚动停止判定时长，`readonly` 滚轮回弹、`loading` 覆盖阻断；顶部栏 `show-toolbar` / `title` / `confirm-button-text` / `cancel-button-text` 与 `toolbar` / `title` / `confirm` / `cancel` / `option` / `columns-top` / `columns-bottom` 插槽（`option` 仅 Web 生效，App / 小程序端回退内置文本）；expose `confirm` / `resetSelection` / `getSelectedDate`；`v-model:value` 绑定 `Date`（详见 [DatePicker](/components/date-picker)）
- **m-date-picker-popup 日期选择弹出框**：`m-popup` + `m-date-picker` 组合，`v-model:show` 受控显隐，确认 / 取消后自动关闭并回写 `update:show`；透传方位 / 圆角 / 遮罩关闭 / 安全区 / 层级 / 动画时长，`reset-on-open` 控制复开时是否复位为 `value`；弹层生命周期与插槽逐项转发（详见 [DatePickerPopup](/components/date-picker-popup)）
- **m-date-picker-input 日期输入框**：`m-input` 只读触发器 + 弹层，点击整区打开、确认后经 `v-model:value` 回写；展示格式随 `columns-type` 派生（`YYYY` / `YYYY-MM` / `YYYY-MM-DD` / `MM-DD`）；自绘清空按钮回写 `null` 并派发 `clear`，`disabled` / `clearable` / `border` / `inlaid` 可配（详见 [DatePickerInput](/components/date-picker-input)）
- 新增 `$m-date-picker-option-*`（选项文本）与 `$m-date-picker-input-*`（触发层 / 清空按钮）主题变量段

**日期范围**

- **m-date-range-picker 日期范围面板**：开始 / 结束两段标题（`tabs` 可自定义）复用同一套日期滚轮，两端值分别维护；确认时若起点晚于终点自动交换为升序，`change` 实时派发两端快照与当前编辑端下标；`columns-type` / `min-date` / `max-date` / `filter` / `formatter` 沿用日期选择契约；`header`（快捷选项）/ `title`（整体替换两段标题，作用域 `tabs` / `activeIndex`）/ `footer` / `confirm` / `cancel` 插槽；expose `confirm` / `resetSelection` / `getSelectedValue`；首版仅年 / 月 / 日粒度（详见 [DateRangePicker](/components/date-range-picker)）
- **m-date-range-picker-popup 日期范围弹出框**：`m-popup` + 范围面板组合，`v-model:show` / `v-model:value` 受控，确认 / 取消后自动关闭；透传方位 / 圆角 / 遮罩关闭 / 安全区 / 层级 / 动画时长，`reset-on-open` 控制复开复位（详见 [DateRangePickerPopup](/components/date-range-picker-popup)）
- **m-date-range-picker-input 日期范围输入框**：`m-input` 只读触发器 + 范围弹层，点击整区打开；`outlet-format` 自定义「起 - 止」展示格式（缺省按列组合派生 `YYYY-MM-DD`）；自绘清空按钮回写 `null` 并派发 `clear`，`disabled` / `clearable` / `border` / `inlaid` 可配（详见 [DateRangePickerInput](/components/date-range-picker-input)）
- 新增 `$m-date-range-picker-*`（背景、两段标题、激活下划线、底部按钮区）与 `$m-date-range-picker-input-*`（触发层 / 清空按钮）主题变量段

**时间选择**

- 新增 `$m-time-picker-input-*` / `$m-time-range-picker-*` / `$m-time-range-picker-input-*` 主题变量段（时间面板视觉复用 `$m-picker-*`）
- **m-time-picker 时间选择面板**：时 / 分 / 秒滚轮列（`columns-type` 任意组合，默认时-分），值按 24 小时制输出 `'HH:mm'` / `'HH:mm:ss'`；`minute-step` / `second-step` 步长，`min-time` / `max-time` 同日收敛（单端配置自动补齐，跨天视为不约束），`hour-cycle` 24 / 12（12 制自动附加「上午 / 下午」列）；`toolbar` / `title` / `confirm` / `cancel` / `option` 插槽；expose `confirm` / `resetSelection` / `getSelectedValue`（详见 [TimePicker](/components/time-picker)）
- **m-time-picker-popup 时间弹出框**：`m-popup` + 时间面板组合，确认 / 取消后自动关闭；透传方位 / 圆角 / 遮罩关闭 / 安全区 / 层级 / 动画时长（详见 [TimePickerPopup](/components/time-picker-popup)）
- **m-time-picker-input 时间输入框**：`m-input` 只读触发器 + 时间弹层，确认后回填 `HH:mm`（含秒为 `HH:mm:ss`）；自绘清空按钮回写 `null` 并派发 `clear`（详见 [TimePickerInput](/components/time-picker-input)）
- **m-time-range-picker 时间范围面板**：开始 / 结束两段标题复用一个时间滚轮，两端字符串各自维护；确认时自动交换为升序；两端共用列组合 / 步长 / 区间 / 制式；`header` / `title` / `footer` / `confirm` / `cancel` 插槽（详见 [TimeRangePicker](/components/time-range-picker)）
- **m-time-range-picker-popup 时间范围弹出框**：`m-popup` + 时间范围面板组合，确认 / 取消后自动关闭（详见 [TimeRangePickerPopup](/components/time-range-picker-popup)）
- **m-time-range-picker-input 时间范围输入框**：`m-input` 只读触发器 + 范围弹层，确认后以「起 - 止」回填，支持清空与禁用（详见 [TimeRangePickerInput](/components/time-range-picker-input)）

**通用选择器**

- 新增 `$m-picker-*` / `$m-picker-input-*` / `$m-picker-view-*` 主题变量段
- **m-picker 通用选择器**：`columns` 一维 / 二维自动识别（单列 / 多列），选项 `{ label, value, children?, disabled? }`；一维含 `children` 走级联；值单列标量、多列 / 级联数组，事件回传 `(value, selectedOptions, indexes)`；禁用项灰显 / 吸附跳过 / 点击不选中；`toolbar` / `title` / `cancel` / `confirm` / `option` / `columns-top` / `columns-bottom` 插槽（详见 [Picker](/components/picker)）
- **m-picker-popup 选择器弹出框**：`m-popup` + 通用选择器面板组合，确认 / 取消后自动关闭（详见 [PickerPopup](/components/picker-popup)）
- **m-picker-input 选择器输入框**：`m-input` 只读触发器 + 弹层，展示各列 label 以「 / 」连接，支持清空与禁用（详见 [PickerInput](/components/picker-input)）
- **m-picker-view / m-picker-view-column 选择器纯视图**：索引受控（`number[]`）、无工具栏、不展开级联，`option` 插槽自定义选项内容（详见 [PickerView](/components/picker-view)）
- `m-date-picker-column` 新增可选 `disabledOptions`：禁用项灰显、点击忽略、吸附跳过（日期 / 时间选择不传即行为不变）

**农历选择**

- **m-lunar-picker 农历选择面板**：农历年 / 月（含闰月）/ 日三列滚轮，`columns-type` 支持任意组合；月列按 `getLunarMonthSequence` 生成（闰月紧随其月，文案形如「闰二月」），日列按农历月长 29 / 30 生成；`show-gan-zhi` / `show-zodiac` 为年列追加干支与生肖；`min-date` / `max-date` 为公历日期，列边界反向映射到农历并默认覆盖农历表 1900–2100，越界静默钳制；`filter` / `formatter` 与顶部栏 / 插槽契约同日期面板，`option` 插槽回退为 `{ text, value }` 口径；`v-model:value` 与 `change(date, columnIndex)` / `confirm(date)` 均为公历 `Date`；expose `confirm` / `resetSelection` / `getSelectedDate` / `getSelectedLunarText`（详见 [LunarPicker](/components/lunar-picker)）
- **m-lunar-picker-popup 农历选择弹出框**：`m-popup` + 农历面板组合，`v-model:show` / `v-model:value` 受控，确认 / 取消后自动关闭；透传方位 / 圆角 / 遮罩关闭 / 安全区 / 层级 / 动画时长，`reset-on-open` 控制复开复位（详见 [LunarPickerPopup](/components/lunar-picker-popup)）
- **m-lunar-picker-input 农历输入框**：`m-input` 只读触发器 + 农历弹层，展示文本按列组合派生（如 `2026年六月十五`，开启 `show-gan-zhi` 为 `丙午年六月十五`）；自绘清空按钮回写 `null` 并派发 `clear`，`disabled` / `clearable` / `border` / `inlaid` 可配（详见 [LunarPickerInput](/components/lunar-picker-input)）
- 新增 `$m-lunar-picker-input-*`（触发层 / 清空按钮）主题变量段；面板视觉复用 `$m-picker-*`，列文本沿用 `$m-date-picker-option-*`

**日期工具**

- `utils/date` 新增导出 `getLunarMonthSequence(year)`、`LUNAR_START_YEAR`、`LUNAR_END_YEAR`

### 变更

- **`option` 插槽收敛为仅 Web 生效**：App 端具名插槽解构出的行下标为 `Any?`，无法作为 `number` 参数通过 Kotlin 编译；小程序端同名插槽在 `v-for` 内仅第一个生效。两端均回退内置文本，自定义选项文案请用 `formatter`
- **面板内部迁移为 m-picker 组合**：`m-date-picker` / `m-time-picker` 的顶部栏、选中框、滚轮容器与加载遮罩改由 `m-picker` 承担，自身仅保留列构建与事件回写；对外 props / events / 插槽 / 实例方法全部不变，无 API 变更；面板级主题变量收敛为 `$m-picker-*`（`$m-date-picker-*` 仅保留选项文本三项，`$m-time-picker-*` 不再提供面板变量）

### 修复

- **m-input `inlaid` 嵌入 m-cell 时高度塌陷**：`inlaid` 清除容器内边距后控件高度仅剩文本行高（约 19.6px），嵌入 44px 行高的 `m-cell` 后贴顶、上下留白不对称且可点击区过小。新增 `$m-input-inlaid-min-height`（默认 `24px`，与 `m-cell` 单行内容区一致）并挂到 inlaid 控件上，占位符随之垂直居中；所有透传 `inlaid` 的输入类组件（`calendar-input` / `cascader-input` / `checkbox-input` / `color-picker-input` / `date-picker-input` / `picker-input` / 时间与农历系列）同步受益
- **m-input 在 `m-compact` 水平组合中输入文字贴顶**：边框容器改为 `flex: 1` 撑满根节点，与同行的 `m-button`（44px）等高后输入文字垂直居中，不再出现上半部大片空白；普通形态（35.6px）与 `textarea` 高度不受影响

## [0.5.3] - 2026-11-15

修复 `m-calendar` 微信小程序端因日格 `v-for` 内重复声明同名插槽导致控制台被告警刷屏（[#17](https://github.com/MengXi-Studio/unix-ui/issues/17)）。

### 修复

- **m-calendar 小程序端重复插槽告警**（[#17](https://github.com/MengXi-Studio/unix-ui/issues/17)）：`m-calendar-panel` 在日格 `v-for` 内声明 `month-title` / `text` / `top-info` / `bottom-info` 四个具名插槽，单个月面板实例中存在 42 个同名插槽；微信要求同一实例内插槽名唯一、只接受第一个，一次打开刷约 2000 行 `More than one slot named "top-info"` 告警，且自定义内容只有首个日格生效。小程序端不再声明这四个插槽，改用 `formatter` 返回的 `text` / `topInfo` / `bottomInfo` 文本渲染；`m-calendar` 与 `m-calendar-popup` 同步取消小程序端的插槽转发。Web / App 端插槽行为不变
- **m-date-strip 小程序端同类重复插槽**：`item` / `top-info` / `bottom-info` 同样在日期项 `v-for` 内声明；小程序端不渲染这三个插槽，改用 `formatter` 返回的 `text` / `topInfo` / `bottomInfo` 文案（`show-lunar` 不受影响），Web / App 端插槽行为不变
- **m-cascader 小程序端同类重复插槽**：`option` / `options-top` / `options-bottom` 在层级与选项 `v-for` 内声明；小程序端不渲染这三个插槽，选项文案改用 `field-names` 的 `text`，`m-cascader-popup` 同步取消转发，Web / App 端插槽行为不变

## [0.5.2] - 2026-11-15

修复 m-calendar 在 `switch-mode` 非 `none` 时首帧渲染全量月份，宽日期范围下触发微信小程序 DOM 节点上限（[#15](https://github.com/MengXi-Studio/unix-ui/issues/15)）。

### 修复

- **m-calendar `switch-mode` 非 `none` 时首帧渲染全量月份**（[#15](https://github.com/MengXi-Studio/unix-ui/issues/15)）：`currentPanelMonth` 初始为 `null`（挂载前瞬态），`visibleMonths` 在该状态下回退 `months` 全量，而其赋值发生在 `onMounted`、晚于首帧。`min-date` ~ `max-date` 覆盖 1900~2100 时首帧渲染 2412 个月、约 10 万节点，微信小程序报 `Dom limit exceeded` 且 `setData` 传输长度约 36 MB，面板空白；Web 端不报错但首次打开明显卡顿。兜底分支改为仅渲染聚焦月（`startOfMonth(focusMonth())`），首帧渲染节点数与日期范围宽度无关

## [0.5.1] - 2026-11-14

修复 m-tabs options 平分模式微信小程序端首帧底部条仍贴左（[#13](https://github.com/MengXi-Studio/unix-ui/issues/13)）。

### 修复

- **m-tabs options 平分模式小程序端首帧底部条仍贴左**（[#13](https://github.com/MengXi-Studio/unix-ui/issues/13)）：0.5.0 在 `onMounted` 中补的 `nextTick` 只等到逻辑层更新，小程序端渲染层首次 `setData` 尚未提交，`queryRectById` 查不到 `#m-tabs-nav` / `#m-tabs-tab-<i>` 时静默返回、不重试，`lineLeft` 保持 0，首屏底部条仍贴左（点击后才归位）。小程序端改为按 0 / 16 / 50 / 120ms 递增重试 `animateLine`（成功后的重复调用 `from == to`，仅重设同一位置、无副作用），Web / App 保持原 `nextTick` 分支

## [0.5.0] - 2026-11-14

新增 m-color-picker 颜色选择器三件套、m-fab / m-fab-item 悬浮按钮组件、m-checkbox 复选框四组件、m-date-strip 日期横条与日期工具函数集。

### 新增

- **m-color-picker / m-color-picker-popup / m-color-picker-input 颜色选择器三件套**：m-color-picker 饱和度-明度面板 + 色相滑块（`show-alpha` 增加透明度条与 A 分量），`v-model:value` 字符串受控，`format` 支持 `hex` / `rgb` / `hsl`（hex 带透明度输出 8 位 `#RRGGBBAA`，传入值兼容 `#RGB` / `#RGBA` / `#RRGGBB` / `#RRGGBBAA` / `rgb()` / `rgba()` / `hsl()` / `hsla()`）；`show-format` 面板内切换格式、`presets` / `show-presets` 预设色（未传用内置常用色）、`show-inputs` R/G/B/A 数值输入（失焦提交 + 范围钳制）、`show-recent` 最近使用颜色（最多 8 个，手势结束或选色后记录）、`show-eyedropper` 吸管取色（`#ifdef WEB` 条件编译，Chromium EyeDropper，非 Web 端不渲染入口）；面板渐变按 App 端 `background-image` 仅支持单层 `linear-gradient` 的约束用 3 个绝对定位层叠加（纯色相 + 横向白 + 纵向黑）；m-color-picker-popup 为「取消 / 标题 / 确定」头部 + 内部草稿值（确定回写并关闭、取消与遮罩关闭丢弃），`show-confirm=false` 时选择即生效；m-color-picker-input 只读触发器 + 左侧色块预览 + 可选字段标签 + 自绘清空 + 弹层选色；新增 `$m-color-picker-*` 主题变量段（详见 [ColorPicker](/components/color-picker)）
- **m-checkbox-group / m-checkbox / m-checkbox-popup / m-checkbox-input 复选框四组件**：m-checkbox-group 多选集合容器（`v-model:value` 为 `Array<string | number>` 联合类型数组，已实测全端编译合法；`'1'` 与 `1` 字符串化比较视为同一项），统一下发 shape / checked-color / icon-size / disabled / max / direction（子项可覆盖）；m-checkbox 双形态（组内按 name 参与勾选 / 独立 `v-model` 布尔自持），square 形状、label-position 左右互换、label-disabled 仅禁文本、indeterminate 不确定横杠、icon / default 插槽（作用域 `{ checked, disabled }`）、expose `toggle()`（搭配单元格整行切换）；m-checkbox-popup 底部弹层（options 数组驱动渲染 + field-names 映射 + footer 插槽）；m-checkbox-input 只读触发器 + 弹层（label「、」连接回显、超 2 项截断「等 N 项」、自绘清空按钮）；新增 `$m-checkbox-*` 主题变量段（详见 [Checkbox](/components/checkbox)）
- **m-fab / m-fab-item 悬浮按钮**：入口圆钮固定于视口指定位置，点击展开扩展按钮列表、点击扩展按钮后自动收起；四角定位（`top` / `right` / `bottom` / `left`，未传用主题默认间距，入口在视口上半侧时向下展开）；`background` / `color` 自定义入口与子项配色（支持渐变，子项未设时继承容器）；`hide-name` 隐藏名称；`entry` 插槽自定义入口内容（作用域 `visible`）与 `name` 插槽自定义名称；`overlay-closable` 展开期间渲染遮罩并支持点击收起；`draggable` 拖拽（`axis` 四值限制方向、`margin-x` / `margin-y` 边界钳制、`magnet` 松手吸附最近边、`v-model:offset` 受控位置以入口中心点坐标回写）；展开 / 收起为逐项 inline transition（按注册序 stagger，收起逆序）；新增 `$m-fab-*` 主题变量段（详见 [Fab](/components/fab)）
- **m-date-strip 日期横条**：横向滚动展示一段连续日期（默认今天前 7 天 ~ 后 7 天），`type` 支持 `single` / `multiple` / `range`，点选即生效无确认按钮；`v-model:value` 在 `value-format` 非空时双向绑定字符串（内部经 `parseDate` / `formatDate` 转换，非法串按未选中处理）；`max-range` 超限拒绝并派发 `over-range`（对齐 m-calendar 命名，不内置 toast）；`allow-same-day` 允许范围起止同日，端点文案由 `start-date-text` / `end-date-text` / `same-date-text` 定制；`disabled-date` 灰显禁用并派发 `click-disabled-date`，`filter` 直接剔除不展示日期；`show-lunar` 在日号下方展示农历（复用日期工具集 `solarToLunar` + `getLunarDateText`）；`formatter` 复用 `CalendarDayItem` 契约，另提供 `item` / `top-info` / `bottom-info` 作用域插槽；挂载与外部值变更时自动居中选中项；新增 `$m-date-strip-*` 主题变量段（详见 [DateStrip](/components/date-strip)）
- **日期工具函数集**：新增 `packages/core/utils/date.uts` 公共入口，按能力分层为 `utils/date/`（core / compare / arith / boundary / grid / format / lunar）七个纯函数模块，共 69 个具名导出——基础原语（归一 / 校验 / 时间戳 / 闰年 / 月天数 / 年内天数）、比较（同日 / 同月 / 先后 / 区间 / 今天 / 周末）、算术与差值、周月年边界与区间枚举、固定 6×7 月历网格与周序号 / 季度、格式化解析（13 个基线 token + `W` / `Q` / `A` / `a`，`[]` 字面量转义，解析回校验拦截溢出）、农历 1900-2100 全量换算（闰月负数表示）与干支 / 生肖 / 月名 / 日名 / 时辰名；全部纯函数不可变、按本地零点计算、失败返回 `null`；m-calendar 通用日期函数改用工具集并通过 `calendar.uts` re-export 保持旧导入路径兼容（详见 [Date](/tools/date)）

### 修复

- **m-tabs options 平分模式首帧底部条未定位**（[#10](https://github.com/MengXi-Studio/unix-ui/issues/10)）：options 形态没有 `m-tab` 子组件，`ctx.items` 恒为空，`watch(ctx.items)` 中的 `animateLine` 不会触发；初始 `activeIndex` 与 `resolveActive` 结果相同也不会触发 `watch(activeIndex)`，`lineLeft` 保持初值 0，首屏底部条贴在标签栏最左缘（点击任意标签后才归位）。`onMounted` 在初始激活解析与渲染集合初始化后补一次 `nextTick` 首定位（`firstSet` 首次直接落位、不播动画），Web 同步测量、小程序在节点渲染完成后按 id 异步查询，均不会产生首帧闪动
- **m-popup 微信小程序端第二次打开无滑入动画**（[#11](https://github.com/MengXi-Studio/unix-ui/issues/11)）：非 Web 端 `triggerPanelIn` 原用 `nextTick` 切换进入态，小程序渲染层会把间隔过近的两次 setData 合帧渲染，面板起始位（`-out`）与遮罩 `display:none` 移除落在同一帧，过渡没有可插值起点，第二次及以后打开直接出现在终位（首次因 `lazyRender` 挂载帧先绘制了起始位而正常）。改为与 m-overlay 淡入一致的 50ms 定时，确保起始位先完成一帧绘制；Web 端双 rAF 分支不变
- **Android 云端打包编译失败**：空联合类型数组字面量直接断言为 `CheckboxValueArray` 会生成无类型参数的 `_uA()`，Kotlin 侧报 `Cannot infer type argument for 'E'`——新增 `emptyCheckboxValues()` 工厂统一生成带类型参数的空集合，替换复选框组件 prop 默认值、上下文初始值与清空事件；日期横条演示页的作用域插槽参数在 Kotlin 侧为 `Any?`，直接访问 `type` / `text` 会 `Unresolved reference`，改为经类型收窄的辅助函数读取；复选框演示页 `change` 回调参数类型不匹配与缺失参数一并修正；`m-checkbox` 禁用态改用扁平修饰类（`.m-checkbox__icon-wrap--disabled`），消除 ucss 后代选择器 `Invalid selector` 报错

## [0.4.2] - 2026-11-12

修复 m-tabs 微信小程序端 `canScroll` 实例 mounted 崩溃（[#8](https://github.com/MengXi-Studio/unix-ui/issues/8)），小程序端滚动布局居中、插槽底部条定位与 scrollspy 判定 / 点击定位恢复；隐藏 Web 端滚动布局标签栏的横向滚动条。

### 修复

- **m-tabs Web 端滚动布局标签栏显示横向滚动条**：0.4.1 修复滚动失效时把内部滚动层恢复为 `overflow-x: auto`，浏览器默认滚动条随之露出；取证发现 uni-h5 运行时的 `show-scrollbar="false"` 仅在内部滚动层追加 `uni-scroll-view-scrollbar-hidden` 类，而隐藏滚动条的 CSS 在运行时样式表里缺失（vapor 与 VDOM 构建的 `::-webkit-scrollbar` 均为 0 处），该 prop 在 Web 端形同虚设。修复两处：标签栏 scroll-view 显式 `:show-scrollbar="false"`（App 端语义生效）；Web 端组件内兜底——`#ifdef WEB` 条件编译内以 `scrollbar-width: none` + `::-webkit-scrollbar` 双覆盖内部真实滚动层（包装节点非模板节点，须后代选择器穿透；仅 Web 端编译，不受 App 端 ucss 后代选择器约束）。实测滚动条占高为 0、横向可滚性保持
- **m-tabs 微信小程序端 mounted 抛 `Cannot read properties of undefined (reading 'length')` 导致首屏无激活态**（[#8](https://github.com/MengXi-Studio/unix-ui/issues/8)）：小程序端 `UniElement` 无 `children` / `parentElement`（子树与祖先不可遍历），`findDescendantById` 的 `el.children.length` 与 `findScrollParent` 的祖先遍历在 `canScroll` 实例（shrink 或标签数超阈值）mounted 即崩，中断激活初始化；同时 `getBoundingClientRectAsync` 仅支持有 id 的元素（内部即 `createSelectorQuery().in($vm).select('#id')`，组件实例作用域多实例安全）。修复三处：`findDescendantById` / `findScrollParent` 小程序端编译期返回 null（调用点判空降级）；标签栏 / 底部条 / 根节点 / 内容块补 id（m-tab 内容块按注册序动态 id），新增 `queryRectById`（`uni.createSelectorQuery().in(instance.proxy)` 按 id 组件作用域查询）——滚动布局激活居中、插槽布局底部条定位、scrollspy 滚动判定与点击定位在小程序端全部恢复；底部条切换动画小程序端降级直接落位（`UniElement.animate` 的 transform keyframes 支持未证实），scroll-view 内嵌场景的 scrollspy 判定与点击定位按页面级滚动语义退化（`pageScrollTo`）

## [0.4.1] - 2026-11-12

修复 m-tabs 滚动 / 收缩布局下划线偏移、微信小程序端首屏问题、滚动布局激活标签居中失效、插槽布局下划线偏移与 scrollspy 点击定位失效。

### 修复

- **m-tabs 滚动 / 收缩布局激活下划线偏移半个条宽**：标签数超过 `swipe-threshold` 触发滚动布局（或 `shrink` 收缩布局）时，激活下划线为标题内嵌条，其 `left: 50%` 只钉住条左缘而未回退自身半宽，条整体向右偏移 `line-width` 的一半（默认 40px 即偏 20px），平分布局的独立底部条不受影响；补 `transform: translateX(-50%)` 居中回退（translateX 百分比相对自身宽，全端支持，随 `line-width` 自适应）
- **m-tabs 微信小程序端 mounted 抛 TypeError 导致首屏无激活标签**：小程序端 `UniElement` 仅提供异步 `getBoundingClientRectAsync`，无同步 `getBoundingClientRect`，组件 mounted 即在 `measureWidth` 处抛 `TypeError: el.getBoundingClientRect is not a function`，同一 hook 内的激活初始化不再执行，表现为首屏无激活标签、底部条不显示。修复三处：`measureWidth` 仅在 freeLine 布局（独立底部条）与 `swipeable`（轨道平移 / 手势阈值）场景测量（其余场景宽度本就未被消费），App / 小程序走异步接口、Web 保留同步测量（平台分支对齐 m-sticky）；`scrollspy` 的滚动判定与点击定位同样改为双端分支（小程序端批量异步测量后统一判定）。基于 m-sticky 同款平台分支先例，Web 端行为不变（[#5](https://github.com/MengXi-Studio/unix-ui/issues/5)）
- **m-tabs 滚动布局标签栏不可滚动、激活标签不居中**：导航 scroll-view 使用的 `scroll-x` 已废弃（uni-app x 改为 `direction` 属性，默认 `vertical`），仅设 `scroll-x` 时内部滚动层 `overflow-x` 为 hidden，横向触摸滚动与 `scroll-left` / `scroll-into-view` 程序化滚动全部失效，激活标签贴边裁切；同时标题行（view 默认 `overflow: hidden`）把溢出标题裁在行内，scroll-view 的滚动区域看不到溢出内容（`scrollWidth == offsetWidth`），即使补齐 direction 也被内部钳制为 0。修复三处：`:scroll-x` 改为 `:direction`（可滚动时 `horizontal`）；标题行 `overflow: visible` 放行溢出（裁剪交回 scroll-view 真实滚动层）；移除 `scroll-into-view`（只能对齐元素起始位置，末位标签永远贴边），改为程序化居中——按 id 深度优先定位激活标题元素（Web 端 scroll-view 有编译器内部包装层，不能假设直接子节点结构），测量标题中心与视口中心偏差后经 `scroll-left` 属性驱动滚动（`@scroll` 回灌镜像实际位置，手动滚动后同值目标也能重新触发），超界由 scroll-view 内部钳制，动画经 `scroll-with-animation` 平滑居中。m-cascader 层级 tabs 行同步修复（`scroll-x` → `direction="horizontal"` + 行 `overflow: visible`，`scroll-into-view` 层级定位恢复）
- **m-tabs 平分布局带 nav 插槽时下划线偏移**：独立底部条原按均匀槽位公式 `(i + 0.5) * 容器宽 / 标签数` 定位，nav-left / nav-right 插槽占位后标签实际中心与槽位中心失差（实测偏左约半个条宽）；改为测量制——按 id 深度优先定位激活标题元素实测中心，测量基准统一取底部条的定位父级（nav 原点，与渲染原点 `left: 0 + translateX` 严格一致；底部条与标题行分属 nav 的不同子树，基准不一致会放大偏移），首次直接落位、切换走 `UniElement.animate` 平移，插槽有无与标题行滚动状态均不敏感
- **m-tabs scrollspy 点击标签不滚动、激活与内容错位**：点击处理器调用的 `scrollTo` 实为 `defineExpose` 对象字面量的属性名而非组件函数，Web 构建下裸调用被解析到全局 `window.scrollTo`（索引被当作滚动坐标），在 scroll-view 滚动的页面里完全无效且无报错，改为调用 `scrollToIndex`。同时修正定位与 scrollspy 判定的基准线语义：二者统一为「吸顶标签栏底边」（滚动视口顶 + `offset-top` + 标签栏高）——原判定直接用 `offset-top` 作基准、在内容区处于非零视口偏移的滚动容器中时（如页面顶部有固定导航）会整体错位一个容器偏移，表现为标签激活与视口内容不一致；基准线用容器顶偏移 + `offset-top` + 标签栏高这组稳定量拼出，与 m-sticky 吸附切换时序解耦（scroll 事件触发判定时吸附态可能尚未切换，不能用标签栏实时 rect）

## [0.4.0] - 2026-11-11

新增 m-tabs / m-tab 标签页组件；m-image 新增点击预览能力。

### 新增

- **m-tabs / m-tab 标签页**：内容区域切换容器，`line` / `card` / `pill` 三种风格；`active` 支持索引与 name 混用匹配（先按 name 分类型全等匹配，无命中回退索引）；标签数超过 `swipe-threshold` 自动横向滚动并居中激活项；`animated` 轨道平移转场 + `swipeable` 手势跟手切换（手势切换不触发 `before-change`）；`sticky` 吸顶复用 m-sticky、`scrollspy` 滚动导航（内容平铺 + 滚动联动激活 + 点击定位）；`before-change` 切换前拦截（boolean 同步版）；`options` 数组纯标签栏形态（`field-names` 字段映射）；标题徽标（dot / badge / show-zero-badge）与 nav-left / nav-right 插槽（详见 [Tabs](/components/tabs)）
- **m-image 点击预览**：`preview` 开启后点击图片调用 `uni.previewImage` 弹出大图预览（全端可用：Web / 微信 / 支付宝小程序 / Android / iOS / HarmonyOS），仅加载成功态响应；`preview-list` 指定预览图列表（不传或为空回退单图 `[src]`），起始索引自动取当前 `src` 在列表中的位置（找不到回退 0），`preview-current` 可显式指定；`preview` 开启不影响 `click` 事件透传，两者并存（详见 [Image](/components/image)）

## [0.3.1] - 2026-11-09

微信小程序端适配修复批次：m-overlay 显隐与过渡时序、m-icon 字体加载。

### 修复

- **m-overlay 小程序端遮罩显隐失效**：根节点 `v-show` 在小程序端被 uni-app x 编译为 `virtualHostHidden` 表达式并被外部默认值 false 短路，隐藏的透明全屏遮罩常驻顶层拦截全部触摸，页面所有按钮无法点击；移除根节点 `v-show`，改为隐藏态在 rootStyle 末尾追加 `display: none`（置于 custom-style 之后压制其 display 声明）。根节点 `v-if` 依旧不可用（uni-app x Web 端根节点从注释节点切换创建后 attrs 透传的事件绑定丢失），基于 m-overlay 组合的 m-popup 等弹层组件在小程序端同步修复
- **m-overlay 小程序端淡入淡出无渐现**：小程序渲染层对间隔过近的两次 setData 合帧渲染，nextTick（逻辑层微任务）后设置的 opacity 1 与 display 移除合并为同一次绘制，过渡没有起点导致直接出现；非 Web 分支的显示触发由 nextTick 改为 50ms 定时错开时序（确保 display:none 移除的首帧已绘制完成，50ms 在 0.3s 起步的过渡中不可感知），Web 端双 rAF 时序不变
- **m-icon 微信小程序端字体加载失败**：wxss 的 `@font-face` 不支持本地字体文件路径（Web / App 端不受影响），图标全部显示为默认字形；MP-WEIXIN 端条件编译排除 style 内 `@font-face` 声明，改为 onMounted 中 `uni.loadFontFace`（`global: true` 全局生效）运行时加载 base64 内联字体（新增 `m-icon-font.uts`，字体数据随包内置零配置），首帧图标可能先以默认字形闪现属已知限制

## [0.3.0] - 2026-11-05

新增弹性布局组件（m-flex / m-flex-item）、状态栏占位组件（m-status-bar）、粘性布局组件（m-sticky / m-sticky-box）、瀑布流组件（m-waterfall / m-waterfall-item / m-waterfall-load）与级联选择三组件（m-cascader / m-cascader-popup / m-cascader-input，表单组件）。

### 新增

- **m-cascader / m-cascader-popup / m-cascader-input 级联选择三组件**：按「面板 / 弹出框 / 输入框」拆为三个组件——m-cascader 纯平铺面板（头部 + 层级 tabs + swiper 层级选项列表，`v-model:value` 叶子值 `string | number` 联合类型、options 为动态类型 `UTSJSONObject[]` 支持 `field-names` 字段名映射与异步加载（change 回调内修改 children 自动渲染，空数组视为叶子直接 finish）、`swipeable` 手势滑动换层（disable-touch 承载）、`active-color` 主题色派生、`options-height` 选项区高度（prop 覆盖主题变量）、closeable / close-icon / show-header 头部能力；change / finish / close / click-tab 事件与 title / option / options-top / options-bottom 四插槽，`value` 外部回灌按选项树重建路径并防 v-model 回写循环）；m-cascader-popup 基于 m-popup 组合的弹层级联（弹层 props 全透传、finish 后自动关闭、`v-model:value` 受控选中值透传、级联事件与四插槽条件转发、头部关闭图标统一走 update:show 关闭）；m-cascader-input 基于 m-input 只读触发器 + 弹层组合（`v-model:value` finish 回填、路径文字「/」连接回显（未找到路径回退 value 字符串）、自绘清空按钮、disabled / border / inlaid 形态、field-names / options-height / swipeable 全量透传）；新增 `$m-cascader-*` 与 `$m-cascader-input-*` 主题变量段（详见 [Cascader](/components/cascader)）
- **m-flex / m-flex-item 弹性布局**：`direction` 四值（row / row-reverse / column / column-reverse，等价 flex-direction）、`gap` 三档内置（small / medium / large，对应 `$m-flex-gap-sm` / `$m-flex-gap` / `$m-flex-gap-lg`）与自定义尺寸（number 补 px / string 原样）、`align` 四值（等价 align-items，App 端 baseline 降级 flex-start）、`justify` 六值（等价 justify-content，新增 between / around / evenly）、`flex` CSS 简写透传、`wrap` 自动换行（仅 row / row-reverse）与 default 插槽；间距由 m-flex-item 的 margin 实现（App 端 ucss 不支持 flex `gap`），子项经 provide/inject + reactive 注册序感知轮位——row 非首项 `margin-left`、row-reverse 非末项 `margin-left`、column 非首项 `margin-top`、column-reverse 非末项 `margin-bottom`（反向方向首尾无多余留白），水平换行时全部子项 `margin-left` + 容器等值负 margin 补偿（各行行首顶格）、行间距为子项 `margin-bottom`（末行底部多出一段为已知限制）；未包裹的子元素不参与间距计算，m-flex-item 独立使用时退化为普通纵向容器
- **m-status-bar 状态栏占位**：为 Navbar / Notify 等贴顶元素预留系统状态栏高度；`height` prop（px，大于 0 时直接使用）优先，否则 App 端自动读取 `uni.getWindowInfo().statusBarHeight`，Web / 小程序无系统状态栏保持 0（不占位）；`custom-class` / `custom-style` 样式直达（背景色等），无专属主题变量；playground 的 demo-navbar 同步改为消费该组件
- **m-sticky 粘性布局（全端受控吸附）**：页面在滚动容器 `@scroll` 中回传 `scroll-top`，组件沿 `parentElement` 自动识别最近的滚动容器（Web 按 `uni-scroll-view` 类名、App / 小程序按滚动高度大于可视高度），以其实视区为吸附基准；吸附时内容节点切换 `position: fixed`，根节点回填实测占位高度避免布局塌陷。**不使用原生 CSS `position: sticky`**：uni-app x Web 运行时给所有 `view` 注入 `overflow: hidden`，sticky 的最近滚动容器会退化为不滚动的父级而完全失效（实测滚动 400px 后 rect.top=-198 不吸附）。`position`（top / bottom）与互斥生效的 `offset-top` / `offset-bottom`（相对滚动容器可视边缘，自定义导航栏无需叠加高度）、`z-index`（默认 99 走主题类，非默认 inline 覆盖）、`custom-class` / `custom-style`（挂在内容节点）、`change(isFixed)` 与 `scroll({ scrollTop, isFixed })` 事件；仅首次测量 + 窗口 resize 自动重测，内容尺寸变化需重建组件（不提供 `refresh()`）
- **m-sticky-box 容器边界**：provide/inject 向内部 m-sticky 注入容器 `UniElement` 引用，吸附元素到达容器上下边缘时回顶（容器可见性判定与 translateY 补偿）；容器高度需显式指定以形成吸附行程；新增主题变量 `$m-sticky-z-index: 99 !default`
- **m-waterfall / m-waterfall-item / m-waterfall-load 瀑布流**：容器实测可用宽度等分出列宽，项在正确列宽下实测自身高度上报，按「注册顺序 → 最短列优先」计算绝对定位（left / top / width）并回填容器总高度；严格顺序排版（前项未加载完成时后续项隐藏等待，已显示项不跳动），未加载项以 `visibility: hidden` 按正确列宽占位保证测量准确；`columns`（默认 2）、`column-gap` / `row-gap`（px，默认 16）、`custom-class` / `custom-style`；项插槽透出 `onLoad`（内容加载完成后调用，触发重测）与 `columnWidth`；`loadstart` / `load` 事件与 `reflow()` / `onLoad(handler)` 实例方法；`m-waterfall-load` 按 width / height 用 `padding-top` 预占高度，`max-wait` 内加载完成取图片真实宽高、超时保留自定义比例并透出 `overtime`；无 ResizeObserver，容器宽度在挂载 / 窗口 resize / reflow 时测量，容器左右 padding 会挤压列宽（留白请放外层）

### 修复

- **清理 VDOM Web 运行时 TS 诊断 WARNING（32 处 Prop 类型）**：可空 prop 声明 `T | null` 且默认 null 时，编译器生成 `type: [T, null]` 形态的 props（Vue Prop 类型系统不接受 type 数组中的 null），触发 `No overload matches this call` 诊断噪音并会泄漏到使用者的运行日志；统一去掉类型标注中的 `| null` 并**保留 `default: null`**（未传时运行时仍为 null，三态语义与行为不变）——涉及 m-calendar（`value` / `minDate` / `maxDate` / `defaultDate` / `formatter` / 月块 `panel`）、m-calendar-popup（同前）、m-calendar-input（`value` / `minDate` / `maxDate`）、m-col `offset`、m-row（`justify` / `align`）、m-grid（`gutter` / `columnNum` / `iconSize`）、m-grid-item（`icon` / `gutter`）、m-image（`width` / `height` / `radius`）、m-space（`size` / `align`）、m-input（`formatter` / `precision` / `min` / `max`）、m-cell（`icon` / `clickable`）、m-toast（`type` / `position` / `icon` / `forbidClick` / `loadingType` / `duration` / `wordBreak`）、m-popup `beforeClose`；残余 3 条 SSRSlot WARNING 来自插槽条件转发的生成代码，属编译器类型标注噪音，不影响运行

## [0.2.0] - 2026-11-03

新增弹窗类基础组件（m-overlay / m-popup）、分割线组件（m-divider）、宫格组件（m-grid / m-grid-item）、轻提示组件（m-toast，反馈组件）、紧凑布局组件（m-compact，布局组件）、输入框组件（m-input，表单组件）与日历三组件（m-calendar / m-calendar-popup / m-calendar-input，表单组件），基础组件数量达到 18 个。

### 新增

- **m-overlay 遮罩层**：`show` 显示驱动、`z-index` 层级、`duration` 动画时长（秒，`0` 禁用动画）、`custom-class` / `custom-style` 样式直达与 `click` 事件（遮罩不自动关闭）；内置 Web 端 body 滚动锁（多实例堆叠全关才还原），是弹窗类组件的基础
- **m-popup 弹出层**：五方位（center / top / bottom / left / right）、round 分侧圆角、closeable 关闭图标（`close-icon` / `close-icon-position` 四角）、`close-on-click-overlay`、遮罩定制（`overlay` / `overlay-class` / `overlay-style`）、`z-index` / `duration`、`lazy-render` / `destroy-on-close`、`safe-area-inset-top` / `safe-area-inset-bottom`、`before-close` 关闭前拦截（boolean 同步版）；`v-model:show` 双向绑定，open / opened / close / closed / click / click-overlay / click-close-icon 全事件；center 缩放淡入、四方位平移过渡，基于 m-overlay 组合实现
- **m-divider 分割线**：水平 / 垂直两种形态（垂直为 flex 子项，外层容器需 `flex-direction: row` + `align-items: center`）、`dashed` 虚线、`hairline` 0.5px 细线（border 1px + 单轴缩放 0.5 实现，App 端安全）、`content-position` 内容位置（left / right / center，一侧线限宽 10%）、默认插槽与文本样式继承
- **m-grid / m-grid-item 宫格**：`column-num` 自定义列数、`square` 正方形格子（padding-top 百分比 + 内容绝对定位）、`gutter` 格子间距（行 / 列同值，平均分配对齐 m-row 先例）、`border` 完整表格边框（容器承担顶线 + 左线，格子承担右线 + 下线拼线）、`center` 内容居中、`direction` 横排、`reverse` 图标文本换位、`clickable` 按压反馈（view 原生 hover-class）；格子 `text` / `icon` / `icon-color`、`dot` / `badge` 徽标（m-badge 联动）、`click` 事件与 `url` 应用内页面跳转，default / icon / text 三插槽
- **m-toast 轻提示**：函数式 API（`showToast` / `showSuccessToast` / `showFailToast` / `showLoadingToast` / `closeToast`，string 简写与 ToastOptions 对象双入参，单例语义）与组件式（`v-model:show` + default 插槽）双形态；`type`（text / loading / success / fail）、`position`（top / middle / bottom）、`icon` 自定义图标、`overlay` / `forbidClick` 遮罩与点击拦截、`closeOnClick` / `closeOnClickOverlay`、`duration`（loading 型默认 0 不自动关）、`wordBreak` 换行控制（normal / break-all 全端生效，break-word 仅 Web/小程序，App 回退 normal）、`onOpened` / `onClose` 回调与 opened / close 事件；采用「全局函数 + 页面预置容器 + 全局单例桥」方案（uni-app x 无运行时动态挂载能力）
- **m-compact 紧凑布局**：包裹 m-button 使相邻项圆角衔接、相邻边框合并为 1px，支持变体混排；`block` 块级撑满（水平 `flex: 1` 等分 / 垂直满宽，子按钮无需逐个设置）、`direction` 水平 / 垂直排列；组内子项 `v-if` / `v-for` 动态增删时首、中、尾位置自动重排；0.5px 细边框（hairline）按钮的缩放层同步清理对应侧圆角与边框；基于 provide/inject + reactive 注册序实现位置感知（ucss 无 `:first-child` 结构选择器），无专属主题变量（圆角 / 边框复用 `$m-button-*` 系列，详见 [Compact](/components/compact)）
- **m-space-item 间距子项**：m-space 子元素的包裹组件，间距由其 margin 实现——App 端 ucss 不支持 flex `gap`，原 gap 声明被编译器静默丢弃导致 App 端间距失效；子项经 provide/inject + reactive 注册序感知自身位次（复用 m-compact 先例），horizontal 全部子项 margin-left + 容器等值负 margin 补偿（换行各行行首顶格）/ vertical 非首项 margin-top，wrap 场景行间距为子项 margin-bottom（末行底部多出一段为已知限制）；未包裹的子元素不参与间距计算，独立使用时退化为普通纵向容器（详见 [Space](/components/space)）
- **m-input 输入框**：六种类型（text / tel / digit / number / password / textarea）、`clearable` + `clear-trigger` 两时机（focus / always）、`maxlength`（-1 不限制）+ `show-word-limit` 字数统计、`border` / `inlaid`（清边框内边距嵌入单元格）、`disabled` / `readonly`（无原生 readonly 以 disabled 模拟）、`confirm-type`、textarea `auto-height`；`formatter` + `format-trigger`（onChange / onBlur）、`precision` 精度保留尾零、`min` / `max` 失焦数字收敛、`show-eye` 明文切换；prepend / append 插槽、`v-model` 统一 string 与 input / change（失焦快照比对）/ focus / blur / clear 事件、expose `focus()` / `blur()` 方法；provide/inject 注入 m-compact 上下文，可与 m-button 混排（详见 [Input](/components/input)）
- **m-calendar / m-calendar-popup / m-calendar-input 日历三组件**：按「面板 / 弹出框 / 输入框」拆为三个组件——m-calendar 纯平铺面板（single / multiple / range 三种选择类型、`switch-mode` 年月切换导航（导航 clamp 到可选范围）、`formatter` 日期格式化、`first-day-of-week` 周起始日、`row-height` 行高、月份背景水印、`height` 面板高度、`color` 主题色派生选中圆与范围 bar（支持渐变）、`min-date` / `max-date` 界外禁用、`max-range` 范围与多选通用超限限制（拒绝 + `over-range` + m-toast 提示）、`allow-same-day` 起止同日、`default-date` 预选；select / confirm / unselect / over-range / month-show / panel-change / click-subtitle / click-disabled-date 事件与 12 个插槽；expose `reset()` / `resetSelection()` / `scrollToDate()` / `getSelectedDate()` / `refreshView()` 方法）；m-calendar-popup 基于 m-popup 组合的弹层日历（弹层 props 全透传与 `popup-height` % 换算、确认后自动关闭、复开 `refreshView` 复位聚焦月、`v-model:value` 受控选中值透传、`reset-on-open` 打开时重置选择为 value / default-date、日历事件与插槽条件转发）；m-calendar-input 基于 m-input 只读触发器 + 弹层组合（`v-model:value` 确认回填、single 单值 / range 区间串 / multiple 顿号串展示、自绘清空按钮、disabled / border / inlaid 形态、弹层打开重置选择为当前值（内部启用 `reset-on-open`））（详见 [Calendar](/components/calendar)）

### 修复

- **双模式（蒸汽 / VDOM）云打包兼容**：修复 VDOM 编译产物全部 Kotlin 错误，组件库可同时以两种模式打包（Web 端行为不变）——`watch` 监听源加显式返回类型（10 处）、`useSlots()` 槽位检测改索引访问（6 组件）、m-loading `Animation` → `UniAnimation`、m-calendar-panel 模板工具函数本地桥接转发、m-calendar-popup 事件处理函数统一 const 箭头函数与 `$slots['xxx']` 索引化
- **清理 ucss 编译 ERROR（App 端）**：m-divider 内容位置侧线 `max-width: 10%` 改 `flex: none` + `width`（App 端 max-width 不支持百分比）；m-toast 气泡宽度上限 App 端改运行时按窗口宽 70% 换算 px 内联注入（顺带修复原声明被丢弃导致的长文本无上限）；`word-break: break-word` App 端条件编译排除，回退 normal；m-space 间距重构为 m-space-item margin 方案（App 端 ucss 不支持 flex `gap`，声明被静默丢弃导致间距失效），演示页同步去除全部 gap 用法，双模式云打包 gap WARNING 清零
- **修复 Android 云打包 Kotlin 编译错误**：4 处 UTS 先用后声明（m-calendar watch 回调 / m-input 事件桥接 / m-toast 关闭流程 / 演示页工具函数声明序）与 3 处类型问题（`custom-class` 显式 `as string`、`hexDigitValue` 可空短路、m-row 分组首组显式类型）

## [0.1.0] - 2026-10-27

首个可用版本：面向 uni-app x 的 UI 组件库，pnpm monorepo 架构（core / docs / playground 三包），UTS + uvue 一套源码多端覆盖，内置 9 个基础组件。

### 新增

- **m-button 按钮**：五种类型（default / primary / success / warning / danger）、四种尺寸（large / normal / small / mini）、朴素（plain）、圆形（round）、方形（square）、块级（block）、禁用（disabled）、加载状态（loading / loading-text，加载图标由 [m-loading](/components/loading) 驱动，loading-type 支持 circular / spinner）、按压反馈（基于 hover-class，透明度可经 `$m-button-active-opacity` 覆盖）、自定义颜色（color，支持 `linear-gradient` 渐变）、细边框（hairline）
- **m-badge 徽标**：右上角徽标数字 / 文案 / 红点，max 截断（`{max}+`）、语义色名与 CSS 色值、四角 position、offset-x / offset-y 偏移、show-zero 与 content 自定义内容插槽；无子元素时独立展示，可与 m-icon 组合使用
- **m-icon 图标**：内置 257 个字体图标（name 为 IconName 联合类型），支持 color / size 自定义、custom-class / custom-style 标签样式直达、icon 插槽与 click 事件；字体文件随包内置（`@font-face` 声明式加载），零配置、离线可用
- **m-loading 加载**：两种加载类型（circular 弧段圆环 / spinner 花瓣）、自定义颜色（color，支持 CSS 色值与语义色名）、自定义大小（size，支持 `100%` 撑满外部定尺寸容器）、垂直排列（vertical）、自定义文案样式（text-size / text-color）、默认文案插槽与 icon 自定义图标插槽；spinner 型采用 1.2s 12 步离散旋转 + 亮度拖尾，circular 型为弧段圆环匀速旋转，动画基于 `UniElement.animate`（ucss 无 `@keyframes`）
- **m-cell / m-cell-group 单元格**：title / value / label、图标、四向箭头、inset 圆角卡片分组
- **m-row / m-col 栅格布局**：gutter 间距、对齐、换行
- **m-image 图片**：mode 直通、加载 / 失败占位、淡入过渡、圆形、懒加载
- **m-text 文本**：语义色 / 色值双模式、三档字号、单行省略、多行截断、可选中
- **m-space 间距**：方向 / 换行 / 对齐，size 单值或双值（行 / 列）分写
- **easycom 自动导入**：uni_modules 规范目录结构（`uni_modules/m-ui-x/components/组件名/组件名.uvue`），免 import 免注册；npm 方式提供 pages.json `easycom.custom` 规则
- **主题机制**：默认主题零配置内置（组件内顶层引入 `theme/vars.scss`，全 `!default`）；在项目根 uni.scss 直接定义 `$m-*` 变量即可编译期全局覆盖，详见[主题定制](/guide/theming)
- **0.5px 细边框**：ucss 无伪元素，采用绝对定位 view + `scale(0.5)` 方案，Web 与原生端表现一致
- **事件语义**：禁用与加载状态下 click 不触发

### 工程化

- **pnpm monorepo**：packages/core（组件源码）/ packages/docs（VitePress 文档站）/ packages/playground（uni-app x 演示工程）
- **uni_modules 同步脚本**：`sync-uni-modules.mjs` 将 core 同步至 playground `uni_modules/m-ui-x`，含 sha256 一致性校验（`--check`）
- **蒸汽模式**：playground 已启用 `vapor: true` + `vapor-render-target: bytecode`，组件在蒸汽模式编译验证通过
- **VitePress 文档站**：本地搜索（中文翻译）、UTS 语法高亮、暗色代码主题、首页徽章

### 平台支持

- **Web**：编译与运行验证通过（渲染、事件、主题覆盖矩阵实测）
- **Android / iOS / HarmonyOS / 小程序**：代码已按条件编译适配，待真机与开发者工具实测
