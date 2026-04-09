# 搜索列表页开发流程

强制约束：必须按照步骤顺序严格执行，每一步中要求询问用户的问题，一定要执行询问，不能自行决定跳过步骤

1. 代码生成必须严格遵守[代码生成规范](references/code-specification.md)，图标类代码生成必须严格遵守[图标类代码生成规范](references/icons-specification.md)，通过截图生成代码必须严格遵守[图片转代码规范](references/pic-to-code.md)
2. 搜索列表页代码生成必须严格遵守下文的搜索列表页的开发规范
3. 必须询问用户是否需要通过粘贴截图来生成代码，如果需要，则让用户在Agent对话框中粘贴截图，用户粘贴截图后进入第5步，否则进入第4步
4. 询问用户需要开发的搜索列表页的功能需求，用户输入功能需求后进入第6步
5. 根据截图，必须严格按照[图片解析规范](references/pic-analysis.md)进行图片解析，解析完后给出UI页面结构
6. 根据UI页面结构和功能需求，给出大概实现思路
7. 必须询问用户列表对应的接口的详细信息，让用户输入接口的详细信息，用户输入后进入第8步
8. 根据数据接口详细信息，分析给出数据结构，必须询问接口相关的代码写入哪个文件，等待用户输入文件路径后，开始生成接口相关的代码，禁止修改接口url，然后进入第9步
9. 必须询问用户列表的每一列分别对应数据接口的什么字段, 期望回答格式: 列名1=字段名1;列名2=字段名2，记录用户输入的字段映射关系
10. 必须询问用户哪些列需要排序功能，记录用户提供的排序字段
11. 必须询问用户哪些列需要筛选功能，如果用户提供了筛选字段，根据用户的回答，按顺序对每个字段都询问用户该字段对应的筛选项是单选还是多选，接着继续询问用户单选的选项有哪些，多选的选项有哪些，选项期望回答的格式：label1=value1;label2=value2，记录用户的回答
12. 必须检查列的渲染逻辑，如果列对应的字段是与状态相关，则询问用户该状态字段是否使用ant design的Tag组件进行渲染，如果需要使用，则询问用户该状态字段的每一个状态值分别对应Tag组件的什么color属性值，记录用户的回答
13. 如果存在搜索框，则必须询问用户搜索框关联的字段名称是什么，记录用户的回答
14. 必须询问用户是否要调整操作列，如果用户回答是，进入第15步，否则，进入第18步
15. 必须询问用户操作列是展示成文字型，还是图标型，如果用户回答是文字型，进入第17步，如果回答的是图标型，进入第16步
16. 必须询问用户是否需要使用Antd的Popover组件包裹图标，记录用户的回答
17. 必须询问用户操作列包含哪些操作项，提供用户的选项包括：查看|刷新|下载|删除, 记录用户的回答
18. 必须询问用户是否要调整每一列的宽度，如果用户选择了不调整，则将column的width去掉，如果用户选择调整，则让用户提供具体的说明，例如：列名=width值,列名=width值，记录用户的回答
19. 根据前面的步骤，列出用户的回答，然后严格按照用户的回答，开始生成代码



# 搜索列表页的开发规范

## 状态规范

1. 定义一个状态变量与列表数据接口请求入参相关联，例如: queryParams，queryParams对象中包含了pageNum(当前页码)、pageSize(当前分页大小)、sortBy(排序字段)、sortOrder(降序/升序)

示例如下：

```ts
const [queryParams, setQueryParams] = useState<{
    pageNum: number;
    pageSize: number;
    sortBy?: string;
    sortOrder?: 'asc' | 'desc';
  }>({
    pageNum: 1,
    pageSize: 20,
  });

```

2. 定义一个状态变量与列表数据接口请求返回的数据相关联，与Table的dataSource绑定，例如: tableData
3. 定义一个状态变量，与Table的loading属性相关联

## 状态关联，状态变化与列表数据请求联动

### 状态关联

1. Table组件的pagination属性的当前页属性关联queryParams.pageNum，分页大小属性关联queryParams.pageSize，onChange回调中修改queryParams
2. Table组件的onChange回调中，处理column排序和column筛选相关的逻辑，修改queryParams


### 状态变化与列表数据请求联动

当状态(queryParams)的值有任何变化时，应该重新触发列表数据请求，代码示例如下：

```ts

import React, { useState, useEffect } from 'react';
import { Table } from 'antd';
import type { TableProps } from 'antd';
import { getData, T } from '{api接口路径}';
export function Demo() {
  const [isTableLoading, setIsTableLoading] = useState(false);
  const [tableData, setTableData] = useState<{
    data: Array<T>,
    total: number
  }>();
  const [queryParams, setQueryParams] = useState<{
    pageNum: number;
    pageSize: number;
    sortBy?: string;
    sortOrder?: 'asc' | 'desc';
    [propName: string]?: any
  }>({
    pageNum: 1,
    pageSize: 20,
  });

  const columns: TableProps<T>['columns'] = [
    {
      title: '姓名',
      dataIndex: 'name',
      key: 'name',
      filters: [
        {
          text: '张三',
          value: '张三',
        },
        {
          text: '李四',
          value: '李四',
        },
      ],
      filterMultiple: true
    },
    {
      title: '年龄',
      dataIndex: 'age',
      key: 'age',
      sorter: true,
    },
  ];

  useEffect(() => {
    getData(queryParams).then(res => {
      setTableData(res?.data);
    })
  }, [queryParams]);

   const onTableChange: TableProps<T>['onChange'] = (
    pagination,
    filters,
    sorter,
    extra,
  ) => {
    const { action } = extra;
    if (action === 'sort' && !Array.isArray(sorter)) {
      let newQueryParams = {
        ...queryParams,
        pageNum: 1,
        sortBy: sorter.columnKey,
        sortOrder: sorter.columnKey ? (sorter.order === 'ascend' ? 'asc' : 'desc') : undefined,
      };
      setQueryParams(newQueryParams);
    } else if (action === 'filter') {
      setQueryParams({
        ...queryParams,
        pageNum: 1,
        parseStatus: filters?.parseStatus?.[0],
      });
    }
  };

  return (
    <Table
      loading={isTableLoading}
      dataSource={tableData?.data || []}
      columns={columns}
      onChange={onChange}
      pagination={{
        total: tableData?.total,
        pageSize: queryParams.pageSize,
        current: queryParams.pageNum,
        showSizeChanger: true,
        pageSizeOptions: ['20', '50', '100'],
        onShowSizeChange: (current, size) => {
          setQueryParams({
            ...queryParams,
            pageSize: size,
          });
        },
        onChange: (page, pageSize) => {
          setQueryParams({
            ...queryParams,
            pageNum: page,
            pageSize,
          });
        },
      }}
    />
  );

}


```
