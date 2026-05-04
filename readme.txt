# Streamlit + LangChain 构建 RAG 智能问答系统

基于 **Streamlit** + **LangChain** + **通义千问（DashScope）** 实现的本地知识库智能问答系统，支持文档上传、自动切分、向量存储、检索增强生成，可快速搭建企业/个人专属 AI 问答助手。

## 功能特性
- 📄 支持上传 .md / .txt 文档
- 🔪 智能文本分块（RecursiveCharacterTextSplitter）
- 🧠 通义千问向量模型（text-embedding-v3）
- 🗂️ 基于 Chroma 向量数据库
- 🤖 大模型检索问答（RAG 架构）
- 🌊 流式输出回答
- 🎨 简洁易用的 Web 界面（Streamlit）

## 技术栈
- **前端界面**：Streamlit
- **大模型框架**：LangChain
- **Embedding 模型**：DashScope text-embedding-v3
- **LLM 模型**：通义千问 qwen-turbo / qwen-plus
- **向量数据库**：Chroma
- **文档处理**：Unstructured

## 使用方法
1. 配置 .env 文件，添加 DASHSCOPE_API_KEY
2. 安装依赖：pip install -r requirements.txt
3. 启动项目：streamlit run 02_streamlit_app.py