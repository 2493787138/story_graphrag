使用graphrag创建一个项目
修改返回为chinese，在prompts/extract_claims 3. Return output in Chinese处
修改APIkey,在项目的隐藏文件.env中修改APIKEY和模型配置等，或直接在settings.yaml中配置

建立索引：
graphrag index --root .
需要注意文档为txt文档，并发数配置等

提问
graphrag query --root . --method local --query "陈姐是谁？"