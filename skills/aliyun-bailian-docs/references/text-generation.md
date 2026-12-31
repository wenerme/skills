# 概述

> 文本生成模型根据自然语言提示词（Prompt）生成连贯、上下文相关的文本，支持聊天机器人、内容创作、文档摘要和代码生成等场景。



## 快速开始 <span id="bfae0adf88aa2" />

将 [API Key](get-api-key.md) 存入环境变量 `DASHSCOPE_API_KEY`，用对应的业务空间 ID 替换 `{WorkspaceId}`。

<Tabs>
  <Tab title="Responses">
    <CodeGroup dropdown>
      ```python {8,10,12} title="Python" wrap
      import os
      from openai import OpenAI

      client = OpenAI(
          api_key=os.environ["DASHSCOPE_API_KEY"],
          base_url="https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/compatible-mode/v1",
      )
      response = client.responses.create(
          model="qwen4-max",
          input="用一句话解释彩虹是怎么形成的。",
      )
      print(response.output_text)
      ```

      ```javascript {7,9,11} title="Node.js" wrap
      import OpenAI from "openai";

      const client = new OpenAI({
        apiKey: process.env.DASHSCOPE_API_KEY,
        baseURL: "https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/compatible-mode/v1",
      });
      const response = await client.responses.create({
        model: "qwen4-max",
        input: "用一句话解释彩虹是怎么形成的。",
      });
      console.log(response.output_text);
      ```

      ```java {18,20,25} title="Java" expandable wrap
      import com.openai.client.OpenAIClient;
      import com.openai.client.okhttp.OpenAIOkHttpClient;
      import com.openai.models.responses.Response;
      import com.openai.models.responses.ResponseCreateParams;
      import com.openai.models.responses.ResponseOutputItem;
      import com.openai.models.responses.ResponseOutputMessage;

      public class Main {
          public static void main(String[] args) {
              OpenAIClient client = OpenAIOkHttpClient.builder()
                  .apiKey(System.getenv("DASHSCOPE_API_KEY"))
                  .baseUrl("https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/compatible-mode/v1")
                  .build();

              try {
                  ResponseCreateParams params = ResponseCreateParams.builder()
                      .model("qwen4-max")
                      .input("用一句话解释彩虹是怎么形成的。")
                      .build();
                  Response response = client.responses().create(params);
                  for (ResponseOutputItem item : response.output()) {
                      if (!item.isMessage()) continue;
                      for (ResponseOutputMessage.Content part : item.asMessage().content()) {
                          if (part.isOutputText()) {
                              System.out.print(part.asOutputText().text());
                          }
                      }
                  }
                  System.out.println();
              } finally {
                  client.close();
              }
          }
      }
      ```

      ```go {19,21,26} title="Go" expandable wrap
      package main

      import (
          "context"
          "fmt"
          "log"
          "os"

          "github.com/openai/openai-go/v3"
          "github.com/openai/openai-go/v3/option"
          "github.com/openai/openai-go/v3/responses"
      )

      func main() {
          client := openai.NewClient(
              option.WithAPIKey(os.Getenv("DASHSCOPE_API_KEY")),
              option.WithBaseURL("https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/compatible-mode/v1"),
          )
          response, err := client.Responses.New(context.Background(), responses.ResponseNewParams{
              Model: "qwen4-max",
              Input: responses.ResponseNewParamsInputUnion{OfString: openai.String("用一句话解释彩虹是怎么形成的。")},
          })
          if err != nil {
              log.Fatal(err)
          }
          fmt.Println(response.OutputText())
      }
      ```

      ```csharp {11,15,27} title="C# (HTTP)" expandable wrap
      using System;
      using System.Net.Http;
      using System.Net.Http.Headers;
      using System.Net.Http.Json;
      using System.Text.Json;

      using var client = new HttpClient();
      client.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue(
          "Bearer", Environment.GetEnvironmentVariable("DASHSCOPE_API_KEY"));

      using var response = await client.PostAsJsonAsync(
          "https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/compatible-mode/v1/responses",
          new {
              model = "qwen4-max",
              input = "用一句话解释彩虹是怎么形成的。"
          });
      response.EnsureSuccessStatusCode();
      using var result = JsonDocument.Parse(await response.Content.ReadAsStringAsync());

      foreach (var item in result.RootElement.GetProperty("output").EnumerateArray())
      {
          if (item.GetProperty("type").GetString() != "message") continue;
          foreach (var part in item.GetProperty("content").EnumerateArray())
          {
              if (part.GetProperty("type").GetString() == "output_text")
              {
                  Console.Write(part.GetProperty("text").GetString());
              }
          }
      }
      Console.WriteLine();
      ```

      ```php {2,13,26} title="PHP (HTTP)" expandable wrap
      <?php
      $ch = curl_init("https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/compatible-mode/v1/responses");
      curl_setopt_array($ch, [
          CURLOPT_POST => true,
          CURLOPT_RETURNTRANSFER => true,
          CURLOPT_FAILONERROR => true,
          CURLOPT_HTTPHEADER => [
              "Authorization: Bearer " . getenv("DASHSCOPE_API_KEY"),
              "Content-Type: application/json"
          ],
          CURLOPT_POSTFIELDS => json_encode([
              "model" => "qwen4-max",
              "input" => "用一句话解释彩虹是怎么形成的。"
          ], JSON_THROW_ON_ERROR)
      ]);
      $body = curl_exec($ch);
      if ($body === false) {
          throw new RuntimeException(curl_error($ch));
      }

      $response = json_decode($body, true, 512, JSON_THROW_ON_ERROR);
      foreach ($response["output"] as $item) {
          if ($item["type"] !== "message") continue;
          foreach ($item["content"] as $part) {
              if ($part["type"] === "output_text") {
                  echo $part["text"];
              }
          }
      }
      echo PHP_EOL;
      ```

      ```bash {1,6} title="curl" wrap
      curl "https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/compatible-mode/v1/responses" \
        -H "Authorization: Bearer $DASHSCOPE_API_KEY" \
        -H "Content-Type: application/json" \
        -d '{
          "model": "qwen4-max",
          "input": "用一句话解释彩虹是怎么形成的。"
        }'
      ```
    </CodeGroup>

    <span id="5fa4b3d7ef0ow" />

    <span id="91c9e63343hr4" />

    <span id="7961764bcb91l" />

    <span id="ff0861c14ex1w" />

    <span id="09d0656a4eezt" />

    <span id="cf710264f1l64" />

    <span id="717ed54c81gm3" />

    <span id="responses-api-python-result-h4" />

    ```plaintext wrap title="模型回复示例"
    阳光射入空中的雨滴时发生折射、在滴内背面反射后再折射出来，由于不同颜色的光偏折角度略有差异而被分散开来，就在天空中形成了七彩的圆弧。
    ```

    <span id="responses-api-curl-result-h4" />

    <Accordion title="查看 HTTP 响应和 Token 用量">
      示例中的 ID 已脱敏，思考内容用 `...` 代替。

      ```json {24,25,31,44} expandable wrap title="HTTP 响应示例"
      {
        "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
        "model": "qwen4-max",
        "status": "completed",
        "output": [
          {
            "id": "rs_xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxx1",
            "summary": [],
            "type": "reasoning",
            "content": [
              {
                "text": "...",
                "type": "reasoning_text"
              }
            ],
            "encrypted_content": null,
            "status": "completed"
          },
          {
            "id": "msg_xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxx2",
            "content": [
              {
                "annotations": [],
                "text": "阳光射入空中的雨滴时发生折射、在滴内背面反射后再折射出来，由于不同颜色的光偏折角度略有差异而被分散开来，就在天空中形成了七彩的圆弧。",
                "type": "output_text",
                "logprobs": []
              }
            ],
            "role": "assistant",
            "status": "completed",
            "type": "message"
          }
        ],
        "usage": {
          "input_tokens": 65,
          "input_tokens_details": {
            "cached_tokens": 0,
            "cache_write_tokens": 0
          },
          "output_tokens": 118,
          "output_tokens_details": {
            "reasoning_tokens": 77
          },
          "total_tokens": 183
        },
        "created_at": 1798705175,
        "error": null,
        "incomplete_details": null,
        "instructions": null,
        "metadata": {},
        "object": "response",
        "parallel_tool_calls": true,
        "temperature": 1.0,
        "tool_choice": "auto",
        "tools": [],
        "top_p": 1.0,
        "background": false,
        "conversation": null,
        "max_output_tokens": null,
        "max_tool_calls": null,
        "previous_response_id": null,
        "prompt": null,
        "prompt_cache_key": null,
        "prompt_cache_retention": null,
        "reasoning": null,
        "safety_identifier": null,
        "service_tier": "default",
        "text": {
          "format": {
            "type": "text"
          },
          "verbosity": null
        },
        "top_logprobs": 0,
        "truncation": null,
        "user": null,
        "completed_at": 1798705177,
        "frequency_penalty": 0.0,
        "presence_penalty": 0.0,
        "store": true,
        "moderation": null,
        "billing": null,
        "tool_usage": {}
      }
      ```
    </Accordion>
  </Tab>

  <Tab title="DashScope">
    <Tip>
      在 DashScope API 中，模型的接口类型由输入模态决定：输入模态仅含文本的模型使用文本接口，输入模态包含图片或视频的模型使用多模态接口，即使只传入文本也需要使用多模态接口。请以[文本生成模型列表](/zh/model-studio/model-list-text-generation)中各模型页的“输入模态”为准；用错接口会提示 `url error` 错误。如需传入图片或视频，请参见[图像与视频理解](/zh/model-studio/vision)。
    </Tip>

    <Tabs>
      <Tab title="多模态接口">
        <div className="tg-dashscope">
          <div className="rkb-code-group" style={{ "--rkb-code-max-height": "min(60vh, 520px)" }}>
            <div className="rkb-code-toolbar">
              <span className="rkb-code-title">请求示例</span>

              <select className="rkb-code-select" id="dashscope-multimodal-language" aria-label="DashScope · 多模态接口 请求示例语言" defaultValue="1">
                <option value="1">Python</option>
                <option value="2">Java</option>
                <option value="3" className="tg-json">curl</option>
              </select>
            </div>

            <div className="rkb-code-panels">
              <div className="rkb-code-panel">
                ```python wrap
                import os
                import dashscope
                from dashscope import DashScopeError

                # 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
                client = dashscope.Client(
                    # 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                    # 若没有配置环境变量，请用阿里云百炼API Key将下行替换为：api_key = "sk-xxx",
                    api_key=os.getenv("DASHSCOPE_API_KEY"),
                    workspace="{WorkspaceId}",
                    region="cn-beijing",
                )
                messages = [
                    {"role": "system", "content": [{"text": "You are a helpful assistant."}]},
                    {"role": "user", "content": [{"text": "你是谁？"}]},
                ]
                try:
                    response = client.multimodal.chat.create(
                        model="qwen4-max",  # 可按需更换为其他多模态模型
                        messages=messages,
                    )
                    print(response.output_text)
                    # 如需查看完整响应，请取消下列注释
                    # print(response.model_dump_json(indent=2))
                except DashScopeError as e:
                    print(f"HTTP返回码：{e.status_code}")
                    print(f"错误码：{e.code}")
                    print(f"错误信息：{e.message}")
                    print("请参考文档：https://help.aliyun.com/zh/model-studio/developer-reference/error-code")
                ```
              </div>

              <div className="rkb-code-panel">
                ```java wrap
                // Main.java (DashScope Java SDK 2.x)
                import java.util.Arrays;
                import java.util.Collections;
                import com.alibaba.dashscope.aigc.multimodalconversation.MultiModalConversation;
                import com.alibaba.dashscope.aigc.multimodalconversation.MultiModalConversationParam;
                import com.alibaba.dashscope.aigc.multimodalconversation.MultiModalConversationResult;
                import com.alibaba.dashscope.common.MultiModalMessage;
                import com.alibaba.dashscope.common.Role;
                import com.alibaba.dashscope.exception.ApiException;
                import com.alibaba.dashscope.exception.NoApiKeyException;
                import com.alibaba.dashscope.exception.UploadFileException;
                import com.alibaba.dashscope.utils.Constants;

                public class Main {
                    // 以下为华北2（北京）地域的URL，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的URL不同。
                    static {Constants.baseHttpApiUrl="https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1";}

                    public static void main(String[] args) {
                        MultiModalConversation conv = new MultiModalConversation();
                        MultiModalMessage systemMsg = MultiModalMessage.builder()
                                .role(Role.SYSTEM.getValue())
                                .content(Arrays.asList(Collections.singletonMap("text", "You are a helpful assistant.")))
                                .build();
                        MultiModalMessage userMsg = MultiModalMessage.builder()
                                .role(Role.USER.getValue())
                                .content(Arrays.asList(Collections.singletonMap("text", "你是谁？")))
                                .build();
                        MultiModalConversationParam param = MultiModalConversationParam.builder()
                                // 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                                // 若没有配置环境变量，请用百炼API Key将下行替换为：.apiKey("sk-xxx")
                                .apiKey(System.getenv("DASHSCOPE_API_KEY"))
                                .model("qwen4-max")  // 可按需更换为其他多模态模型
                                .messages(Arrays.asList(systemMsg, userMsg))
                                .build();
                        try {
                            MultiModalConversationResult result = conv.call(param);
                            System.out.println(result.getOutput().getChoices().get(0).getMessage().getContent().get(0).get("text"));
                        } catch (ApiException | NoApiKeyException | UploadFileException e) {
                            System.out.println(e.getMessage());
                        }
                        System.exit(0);
                    }
                }
                ```
              </div>

              <div className="rkb-code-panel">
                ```bash wrap
                # 以下为华北2（北京）地域的URL，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的URL不同。
                curl -X POST https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1/services/aigc/multimodal-generation/generation \
                -H "Authorization: Bearer $DASHSCOPE_API_KEY" \
                -H "Content-Type: application/json" \
                -d '{
                    "model": "qwen4-max",
                    "input": {
                        "messages": [
                            {
                                "role": "system",
                                "content": [{"text": "You are a helpful assistant."}]
                            },
                            {
                                "role": "user",
                                "content": [{"text": "你是谁？"}]
                            }
                        ]
                    }
                }'
                ```
              </div>
            </div>
          </div>

          <div className="tg-result">
            #### 返回结果 <span id="dashscope-multimodal-python-result" /> <span id="dashscope-multimodal-java-result" /> <span id="dashscope-multimodal-curl-result" />

            <div className="tg-plain-output">
              ```plaintext wrap
              我是千问（Qwen），由阿里巴巴集团自主研发的大语言模型。我可以帮你回答问题、创作文字、分析信息、编写代码，也能进行多轮对话和长文档理解。有什么我可以帮你的吗？
              ```
            </div>

            <div className="tg-json-output">
              ```json wrap
              {
                  "output": {
                      "choices": [
                          {
                              "finish_reason": "stop",
                              "message": {
                                  "role": "assistant",
                                  "content": [
                                      {
                                          "text": "我是千问（Qwen），由阿里巴巴集团自主研发的大语言模型。我可以帮你回答问题、创作文字、分析信息、编写代码，也能进行多轮对话和长文档理解。有什么我可以帮你的吗？"
                                      }
                                  ],
                                  "reasoning_content": "..."
                              },
                              "index": 0
                          }
                      ]
                  },
                  "usage": {
                      "input_tokens": 35,
                      "output_tokens": 84,
                      "total_tokens": 119,
                      "input_tokens_details": {
                          "text_tokens": 35
                      },
                      "output_tokens_details": {
                          "reasoning_tokens": 38
                      },
                      "prompt_tokens_details": {
                          "cached_tokens": 0
                      }
                  },
                  "request_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
              }
              ```
            </div>
          </div>
        </div>
      </Tab>

      <Tab title="文本接口">
        <div className="tg-dashscope">
          <div className="rkb-code-group" style={{ "--rkb-code-max-height": "min(60vh, 520px)" }}>
            <div className="rkb-code-toolbar">
              <span className="rkb-code-title">请求示例</span>

              <select className="rkb-code-select" id="dashscope-text-language" aria-label="DashScope · 文本接口 请求示例语言" defaultValue="1">
                <option value="1">Python</option>
                <option value="2">Java</option>
                <option value="3">Node.js（HTTP）</option>
                <option value="4">Go（HTTP）</option>
                <option value="5" className="tg-json">C#（HTTP）</option>
                <option value="6">PHP（HTTP）</option>
                <option value="7" className="tg-json tg-curl">curl</option>
                <option value="8" className="tg-cli">dashscope CLI</option>
              </select>
            </div>

            <div className="rkb-code-panels">
              <div className="rkb-code-panel">
                ```python wrap
                import os
                import dashscope
                from dashscope import DashScopeError

                # 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
                client = dashscope.Client(
                    # 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                    # 若没有配置环境变量，请用阿里云百炼API Key将下行替换为：api_key = "sk-xxx",
                    api_key=os.getenv("DASHSCOPE_API_KEY"),
                    workspace="{WorkspaceId}",
                    region="cn-beijing",
                )
                messages = [
                    {"role": "system", "content": "You are a helpful assistant."},
                    {"role": "user", "content": "你是谁？"},
                ]
                try:
                    response = client.chat.completions.create(
                        model="qwen3.7-max",
                        messages=messages,
                    )
                    print(response.choices[0].message.content)
                    # 如需查看完整响应，请取消下列注释
                    # print(response.model_dump_json(indent=2))
                except DashScopeError as e:
                    print(f"HTTP返回码：{e.status_code}")
                    print(f"错误码：{e.code}")
                    print(f"错误信息：{e.message}")
                    print("请参考文档：https://help.aliyun.com/zh/model-studio/developer-reference/error-code")
                ```
              </div>

              <div className="rkb-code-panel">
                ```java wrap
                // Main.java (DashScope Java SDK 2.x)
                import java.util.Arrays;
                import java.lang.System;
                import com.alibaba.dashscope.aigc.generation.Generation;
                import com.alibaba.dashscope.aigc.generation.GenerationParam;
                import com.alibaba.dashscope.aigc.generation.GenerationResult;
                import com.alibaba.dashscope.common.Message;
                import com.alibaba.dashscope.common.Role;
                import com.alibaba.dashscope.exception.ApiException;
                import com.alibaba.dashscope.exception.InputRequiredException;
                import com.alibaba.dashscope.exception.NoApiKeyException;
                import com.alibaba.dashscope.protocol.Protocol;
                import com.alibaba.dashscope.utils.JsonUtils;

                public class Main {
                    public static GenerationResult callWithMessage() throws ApiException, NoApiKeyException, InputRequiredException {
                        // 以下为华北2（北京）地域的URL，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的URL不同。
                        Generation gen = new Generation(Protocol.HTTP.getValue(), "https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1");
                        Message systemMsg = Message.builder()
                                .role(Role.SYSTEM.getValue())
                                .content("You are a helpful assistant.")
                                .build();
                        Message userMsg = Message.builder()
                                .role(Role.USER.getValue())
                                .content("你是谁？")
                                .build();
                        GenerationParam param = GenerationParam.builder()
                                // 若没有配置环境变量，请用阿里云百炼API Key将下行替换为：.apiKey("sk-xxx")
                                // 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                                .apiKey(System.getenv("DASHSCOPE_API_KEY"))
                                .model("qwen3.7-max")
                                .messages(Arrays.asList(systemMsg, userMsg))
                                .resultFormat(GenerationParam.ResultFormat.MESSAGE)
                                .build();
                        return gen.call(param);
                    }
                    public static void main(String[] args) {
                        try {
                            GenerationResult result = callWithMessage();
                            System.out.println(result.getOutput().getChoices().get(0).getMessage().getContent());
                            // 如需查看完整响应，请取消下列注释
                            // System.out.println(JsonUtils.toJson(result));
                        } catch (ApiException | NoApiKeyException | InputRequiredException e) {
                            System.err.println("错误信息："+e.getMessage());
                            System.out.println("请参考文档：https://help.aliyun.com/zh/model-studio/developer-reference/error-code");
                        }
                    }
                }
                ```
              </div>

              <div className="rkb-code-panel">
                ```javascript wrap
                // 需要 Node.js v18+
                // 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                // 若没有配置环境变量，请用阿里云百炼API Key将下行替换为：const apiKey = "sk-xxx";
                const apiKey = process.env.DASHSCOPE_API_KEY;

                const data = {
                    model: "qwen3.7-max",
                    input: {
                        messages: [
                            {
                                role: "system",
                                content: "You are a helpful assistant."
                            },
                            {
                                role: "user",
                                content: "你是谁？"
                            }
                        ]
                    },
                    parameters: {
                        result_format: "message"
                    }
                };

                async function callApi() {
                    try {
                        // 各地域配置不同，请根据实际地域修改
                        const response = await fetch('https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1/services/aigc/text-generation/generation', {
                            method: 'POST',
                            headers: {
                                'Authorization': `Bearer ${apiKey}`,
                                'Content-Type': 'application/json'
                            },
                            body: JSON.stringify(data)
                        });

                        const result = await response.json();
                        console.log(result.output.choices[0].message.content);
                        // 如需查看完整响应，请取消下列注释
                        // console.log(JSON.stringify(result));
                    } catch (error) {
                        // 更多错误信息，请参考文档：https://help.aliyun.com/zh/model-studio/developer-reference/error-code
                        console.error('调用失败:', error.message);
                    }
                }

                callApi();
                ```
              </div>

              <div className="rkb-code-panel">
                ```go wrap
                package main

                import (
                	"bytes"
                	"encoding/json"
                	"fmt"
                	"io"
                	"log"
                	"net/http"
                	"os"
                )

                func main() {
                	requestBody := map[string]interface{}{
                		"model": "qwen3.7-max",
                		"input": map[string]interface{}{
                			"messages": []map[string]string{
                				{
                					"role":    "system",
                					"content": "You are a helpful assistant.",
                				},
                				{
                					"role":    "user",
                					"content": "你是谁？",
                				},
                			},
                		},
                		"parameters": map[string]string{
                			"result_format": "message",
                		},
                	}

                	// 序列化为 JSON
                	jsonData, _ := json.Marshal(requestBody)

                	// 创建 HTTP 客户端和请求
                	client := &http.Client{}
                	// 各地域配置不同，请根据实际地域修改
                	req, _ := http.NewRequest("POST", "https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1/services/aigc/text-generation/generation", bytes.NewBuffer(jsonData))

                	// 设置请求头
                	apiKey := os.Getenv("DASHSCOPE_API_KEY")
                	req.Header.Set("Authorization", "Bearer "+apiKey)
                	req.Header.Set("Content-Type", "application/json")

                	// 发送请求
                	resp, err := client.Do(req)
                	if err != nil {
                		log.Fatal(err)
                	}
                	defer resp.Body.Close()

                	// 读取响应体
                	bodyText, _ := io.ReadAll(resp.Body)

                	// 解析JSON并输出content内容
                	var result map[string]interface{}
                	json.Unmarshal(bodyText, &result)
                	content := result["output"].(map[string]interface{})["choices"].([]interface{})[0].(map[string]interface{})["message"].(map[string]interface{})["content"].(string)
                	fmt.Println(content)

                	// 如需查看完整响应，请取消下列注释
                	// fmt.Printf("%s\n", bodyText)
                }
                ```
              </div>

              <div className="rkb-code-panel">
                ```csharp wrap
                using System.Net.Http.Headers;
                using System.Text;

                class Program
                {
                    private static readonly HttpClient httpClient = new HttpClient();

                    static async Task Main(string[] args)
                    {
                        // 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                        // 若没有配置环境变量，请用阿里云百炼API Key将下行替换为：string? apiKey = "sk-xxx";
                        string? apiKey = Environment.GetEnvironmentVariable("DASHSCOPE_API_KEY");
                        // 设置请求 URL 和内容
                        // 各地域配置不同，请根据实际地域修改
                        string url = "https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1/services/aigc/text-generation/generation";
                        string jsonContent = @"{
                            ""model"": ""qwen3.7-max"",
                            ""input"": {
                                ""messages"": [
                                    {
                                        ""role"": ""system"",
                                        ""content"": ""You are a helpful assistant.""
                                    },
                                    {
                                        ""role"": ""user"",
                                        ""content"": ""你是谁？""
                                    }
                                ]
                            },
                            ""parameters"": {
                                ""result_format"": ""message""
                            }
                        }";

                        // 发送请求并获取响应
                        string result = await SendPostRequestAsync(url, jsonContent, apiKey);
                        var jsonResult = System.Text.Json.JsonDocument.Parse(result);
                        var content = jsonResult.RootElement.GetProperty("output").GetProperty("choices")[0].GetProperty("message").GetProperty("content").GetString();
                        Console.WriteLine(content);
                        // 如需查看完整响应，请取消下列注释
                        // Console.WriteLine(result);
                    }

                    private static async Task<string> SendPostRequestAsync(string url, string jsonContent, string apiKey)
                    {
                        using (var content = new StringContent(jsonContent, Encoding.UTF8, "application/json"))
                        {
                            // 设置请求头
                            httpClient.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", apiKey);
                            httpClient.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));

                            // 发送请求并获取响应
                            HttpResponseMessage response = await httpClient.PostAsync(url, content);

                            // 处理响应
                            if (response.IsSuccessStatusCode)
                            {
                                return await response.Content.ReadAsStringAsync();
                            }
                            else
                            {
                                return $"请求失败: {response.StatusCode}";
                            }
                        }
                    }
                }
                ```
              </div>

              <div className="rkb-code-panel">
                ```php wrap
                <?php
                // 各地域配置不同，请根据实际地域修改
                $url = "https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1/services/aigc/text-generation/generation";
                // 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                // 若没有配置环境变量，请用阿里云百炼API Key将下行替换为：$apiKey = "sk-xxx";
                $apiKey = getenv('DASHSCOPE_API_KEY');

                $data = [
                    "model" => "qwen3.7-max",
                    "input" => [
                        "messages" => [
                            [
                                "role" => "system",
                                "content" => "You are a helpful assistant."
                            ],
                            [
                                "role" => "user",
                                "content" => "你是谁？"
                            ]
                        ]
                    ],
                    "parameters" => [
                        "result_format" => "message"
                    ]
                ];

                $jsonData = json_encode($data);

                $ch = curl_init($url);
                curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
                curl_setopt($ch, CURLOPT_POST, true);
                curl_setopt($ch, CURLOPT_POSTFIELDS, $jsonData);
                curl_setopt($ch, CURLOPT_HTTPHEADER, [
                    "Authorization: Bearer $apiKey",
                    "Content-Type: application/json"
                ]);

                $response = curl_exec($ch);
                $httpCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);

                if ($httpCode == 200) {
                    $jsonResult = json_decode($response, true);
                    $content = $jsonResult['output']['choices'][0]['message']['content'];
                    echo $content;
                    // 如需查看完整响应，请取消下列注释
                    // echo "模型响应: " . $response;
                } else {
                    echo "请求错误: " . $httpCode . " - " . $response;
                }

                curl_close($ch);
                ?>
                ```
              </div>

              <div className="rkb-code-panel">
                ```bash wrap
                # 各地域配置不同，请根据实际地域修改
                curl --location "https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1/services/aigc/text-generation/generation" \
                --header "Authorization: Bearer $DASHSCOPE_API_KEY" \
                --header "Content-Type: application/json" \
                --data '{
                    "model": "qwen3.7-max",
                    "input":{
                        "messages":[
                            {
                                "role": "system",
                                "content": "You are a helpful assistant."
                            },
                            {
                                "role": "user",
                                "content": "你是谁？"
                            }
                        ]
                    },
                    "parameters": {
                        "result_format": "message"
                    }
                }'
                ```
              </div>

              <div className="rkb-code-panel">
                ```bash wrap
                export DASHSCOPE_API_KEY="your-api-key"
                # 将 {WorkspaceId} 替换为业务空间ID，cn-beijing 替换为对应地域（新加坡: ap-southeast-1, 美东: us-east-1）
                export DASHSCOPE_HTTP_BASE_URL="https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1"
                # DashScope Python SDK 2.x 使用 dashscope1，1.x 使用 dashscope。
                dashscope1 generation create -m qwen3.7-max -p "你好"
                ```
              </div>
            </div>
          </div>

          <div className="tg-curl-notes">
            各地域的base\_url和API Key不同，详情请参见[DashScope](/zh/model-studio/qwen-api-via-dashscope)和 [获取与配置 API Key](/zh/model-studio/get-api-key)。
          </div>

          <div className="tg-result">
            #### 返回结果 <span id="6e58a015a7wn3" /> <span id="62b2a6d74bgpy" /> <span id="f672f3ddf6y7r" /> <span id="932e4104d0rq5" /> <span id="7c8036ae0b1l1" /> <span id="030a391a3a9m7" /> <span id="5da441467988h" />

            <div className="tg-plain-output">
              ```plaintext wrap
              我是通义千问，由阿里巴巴集团通义实验室自主研发的大语言模型。很高兴与你交流！有什么我可以帮你的吗？
              ```
            </div>

            <div className="tg-json-output">
              ```json wrap
              {
                  "output": {
                      "choices": [
                          {
                              "finish_reason": "stop",
                              "message": {
                                  "role": "assistant",
                                  "content": "我是通义千问，由阿里巴巴集团通义实验室自主研发的大语言模型。很高兴与你交流！有什么我可以帮你的吗？",
                                  "reasoning_content": "..."
                              }
                          }
                      ]
                  },
                  "usage": {
                      "input_tokens": 23,
                      "output_tokens": 170,
                      "total_tokens": 193,
                      "output_tokens_details": {
                          "reasoning_tokens": 140
                      },
                      "prompt_tokens_details": {
                          "cached_tokens": 0
                      }
                  },
                  "request_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
              }
              ```
            </div>
          </div>

          <div className="tg-cli-notes">
            <Tip>SDK Expert 交互式助手可按自然语言完成同样的开发与排障，见 [DashScope SDK Expert](/zh/model-studio/dashscope-sdk-expert)。</Tip>

            完整地域表见 [Base URL 总览](/zh/model-studio/base-url)。
          </div>
        </div>
      </Tab>
    </Tabs>
  </Tab>
</Tabs>

文本生成模型所需的输入可以是简单的关键词、一句话概述或更复杂的多步骤指令和上下文信息。常见应用场景：

- <strong>内容创作</strong>：生成新闻文章、商品介绍及短视频脚本。
- <strong>客户服务</strong>：构建全天候自动应答的聊天机器人，解答常见问题。
- <strong>文本翻译</strong>：支持多语言之间的快速精准翻译。
- <strong>摘要提炼</strong>：从长文、报告及邮件中提取关键信息。
- <strong>法律文档编写</strong>：生成合同模板、法律意见书的基础框架。

更多示例可以参考[文本生成样例](https://bailian.console.aliyun.com/flow-agent/plugin-market/prompt)。

## 核心概念 <span id="054c92cd93389" />

提示词（Prompt）可以是一段文本，也可以是由多条消息组成的列表。每条消息包含角色（`role`）和内容（`content`）。

- <strong>系统消息（System Message）</strong>：设定模型的角色定位、行为准则或特定任务指令。
- <strong>用户消息（User Message）</strong>：用户向模型提出的问题、指令或输入内容。
- <strong>助手消息（Assistant Message）</strong>：模型的回复内容。

## 并发调用模型 <span id="46c284865db9b" />

使用异步客户端并发发送多个独立请求，减少等待时间。

<Tabs>
  <Tab title="Responses">
    <CodeGroup dropdown>
      ```python {16,19,21} title="Python" expandable wrap
      import asyncio
      import os
      from openai import AsyncOpenAI

      async def main():
          questions = [
              "用一句话解释彩虹是怎么形成的。",
              "用一句话解释天空为什么是蓝色的。",
          ]
          async with AsyncOpenAI(
              api_key=os.environ["DASHSCOPE_API_KEY"],
              base_url="https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/compatible-mode/v1",
          ) as client:
              requests = [
                  client.responses.create(model="qwen4-max", input=question)
                  for question in questions
              ]
              responses = await asyncio.gather(*requests)
              for question, response in zip(questions, responses):
                  print(question, response.output_text)

      if __name__ == "__main__":
          asyncio.run(main())
      ```

      ```java {28,31,38} title="Java" expandable wrap
      import com.openai.client.OpenAIClientAsync;
      import com.openai.client.okhttp.OpenAIOkHttpClientAsync;
      import com.openai.models.responses.Response;
      import com.openai.models.responses.ResponseCreateParams;
      import com.openai.models.responses.ResponseOutputItem;
      import com.openai.models.responses.ResponseOutputMessage;
      import java.util.ArrayList;
      import java.util.List;
      import java.util.concurrent.CompletableFuture;

      public class Main {
          public static void main(String[] args) {
              OpenAIClientAsync client = OpenAIOkHttpClientAsync.builder()
                  .apiKey(System.getenv("DASHSCOPE_API_KEY"))
                  .baseUrl("https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/compatible-mode/v1")
                  .build();
              try {
                  String[] questions = {
                      "用一句话解释彩虹是怎么形成的。",
                      "用一句话解释天空为什么是蓝色的。"
                  };
                  List<CompletableFuture<Response>> requests = new ArrayList<>();
                  for (String question : questions) {
                      ResponseCreateParams params = ResponseCreateParams.builder()
                          .model("qwen4-max")
                          .input(question)
                          .build();
                      requests.add(client.responses().create(params));
                  }

                  CompletableFuture.allOf(requests.toArray(new CompletableFuture<?>[0])).join();
                  for (int i = 0; i < questions.length; i++) {
                      System.out.println(questions[i]);
                      for (ResponseOutputItem item : requests.get(i).join().output()) {
                          if (!item.isMessage()) continue;
                          for (ResponseOutputMessage.Content part : item.asMessage().content()) {
                              if (part.isOutputText()) {
                                  System.out.print(part.asOutputText().text());
                              }
                          }
                      }
                      System.out.println();
                  }
              } finally {
                  client.close();
              }
          }
      }
      ```
    </CodeGroup>
  </Tab>

  <Tab title="DashScope">
    ```python title="Python" expandable wrap
    # 需要 dashscope 2.0.1 及以上版本
    import asyncio
    import platform
    import os
    import dashscope

    # 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
    aclient = dashscope.AsyncClient(
        # 若没有配置环境变量，请用阿里云百炼API Key将下行替换为：api_key="sk-xxx",
        api_key=os.getenv("DASHSCOPE_API_KEY"),
        workspace="{WorkspaceId}",
        region="cn-beijing",
    )

    # 定义异步任务列表
    async def task(question):
        print(f"发送问题: {question}")
        response = await aclient.multimodal.chat.create(
            model="qwen4-max",  # 模型列表：https://help.aliyun.com/zh/model-studio/getting-started/models
            messages=[
                {"role": "system", "content": [{"text": "You are a helpful assistant."}]},
                {"role": "user", "content": [{"text": question}]},
            ],
        )
        print(f"模型回复: {response.output_text}")

    # 主异步函数
    async def main():
        questions = ["你是谁？", "你会什么？", "天气怎么样？"]
        tasks = [task(q) for q in questions]
        await asyncio.gather(*tasks)

    if __name__ == '__main__':
        # 设置事件循环策略
        if platform.system() == 'Windows':
            asyncio.set_event_loop_policy(asyncio.WindowsSelectorEventLoopPolicy())
        # 运行主协程
        asyncio.run(main(), debug=False)
    ```

    <strong>返回结果</strong>

    > 由于调用是异步的，响应的返回顺序可能与示例不同。

    ```plaintext
    发送问题: 你是谁？
    发送问题: 你会什么？
    发送问题: 天气怎么样？
    模型回复: 你好！我是千问，阿里巴巴集团旗下的通义实验室自主研发的超大规模语言模型。我可以帮助你回答问题、创作文字，比如写故事、写公文、写邮件、写剧本、逻辑推理、编程等等，还能表达观点，玩游戏等。如果你有任何问题或需要帮助，欢迎随时告诉我！
    模型回复: 您好！我目前无法实时获取天气信息。您可以告诉我您所在的城市或地区，我会尽力为您提供一些通用的天气建议或信息。或者您也可以使用天气应用查看实时天气情况。
    模型回复: 我会很多技能，比如：

    1. **回答问题**：无论是学术问题、生活常识还是专业知识，我都可以尝试帮你解答。
    2. **创作文字**：我可以写故事、公文、邮件、剧本等各类文本。
    3. **逻辑推理**：我可以帮助你解决一些逻辑推理问题，比如数学题、谜语等。
    4. **编程**：我可以提供编程帮助，包括代码编写、调试和优化。
    5. **多语言支持**：我支持多种语言，包括但不限于中文、英文、法语、西班牙语等。
    6. **观点表达**：我可以为你提供一些观点和建议，帮助你做出决策。
    7. **玩游戏**：我们可以一起玩文字游戏，比如猜谜语、成语接龙等。

    如果你有任何具体的需求或问题，欢迎告诉我，我会尽力帮助你！
    ```
  </Tab>
</Tabs>

## 构建高质量的上下文 <span id="72579a7b09f99" /> <span id="75259aaa2eoen" />

向大模型直接输入大量原始数据，会因上下文容量的限制导致成本增加与效果下降。上下文工程（Context Engineering）通过动态加载精准知识，显著提升生成质量与效率。核心技术包括：

- <strong>提示词工程（Prompt Engineering）</strong>：通过设计和优化文本指令（Prompt），可以更精确地引导模型，使其输出更符合预期的结果。若想了解更多，可参考[文生文Prompt指南](https://help.aliyun.com/zh/model-studio/prompt-engineering-guide)、阿里云百炼 [提示词模板](https://bailian.console.aliyun.com/flow-agent/plugin-market/prompt)页面。
- [检索增强生成（RAG）](https://help.aliyun.com/zh/model-studio/rag-knowledge-base)：适用于需要模型依据外部知识库（例如产品文档或技术手册）来回答问题的场景。
- [工具调用（Tool）](https://help.aliyun.com/zh/model-studio/tool-calls)：允许模型获取实时信息（如查询天气、路况）或完成特定操作（如调用API、发送邮件）。

若想系统了解，可参考[阿里云大模型高级工程师ACP认证课程](https://atomgit.com/alibabaclouddocs/aliyun_acp_learning/blob/main/%E5%A4%A7%E6%A8%A1%E5%9E%8BACP%E8%AE%A4%E8%AF%81%E6%95%99%E7%A8%8B/p2_%E6%9E%84%E9%80%A0%E5%A4%A7%E6%A8%A1%E5%9E%8B%E9%97%AE%E7%AD%94%E7%B3%BB%E7%BB%9F/2_1_%E7%94%A8%E5%A4%A7%E6%A8%A1%E5%9E%8B%E6%9E%84%E5%BB%BA%E6%96%B0%E4%BA%BA%E7%AD%94%E7%96%91%E6%9C%BA%E5%99%A8%E4%BA%BA.ipynb)。

## 更多功能 <span id="a909c8077fkxl" />

上文介绍了基础的交互方式。针对更复杂的场景，可参考：

- [多轮对话](https://help.aliyun.com/zh/model-studio/multi-round-conversation)：适用于追问、信息采集等需要连续交流的场景。
- [流式输出](https://help.aliyun.com/zh/model-studio/stream)：适用于聊天机器人、实时代码生成等需要即时响应的场景，可以提升用户体验，并避免因响应时间过长导致的超时。
- [深度思考](https://help.aliyun.com/zh/model-studio/deep-thinking)：适用于复杂推理、策略分析等需要更高质量、更具条理的深度回答的场景。
- [结构化输出](qwen-structured-output.md)：当需要模型按稳定的JSON格式回复，以便于程序调用或数据解析时使用。
- [前缀续写](https://help.aliyun.com/zh/model-studio/partial-mode)：适用于代码补全、长文写作等需要模型接续已有文本的场景。

## 在审计日志中关联业务标识 <span id="h2-custom-data" />

通过原生 API 调用模型时，同样可在请求头 `X-DashScope-Custom-Data` 中传入业务标识（如订单关联标识、业务请求 ID 或链路 ID）。该标识会原样写入本次调用的审计日志（`extras.custom_data` 字段），用于将业务请求与模型调用关联起来。将 `{WorkspaceId}` 替换为您的业务空间 ID。

```bash
curl --request POST 'https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1/services/aigc/multimodal-generation/generation' \
  --header "Authorization: Bearer $DASHSCOPE_API_KEY" \
  --header 'Content-Type: application/json' \
  --header 'X-DashScope-Custom-Data: order-20261028-001' \
  --data '{
    "model": "qwen4-max",
    "input": {
      "messages": [
        {"role": "user", "content": [{"text": "你好"}]}
      ]
    }
  }'
```

该请求头的值最多保留前 512 个字符，建议使用 ASCII 字符，请勿传入 AccessKey、API Key、Token、密码、手机号等敏感信息。在审计日志中核对业务标识的方法与完整使用限制，请参见[自定义业务标识最佳实践](https://help.aliyun.com/zh/model-studio/model-log#h2-al-custom-data)。

## API 参考 <span id="8202e9793agxx" />

[Responses API](qwen-api-via-openai-responses.md) · [Messages API](anthropic-api-messages.md) · [DashScope API](qwen-api-via-dashscope.md) · [迁移到 Responses API](https://help.aliyun.com/zh/model-studio/migrate-to-responses)

## 常见问题 <span id="1fbcd10284jea" />

### Q：为什么输入Token数比我发送的文本Token数多？ <span id="e710782c79xqy" />

A：在处理对话时，系统会使用对话模板（Chat Template）对输入的原始文本进行包装，添加角色标识、消息边界等控制标记。这些由系统添加的标记同样会计入Token。

例如，向qwen3.8-max发送消息`{"role": "user", "content": "你好"}`，“你好” 在分词（Tokenize）后仅对应 1 个 Token，但系统处理时，实际输入完整文本为`<|im_start|>user\n你好<|im_end|>\n<|im_start|>assistant\n<think>`，分词后总Token数会增加到11个。

### Q：[网页端千问](https://tongyi.aliyun.com/qianwen/)和千问API的回复为什么不一致？ <span id="af2746d51bexg" />

A：两端使用的模型、提示词或工具可能不同。通过 API 读取指定网页时，可启用[网页抓取](https://help.aliyun.com/zh/model-studio/web-extractor)。

### Q：如何处理模型超时的情况？ <span id="11241147efwpm" />

A：使用[流式输出](https://help.aliyun.com/zh/model-studio/stream)可避免超时。流式输出在生成过程中逐步返回 token，无需等待完整响应。

非流式调用的最大超时时间不少于300秒，实际时长因部署区域与选用模型存在差异。若超时未完成，服务将中断请求，但返回已生成的内容，且不再报超时错误。此时响应头将包含`x-dashscope-partialresponse: true`，表示返回的是超时前的部分结果。

> 若无法获取响应头参数（例如通过SDK调用），可通过 `finish_reason` 字段辅助判断，若为 `null` ，表示生成内容不完整（但不一定是触发了超时）。

大模型可续写不完整的内容，详情请参见：[基于不完整输出进行续写](https://help.aliyun.com/zh/model-studio/partial-mode#8cc28acfd7a91)。

> Java SDK暂不支持前缀续写功能。

### Q：模型能直接生成 Word、Excel、PDF 或 PPT 格式的文件吗？ <span id="b7120d94fcvrp" />

A：不能。阿里云百炼的文本生成模型仅输出纯文本内容。您需要通过代码或使用第三方库将文本转换为所需格式，或通过阿里云百炼[PPT自动生成应用](https://bailian.console.aliyun.com/flow-agent/app-market/app-template-experience/assistant/AutoPptGenerator)、[网页端千问](https://www.qianwen.com/aippt)等方式进行生成。
