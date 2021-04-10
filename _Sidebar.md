## paper表
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| paper_id（主键） | varchar | 论文的id |
| title | varchar | 论文标题 |
| abstract_content | TEXT | 论文摘要内容 |
| pdf_url | varchar | PDF地址 |
| date | Date | 论文日期 |

## paper-author表

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| paper_id | varchar | 论文id |
| author_name | varchar | 作者id |
| record_id | bigint | 主键 |