# Python 自动化与 AI 应用 · 作品集

独立开发者作品集：27 个可运行 Demo（全部实测、带输出与截图），覆盖 AI 应用、自动化采集、文档/数据处理与后端开发。

服务页：https://wangchengxuanjunhui.github.io/anchen-docs/

## 可承接的服务

| 方向 | 内容 | 代表 Demo | 参考价 |
|---|---|---|---|
| AI 应用 | RAG 知识库问答、混合检索评估（Recall@K/MRR）、GraphRAG 多跳问答、工具调用 Agent、MCP 工具服务器、LLM 提示词评测、本地 LLM 部署、PII 脱敏与注入防护 | rag / rag_eval / graphrag / agent / mcp_server / llm_eval / local_llm / pii_guard | ¥400–800 / 项 |
| 自动化 | Playwright 登录/分页采集、表单自动化、电商价格监控告警、批量文件处理、FFmpeg 视频管线 | playwright_pro / automation / scraper / ecommerce_monitor / video_pipeline | ¥150–500 / 项 |
| 文档与数据 | PDF 合同字段/表格抽取与校验、发票与报告 DOCX+PDF 批量生成、Excel/CSV 清洗合并、图表报告、Streamlit 看板 | doc_parse / pdf_extract / docgen / excel / charts / pipeline / streamlit | ¥80–400 / 项 |
| 数据分析与建模 | 时序异常检测与预测、MILP 排班优化、A/B 实验统计分析、SVD 推荐系统、ETF 动量回测、OpenCV 缺陷检测 | anomaly / opt / ab_test / recsys / quant / cv | ¥300–800 / 项 |
| 后端 | FastAPI JWT 生产级后端、REST API、SQLite/PostgreSQL、任务 API | fastapi_pro / fastapi | ¥400–800 / 项 |
| 文档与安全培训 | PPT/Word 排版、安全培训课件、应急预案、题库、Excel 报表自动化 | 见 服务页 | 按件报价 |

> 以上为参考起价，按需求复杂度与交付周期确认；可先做小里程碑验收再继续。

## 交付流程

1. 需求沟通：确认目标、输入数据/接口、交付格式与运行环境。
2. 方案与报价：给出字段/接口/交付清单与里程碑。
3. 开发与验收：先做可运行 Demo 验证，再交付完整项目。
4. 交付物：源码 + 示例数据 + 测试输出 + README + 部署说明。
5. 售后：2 次免费修改（非需求变更），支持二次开发与长期维护。

## 27 个可运行 Demo（均含源码、示例数据与实测输出）

### 基础与业务
1. `rag_demo` —— AI RAG 文档问答助手：TF-IDF 检索 + OpenAI/DeepSeek 兼容接口
2. `pdf_extract_demo` —— PDF 合同字段抽取管线：PyMuPDF + 正则 + Excel
3. `pipeline_demo` —— Python 数据管线与看板：清洗、聚合写 SQLite、趋势图
4. `fastapi_demo` —— FastAPI 任务管理 API：CRUD + Pydantic + Token 鉴权
5. `excel_demo` —— Excel/CSV 清洗合并：去重、补缺、日期标准化、月度区域汇总
6. `scraper_demo` —— 公开列表页采集：解析标题/链接/价格/评分并导出 CSV
7. `charts_demo` —— 数据图表与摘要报告：趋势图 + 关键结论
8. `automation_demo` —— Playwright 表单自动化：填写、选择、勾选、提交与截图

### 高技术含量
9. `agent_demo` —— 本地 LLM 工具调用 Agent：三工具循环，实测 3 步调用生成中文报告
10. `rag_eval_demo` —— 混合检索 RAG 评估：TF-IDF/BM25/加权融合，Recall@1/3 与 MRR
11. `local_llm_demo` —— 本地 LLM 部署自检：Ollama 健康检查 + OpenAI 兼容接口
12. `doc_parse_demo` —— PDF 合同表格抽取与校验：5/5 通过，导出 Excel/JSON
13. `anomaly_demo` —— 时序异常检测与预测：IsolationForest F1=0.86 vs Z-score 0.71，Holt-Winters 预测 14 天
14. `cv_demo` —— OpenCV 缺陷检测与计数：20 张合成图 100% 匹配
15. `playwright_pro_demo` —— Playwright 登录+分页采集：36 行订单导出 CSV+SQLite，金额合计 14922
16. `fastapi_pro_demo` —— FastAPI 生产级后端：SQLite + HMAC-JWT + 订单 CRUD，7 项测试全部通过
17. `mcp_demo` —— MCP 工具服务器：JSON-RPC 2.0 stdio，5 项协议测试通过
18. `opt_demo` —— MILP 排班优化：6 人×7 天×3 班，最优成本 37.75
19. `ab_test_demo` —— A/B 实验统计分析：两比例 z 检验 p=0.0014，95% CI，贝叶斯后验
20. `video_pipeline_demo` —— FFmpeg 视频自动化：合成 MP4、字幕烧录、ffprobe 报告、关键帧
21. `graphrag_demo` —— GraphRAG 知识图谱：13 节点 13 边，5 个多跳问答全部通过
22. `llm_eval_demo` —— LLM 提示词评测：准确率 / JSON 合法率 / 延迟对比
23. `pii_guard_demo` —— PII 脱敏与注入防护：5 类 PII + 4 类注入检测，10 条测试全部通过
24. `recsys_demo` —— 推荐系统 SVD 协同过滤：Recall@10 0.153 → 0.563
25. `docgen_demo` —— 发票与报告批量生成：8 份 DOCX+PDF，金额校验 8/8 通过
26. `quant_demo` —— ETF 动量策略回测：2018–2025，样本外年化 3.71%、夏普 0.36、最大回撤 -11.45%
27. `ecommerce_monitor_demo` —— 电商价格监控告警：SQLite 历史 + 6 类事件（降价/涨价/缺货/新品/下架）

## 技术栈

Python 3、Playwright、FastAPI、SQLite/PostgreSQL、pandas/numpy、scikit-learn、statsmodels、PyMuPDF、python-docx、openpyxl、OpenCV、Streamlit、FFmpeg、Ollama/OpenAI 兼容接口、MCP、Docker Compose、Git。

## 联系

- 微信：wcx15905213607
- 服务页：https://wangchengxuanjunhui.github.io/anchen-docs/
- GitHub：https://github.com/wangchengxuanjunhui
