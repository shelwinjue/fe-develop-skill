# React代码规范

## 1. 基础命名规范

### 1. 文件/文件夹

- **组件文件**：大驼峰（PascalCase）`Button.tsx`、`UserList.tsx`
- **工具/配置文件**：小驼峰（camelCase）`utils.ts`、`api.ts`、`hooks.ts`
- **文件夹**：全小写 + 短横线 `user-list/`、`common/`
- **禁止**：中文、特殊字符、空格、大写字母混用

### 2. 变量/函数

- 变量/函数：**小驼峰** `userInfo`、`getUserList`
- 常量：**全大写 + 下划线** `MAX_COUNT`、`API_BASE_URL`
- 布尔值：前缀 `is`/`has`/`can` `isLoading`、`hasPermission`

### 3. 组件/接口/类型

- 组件：**大驼峰** `const LoginForm = () => {}`
- TS 接口/类型：大驼峰，**接口不用 I 前缀**（现代规范）
  ```ts
  interface User {}
  type UserList = User[]
  ```

## 2. 组件编写规范

### 1. 组件定义

- 优先使用**函数组件 + Hooks**（禁止类组件）


### 2. Props 规范

- Props 必须用**interface 定义**
- 必传/可选严格区分，默认值写在参数解构里
```tsx
interface ButtonProps {
  text: string; // 必传
  type?: 'primary' | 'default'; // 可选
  onClick?: () => void;
}

const Button = ({ text, type = 'default', onClick }: ButtonProps) => {
  return <button className={`btn-${type}`} onClick={onClick}>{text}</button>
}
```

### 3. 导入/导出
- 默认导出：页面组件、业务组件
- 具名导出：工具函数、公共组件、Hooks
```tsx
// 推荐
import { useState } from 'react'
import UserCard from './UserCard'

export const useUser = () => {}
export default Home
```

### 4. 条件渲染
- 简单逻辑：三元表达式
- 复杂逻辑：提前 return / 拆分组件
- **禁止**长逻辑嵌套在 JSX 中
```tsx
// 推荐
const content = isLogin ? <UserInfo /> : <Login />

// 禁止
return <div>{isAdmin ? <AdminPage /> : isVip ? <VipPage /> : <CommonPage />}</div>
```

## 3. TypeScript 强制规范

### 1. 禁止 any
- 绝对禁止使用 `any`，必须定义明确类型
- 实在无法确定：使用 `unknown` + 类型守卫

### 2. 类型定义
- 对象：interface
- 联合/交叉类型：type
- 函数：显性定义参数和返回值
```tsx
// 推荐
interface User {
  id: number;
  name: string;
}

const getUser = async (id: number): Promise<User> => {
  const res = await api.getUser(id)
  return res.data
}
```

### 3. 泛型与 Hooks
- useState 自动推导即可，复杂类型手动标注
```tsx
const [list, setList] = useState<User[]>([])
```

### 4. 事件类型
- 使用 React 内置事件类型，禁止自定义
```tsx
const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {}
const handleClick = (e: React.MouseEvent<HTMLButtonElement>) => {}
```

## 4. Hooks 规范

### 1. 命名
- 自定义 Hooks 必须以 `use` 开头
```tsx
const useUserInfo = () => {}
```

### 2. 依赖项
- useEffect/useCallback/useMemo **必须补全依赖**
- 禁止空依赖滥用

### 3. 禁止条件声明 Hooks
- Hooks 必须在组件顶层，不能放在 if/for/循环里

## 5. 样式规范

### 1. 方案
- 推荐：优先使用Tailwind CSS，复杂样式逻辑，嵌套等使用css modules
- 禁止：行内样式 `style={{}}` 滥用（仅动态样式可用）

### 2. 类名
- 短横线命名 `btn-primary`、`card-header`

## 6. 代码格式（Prettier）

```json
{
  "printWidth": 100,
  "tabWidth": 2,
  "semi": true,
  "singleQuote": true,
  "trailingComma": "es5",
  "arrowParens": "always"
}
```

## 7. 注释规范

- 文件顶部：文件用途、作者、创建时间（可选）
- 函数/复杂逻辑：JSDoc 注释
- 禁止无意义注释
```tsx
/**
 * 获取用户列表
 * @param page 页码
 * @param size 每页条数
 */
const fetchUserList = async (page: number, size: number) => {}
```

## 8. 生成的代码存放位置

- 对于api接口相关的代码(包括接口入参类型和返回类型定义)，存放位置，请询问用户确认
- 对于业务组件相关的代码，优先放在当前页面组件所在目录下的`components`目录下，是否移动到项目全局公共业务组件目录下(src/components)，请询问用户确认
- 页面级别的代码，存放位置优先放在pages目录下
- 工具函数，优先存放位置utils/index.ts
- 如果在生成页面级别(或者组件级别)的代码时，抽离出来了hooks，优先存放在当前页面级别(或者组件级别)代码所在的目录的hooks目录下，是否要移动到项目全局的hooks目录下，请询问用户确认

## 9. UI库的使用策略

优先使用`ant design`里的UI组件，具体规范如下：

1. 必须使用 Ant Design 5.x 组件，禁止使用原生 div/button/input 等替代可直接用 antd 组件的场景。
2. 所有布局、表单、表格、弹窗、菜单、标签、卡片、步骤、分页、下拉、日期选择等，必须精准匹配 antd 对应组件。
3. 组件结构必须与 UI 截图像素级对齐：
   - 间距、对齐、排版用 antd 的 Space、Row/Col、Flex、Typography
   - 表单必须用 Form + Form.Item + 对应控件
   - 列表/卡片用 List / Card
   - 按钮严格使用 Button 并匹配 type、size、danger、ghost
4. 必须写完整 TS 类型，包括 Props、接口返回值，禁止 any。
5. 样式优先使用 antd 内置属性（size/type/disable等），少写自定义 className。


UI 元素 → `Ant Design` 组件强制映射：
- 按钮 → Button
- 输入框 → Input / Input.Password / Input.Search
- 下拉选择 → Select / TreeSelect
- 多选/标签 → Checkbox / Tag
- 单选 → Radio
- 开关 → Switch
- 表单 → Form + Form.Item
- 表格 → Table 带 column 定义
- 弹窗/抽屉 → Modal / Drawer
- 提示消息 → message.success / error
- 确认框 → Modal.confirm
- 卡片面板 → Card
- 布局间距 → Space
- 栅格布局 → Row + Col
- 标题文本 → Typography.Title / Text / Paragraph
- 步骤条 → Steps
- 标签页 → Tabs
- 面包屑 → Breadcrumb
- 分页 → Pagination
- 上传 → Upload
- 日期选择 → DatePicker
- 进度条 → Progress
- 空状态 → Empty


如果找不到对应的`Ant Design`组件，请询问用户是否使用其他UI组件库


## 10. 禁止行为（红线规则）
1. 禁止 `any`
2. 禁止类组件
3. 禁止嵌套多层 JSX 逻辑
4. 禁止未定义类型的 Props
5. 禁止 Hooks 放在条件语句中
6. 禁止魔法字符串/数字（抽为常量）



