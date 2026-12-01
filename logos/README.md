# 厦门华添官网 - Logo 文件说明

## 当前Logo状态

### ✅ 已配置的Logo

1. **厦门华添Logo** 
   - 文件路径：`/public/logos/huatian-logo.png`
   - 文件大小：817KB
   - 状态：✅ 正常显示

### ⚠️ 厂商Logo（当前显示文字）

以下厂商的Logo当前使用文字显示（品牌名称）：

1. **普若味可** - 显示"普若味可"文字
2. **长谷川** - 显示"长谷川"文字
3. **森馨** - 显示"森馨"文字
4. **香奈美** - 显示"香奈美"文字
5. **德之馨** - 显示"德之馨"文字
6. **国际香料香精公司** - 显示"国际香料香精公司"文字
7. **诺黛然** - 显示"诺黛然"文字

**说明**：由于之前的SVG文件实际上是404错误页面，已全部删除。厂商Logo当前使用文字显示作为临时解决方案。

## 如何添加厂商Logo

如果需要添加真实的厂商Logo，请按以下步骤操作：

### 1. 准备Logo文件
- 格式：PNG（推荐透明背景）或 SVG
- 尺寸：建议最小 512x512px
- 文件名：按以下命名规范

### 2. 放置文件
将Logo文件放置到 `public/logos/` 目录，并命名为：
- 普若味可：`puruoweike-logo.png` 或 `tpm-logo.svg`
- 长谷川：`changhechuan-logo.png` 或 `hasegawa-logo.svg`
- 森馨：`senxin-logo.png` 或 `sensient-logo.svg`
- 香奈美：`xiangnaimei-logo.png` 或 `sanroma-logo.svg`
- 德之馨：`dezhixin-logo.png` 或 `symrise-logo.svg`
- IFF：`iff-logo.png` 或 `iff-logo.svg`
- 诺黛然：`oterra-logo.png` 或 `oterra-logo.svg`

### 3. 更新配置
编辑 `src/lib/brand-logos.ts` 文件，为对应的厂商添加 `logo` 字段：

```typescript
tpm: {
  name: '普若味可',
  logo: '/logos/puruoweike-logo.png',  // 添加这行
  country: '澳大利亚',
  website: 'www.tpm.com.au'
},
```

## 注意事项

- 所有Logo文件应使用真实的品牌Logo，禁止使用AI生成的Logo
- Logo文件应清晰度高，确保在各种设备上显示良好
- PNG格式建议使用透明背景，以适应不同背景色
- SVG格式适合矢量图形，可以在任何尺寸下保持清晰

## Logo显示逻辑

网站使用 `BrandLogo` 组件显示Logo，具有以下特性：
1. 优先使用图片Logo（如果配置了logo字段）
2. 如果Logo加载失败，自动显示文字Logo作为fallback
3. 如果没有配置logo，直接显示文字Logo
4. 支持三种尺寸：sm、md、lg

## 当前视觉效果

- 导航栏左上角：显示厦门华添真实Logo ✅
- 首页合作伙伴模块：显示厂商名称文字 ⚠️
- 合作伙伴详情页：显示厂商名称文字 ⚠️
- 天然色素页面：显示厂商名称文字 ⚠️
