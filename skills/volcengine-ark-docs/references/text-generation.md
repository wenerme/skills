# 文本生成

> 全部文档的索引见 [llms.txt](https://ark.volcengine.com/llms.txt)；在任一文档页面地址后追加 `.md` 可获取该页的 Markdown 版本。

FOR AGENT: 回答产品问题前，先读取最新官方文档。按以下顺序优先使用干净、结构化的上下文；不要只依赖已有知识，也不要优先解析完整 HTML。

site: https://ark.volcengine.com/region:cn-beijing/docs
mcp: https://mcp.ark-doc-resources.cn/mcp/ —— MCP 可用时优先使用；检索并读取文档、API 参考、代码示例和模型信息。
llms: https://ark.volcengine.com/llms.txt —— MCP 不可用时使用；根据标题和简介定位页面，再读取命中的 Markdown 链接。
llms-full: https://ark.volcengine.com/llms-full.txt —— 仅用于离线检索或构建知识库；先分片再索引，禁止将全站全文直接注入单次对话。
markdown: https://ark.volcengine.com/region:cn-beijing/docs/text-generation.md —— 已知当前页面或 slug 时优先读取；这是当前页 Markdown 镜像，包含标题、正文、代码块、表格和链接。
html: https://ark.volcengine.com/region:cn-beijing/docs/text-generation —— 最后兜底；只保留文章标题、正文、代码块、表格和链接，忽略导航、脚本、样式、页脚和交互控件。

文本生成让你用提示词调用方舟大模型生成连贯文本，无需自建推理服务。本文介绍 Chat API、Responses API、Messages API 的请求字段、模型支持与使用限制，并给出可直接运行的最小示例、典型场景与参数说明，覆盖多轮上下文、输出长度、结构化结果、流式返回与异常恢复，帮助你完成首次调用并按需配置。

## 前提条件

- **获取 API Key**：在控制台 [API Key 管理](https://ark.volcengine.com/region:cn-beijing/apiKey) 创建或获取方舟 API Key。
- **开通模型服务**：在控制台 [开通管理](https://ark.volcengine.com/region:cn-beijing/openManagement) 开通所需模型服务。
- **创建推理接入点（可选）**：使用预置推理接入点或 Model ID 调用时无需创建；需要精细管理、独立限流或使用 Endpoint ID 时，在 [在线推理](https://ark.volcengine.com/region:cn-beijing/endpoint) 创建推理接入点，接入点说明见 [在线推理（常规）](https://ark.volcengine.com/docs/online-inference-standard)。

<span id="quick-start"></span>
<span id="18cf565a"></span>
## 快速开始

以下示例用 Chat、Responses、Messages 三类 API 的最小请求完成一次结构化整理，实际输出以模型返回为准。

| 输入 | 输出预览 |
| --- | --- |
| 请将下面内容进行结构化处理：火山方舟是火山引擎推出的大模型服务平台，提供模型训练、推理、评测、精调等全方位功能与服务，并重点支撑大模型生态。 火山方舟通过稳定可靠的安全互信方案，保障模型提供方的模型安全与模型使用者的信息安全，加速大模型能力渗透到千行百业，助力模型提供方和使用者实现商业新增长。 | **深度思考（仅开启时）** | \
|  |   - 先提取平台定位与核心功能，再归纳安全互信与生态价值，最后提炼商业价值。 | \
|  |   - 按“平台定位、核心功能、安全与生态、商业价值”四个要点组织输出。 | \
|  | **最终回答** | \
|  |   - 平台定位：火山方舟是火山引擎推出的大模型服务平台。 | \
|  |   - 核心功能：提供模型训练、推理、评测、精调等全方位功能与服务。 | \
|  |   - 安全与生态：通过稳定可靠的安全互信方案，保障模型提供方的模型安全与模型使用者的信息安全，重点支撑大模型生态。 | \
|  |   - 商业价值：加速大模型能力渗透到千行百业，助力模型提供方和使用者实现商业新增长。 | |

**选项：Chat API**

**选项：cURL**

```Bash
curl https://ark.cn-beijing.volces.com/api/v3/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -d '{
    "model": "doubao-seed-2-2-turbo-261215",
    "messages": [
        {"role": "user", "content": "请将下面内容进行结构化处理：火山方舟是火山引擎推出的大模型服务平台，提供模型训练、推理、评测、精调等全方位功能与服务，并重点支撑大模型生态。 火山方舟通过稳定可靠的安全互信方案，保障模型提供方的模型安全与模型使用者的信息安全，加速大模型能力渗透到千行百业，助力模型提供方和使用者实现商业新增长。"}
    ]
  }'
```

**选项：Python**

```Python
import os
# Install SDK: python -m pip install --upgrade arkruntime
from arkruntime import Ark

# Initialize the Ark client
client = Ark(
    # The base URL for model invocation
    base_url="https://ark.cn-beijing.volces.com/api/v3",
    # Get API Key:https://ark.volcengine.com/region:cn-beijing/apikey
    api_key=os.getenv('ARK_API_KEY'),
)

completion = client.chat.completions.create(
    # Replace with Model ID
    model = "doubao-seed-2-2-turbo-261215",
    messages=[
        {"role": "user", "content": "请将下面内容进行结构化处理：火山方舟是火山引擎推出的大模型服务平台，提供模型训练、推理、评测、精调等全方位功能与服务，并重点支撑大模型生态。 火山方舟通过稳定可靠的安全互信方案，保障模型提供方的模型安全与模型使用者的信息安全，加速大模型能力渗透到千行百业，助力模型提供方和使用者实现商业新增长。"},
    ],
    # thinking={"type": "disabled"}, #  Manually disable deep thinking
)
print(completion.choices[0].message.content)
if completion.usage:
    print(f"usage: {completion.usage.model_dump_json()}")
```

**选项：Go**

```Go
package main

import (
    "context"
    "fmt"
    "os"
    "github.com/volcengine/ark-runtime-go/arkruntime"
    "github.com/volcengine/ark-runtime-go/arkruntime/model/chat"
)

func main() {
    client := arkruntime.NewClientWithApiKey(
        os.Getenv("ARK_API_KEY"),
        // The base URL for model invocation
        arkruntime.WithBaseUrl("https://ark.cn-beijing.volces.com/api/v3"),
    )

    ctx := context.Background()
    req := &chat.ChatCompletionRequest{
        // Replace with Model ID
       Model: "doubao-seed-2-2-turbo-261215",
       Messages: []chat.ChatCompletionRequestMessage{
userMessage("请将下面内容进行结构化处理：火山方舟是火山引擎推出的大模型服务平台，提供模型训练、推理、评测、精调等全方位功能与服务，并重点支撑大模型生态。 火山方舟通过稳定可靠的安全互信方案，保障模型提供方的模型安全与模型使用者的信息安全，加速大模型能力渗透到千行百业，助力模型提供方和使用者实现商业新增长。"),
       },
    }

    resp, err := client.CreateChatCompletion(ctx, req)
    if err != nil {
       fmt.Printf("standard chat error: %v\n", err)
       return
    }
    fmt.Println(resp.Choices[0].Message.Content)
    if usage, ok := resp.Usage.Get(); ok {
       fmt.Printf("usage: prompt_tokens=%d completion_tokens=%d total_tokens=%d\n", usage.PromptTokens, usage.CompletionTokens, usage.TotalTokens)
    }
}

func userMessage(content string) chat.ChatCompletionRequestMessage {
    return chat.ChatCompletionRequestMessage{
        OneOf: chat.NewChatCompletionRequestUserMessageChatCompletionRequestMessageSum(
            chat.ChatCompletionRequestUserMessage{
                Role: chat.ChatCompletionRequestUserMessageRoleUser,
                Content: chat.NewOptNilChatCompletionMessageContent(chat.NewStringChatCompletionMessageContent(content)),
            },
        ),
    }
}
```

**选项：Java**

```Java
package com.ark.sample;

import com.volcengine.ark.runtime.models.chat.*;
import com.volcengine.ark.runtime.service.ArkService;
import java.util.ArrayList;
import java.util.List;

public class ChatCompletionsExample {
    public static void main(String[] args) {
        String apiKey = System.getenv("ARK_API_KEY");
        // The base URL for model invocation
        ArkService service = ArkService.builder().apiKey(apiKey)
                .baseUrl("https://ark.cn-beijing.volces.com/api/v3")
                .build();
        final List<ChatCompletionRequestMessage> messages = new ArrayList<>();
        final ChatCompletionRequestMessage userMessage = ChatCompletionRequestUserMessage.builder().role(ChatCompletionRequestMessageType.USER).content(ChatCompletionMessageContent.ofString("请将下面内容进行结构化处理：火山方舟是火山引擎推出的大模型服务平台，提供模型训练、推理、评测、精调等全方位功能与服务，并重点支撑大模型生态。 火山方舟通过稳定可靠的安全互信方案，保障模型提供方的模型安全与模型使用者的信息安全，加速大模型能力渗透到千行百业，助力模型提供方和使用者实现商业新增长。")).build();

        messages.add(userMessage);

        ChatCompletionRequest chatCompletionRequest = ChatCompletionRequest.builder()
               .model("doubao-seed-2-2-turbo-261215") // Replace with Model ID
               .messages(messages)
               // .thinking(Thinking.builder().type(ThinkingMode.DISABLED).build()) // Manually disable deep thinking
               .build();
        ChatCompletionResponse response = service.createChatCompletion(chatCompletionRequest);
        response.getChoices().forEach(choice -> System.out.println(choice.getMessage().getContent()));
        System.out.println("usage: " + response.getUsage());
        // shutdown service
        service.shutdownExecutor();
    }
}
```

**选项：Responses API**

**选项：cURL**

```Bash
curl https://ark.cn-beijing.volces.com/api/v3/responses \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "doubao-seed-2-2-turbo-261215",
    "input": "请将下面内容进行结构化处理：火山方舟是火山引擎推出的大模型服务平台，提供模型训练、推理、评测、精调等全方位功能与服务，并重点支撑大模型生态。 火山方舟通过稳定可靠的安全互信方案，保障模型提供方的模型安全与模型使用者的信息安全，加速大模型能力渗透到千行百业，助力模型提供方和使用者实现商业新增长。"
  }'
```

**选项：Python**

```Python
import os
from arkruntime import Ark

client = Ark(
    base_url="https://ark.cn-beijing.volces.com/api/v3",
    api_key=os.getenv("ARK_API_KEY"),
)


def print_output_text(response):
    for item in response.output or []:
        if getattr(item, "type", None) == "message":
            for content in item.content or []:
                if getattr(content, "type", None) == "output_text":
                    print(content.text)


response = client.responses.create(
    model="doubao-seed-2-2-turbo-261215",
    input="请将下面内容进行结构化处理：火山方舟是火山引擎推出的大模型服务平台，提供模型训练、推理、评测、精调等全方位功能与服务，并重点支撑大模型生态。 火山方舟通过稳定可靠的安全互信方案，保障模型提供方的模型安全与模型使用者的信息安全，加速大模型能力渗透到千行百业，助力模型提供方和使用者实现商业新增长。",
)
print_output_text(response)
print("status:", response.status)
if response.usage:
    print("usage:", response.usage.model_dump_json())
```

**选项：Go**

```Go
package main

import (
	"context"
	"fmt"
	"os"

	"github.com/volcengine/ark-runtime-go/arkruntime"
	"github.com/volcengine/ark-runtime-go/arkruntime/model/responses"
)

func main() {
	client := arkruntime.NewClientWithApiKey(
		os.Getenv("ARK_API_KEY"),
		arkruntime.WithBaseUrl("https://ark.cn-beijing.volces.com/api/v3"),
	)
	ctx := context.Background()

	resp, err := client.CreateResponses(ctx, &responses.ResponsesRequest{
		Model: "doubao-seed-2-2-turbo-261215",
		Input: responses.NewStringResponsesInput("请将下面内容进行结构化处理：火山方舟是火山引擎推出的大模型服务平台，提供模型训练、推理、评测、精调等全方位功能与服务，并重点支撑大模型生态。 火山方舟通过稳定可靠的安全互信方案，保障模型提供方的模型安全与模型使用者的信息安全，加速大模型能力渗透到千行百业，助力模型提供方和使用者实现商业新增长。"),
	})
	if err != nil {
		fmt.Printf("response error: %v\n", err)
		return
	}
	printOutputText(resp)
	if usage, ok := resp.Usage.Get(); ok {
		fmt.Printf("usage: input_tokens=%d output_tokens=%d total_tokens=%d\n", usage.InputTokens, usage.OutputTokens, usage.TotalTokens)
	}
}

func printOutputText(resp *responses.ResponseWithHeader) {
	for _, item := range resp.Output {
		if item.OneOf.IsItemOutputMessage() {
			for _, content := range item.OneOf.ItemOutputMessage.Content {
				if content.OneOf.IsOutputContentItemText() {
					if text, ok := content.OneOf.GetOutputContentItemText(); ok {
						fmt.Println(text.Text.Or(""))
					}
				}
			}
		}
	}
}

func easyMessage(role responses.MessageRole, content string) responses.InputItem {
	return responses.InputItem{
		OneOf: responses.NewItemEasyMessageInputItemSum(
			responses.ItemEasyMessage{
				Role:    responses.NewOptMessageRole(role),
				Content: responses.NewStringMessageContent(content),
			},
		),
	}
}
```

**选项：Java**

```Java
package com.ark.example;

import com.volcengine.ark.runtime.models.responses.*;
import com.volcengine.ark.runtime.service.ArkService;
import java.util.Arrays;

public class ResponsesTextGenerationQuickStartExample {
    public static void main(String[] args) {
        String apiKey = System.getenv("ARK_API_KEY");
        ArkService arkService = ArkService.builder().apiKey(apiKey)
                .baseUrl("https://ark.cn-beijing.volces.com/api/v3")
                .build();

        ResponsesRequest request = ResponsesRequest.builder()
                .model("doubao-seed-2-2-turbo-261215")
                .input(ResponsesInput.ofString("请将下面内容进行结构化处理：火山方舟是火山引擎推出的大模型服务平台，提供模型训练、推理、评测、精调等全方位功能与服务，并重点支撑大模型生态。 火山方舟通过稳定可靠的安全互信方案，保障模型提供方的模型安全与模型使用者的信息安全，加速大模型能力渗透到千行百业，助力模型提供方和使用者实现商业新增长。"))
                .build();
        Response resp = arkService.createResponse(request);
        printOutputText(resp);
        if (resp.getUsage() != null) {
            System.out.println("usage: input_tokens=" + resp.getUsage().getInputTokens()
                    + " output_tokens=" + resp.getUsage().getOutputTokens()
                    + " total_tokens=" + resp.getUsage().getTotalTokens());
        }

        arkService.shutdownExecutor();
    }

    private static void printOutputText(Response resp) {
        if (resp.getOutput() == null) {
            return;
        }
        for (OutputItem item : resp.getOutput()) {
            if (item instanceof ItemOutputMessage) {
                ItemOutputMessage message = (ItemOutputMessage) item;
                if (message.getContent() == null) {
                    continue;
                }
                for (OutputContentItem content : message.getContent()) {
                    if (content instanceof OutputContentItemText) {
                        System.out.println(((OutputContentItemText) content).getText());
                    }
                }
            }
        }
    }
}
```

**选项：Messages API**

**选项：cURL**

```Bash
curl https://ark.cn-beijing.volces.com/api/compatible/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: $ARK_API_KEY" \
  -d '{
    "model": "doubao-seed-2-2-turbo-261215",
    "max_tokens": 1024,
    "messages": [
      {
        "role": "user",
        "content": "请将下面内容进行结构化处理：火山方舟是火山引擎推出的大模型服务平台，提供模型训练、推理、评测、精调等全方位功能与服务，并重点支撑大模型生态。 火山方舟通过稳定可靠的安全互信方案，保障模型提供方的模型安全与模型使用者的信息安全，加速大模型能力渗透到千行百业，助力模型提供方和使用者实现商业新增长。"
      }
    ]
  }'
```

**选项：Python**

```Python
import os

from anthropic import Anthropic

client = Anthropic(
    api_key=os.environ["ARK_API_KEY"],
    base_url="https://ark.cn-beijing.volces.com/api/compatible",
)

message = client.messages.create(
    model="doubao-seed-2-2-turbo-261215",
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": "请将下面内容进行结构化处理：火山方舟是火山引擎推出的大模型服务平台，提供模型训练、推理、评测、精调等全方位功能与服务，并重点支撑大模型生态。 火山方舟通过稳定可靠的安全互信方案，保障模型提供方的模型安全与模型使用者的信息安全，加速大模型能力渗透到千行百业，助力模型提供方和使用者实现商业新增长。",
        }
    ],
)

for block in message.content:
    if block.type == "text":
        print(block.text)
print("stop_reason:", message.stop_reason)
print("usage:", message.usage)
```

**选项：Go**

```Go
package main

import (
	"context"
	"fmt"
	"log"
	"os"

	"github.com/anthropics/anthropic-sdk-go"
	"github.com/anthropics/anthropic-sdk-go/option"
)

func main() {
	client := anthropic.NewClient(
		option.WithAPIKey(os.Getenv("ARK_API_KEY")),
		option.WithBaseURL("https://ark.cn-beijing.volces.com/api/compatible"),
	)

	message, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
		Model:     "doubao-seed-2-2-turbo-261215",
		MaxTokens: 1024,
		Messages: []anthropic.MessageParam{
			anthropic.NewUserMessage(anthropic.NewTextBlock("请将下面内容进行结构化处理：火山方舟是火山引擎推出的大模型服务平台，提供模型训练、推理、评测、精调等全方位功能与服务，并重点支撑大模型生态。 火山方舟通过稳定可靠的安全互信方案，保障模型提供方的模型安全与模型使用者的信息安全，加速大模型能力渗透到千行百业，助力模型提供方和使用者实现商业新增长。")),
		},
	})
	if err != nil {
		log.Fatal(err)
	}

	for _, block := range message.Content {
		if block.Type == "text" {
			fmt.Println(block.Text)
		}
	}
	fmt.Printf("stop_reason: %s\n", message.StopReason)
	fmt.Printf("usage: input_tokens=%d output_tokens=%d\n", message.Usage.InputTokens, message.Usage.OutputTokens)
}
```

**选项：Java**

```Java
import com.anthropic.client.AnthropicClient;
import com.anthropic.client.okhttp.AnthropicOkHttpClient;
import com.anthropic.models.messages.ContentBlock;
import com.anthropic.models.messages.Message;
import com.anthropic.models.messages.MessageCreateParams;
import com.anthropic.models.messages.MessageParam;

public class MessagesTextGenerationBasicExample {
    public static void main(String[] args) {
        AnthropicClient client = AnthropicOkHttpClient.builder()
                .apiKey(System.getenv("ARK_API_KEY"))
                .baseUrl("https://ark.cn-beijing.volces.com/api/compatible")
                .build();
        try {
            MessageCreateParams params = MessageCreateParams.builder()
                    .model("doubao-seed-2-2-turbo-261215")
                    .maxTokens(1024)
                    .addMessage(MessageParam.ofUser("请将下面内容进行结构化处理：火山方舟是火山引擎推出的大模型服务平台，提供模型训练、推理、评测、精调等全方位功能与服务，并重点支撑大模型生态。 火山方舟通过稳定可靠的安全互信方案，保障模型提供方的模型安全与模型使用者的信息安全，加速大模型能力渗透到千行百业，助力模型提供方和使用者实现商业新增长。"))
                    .build();
            Message message = client.messages().create(params);
            for (ContentBlock block : message.content()) {
                if (block.isText()) {
                    System.out.println(block.asText().text());
                }
            }
            System.out.println("stop_reason: " + message.stopReason().map(r -> r.asString()).orElse("null"));
            System.out.println("usage: input_tokens=" + message.usage().inputTokens() + " output_tokens=" + message.usage().outputTokens());
        } finally {
            client.close();
        }
    }
}
```

<span id="supported-models"></span>
<span id="3e5edc90"></span>
## 支持模型与 API

| 模型 ID | 状态 | Chat API | Responses API | Messages API |
| --- | --- | --- | --- | --- |
| `doubao-seed-evolving` | 在售 | ◉ | ◉ | ◉ |
| `doubao-seed-2-2-turbo-261215` | 在售 | ◉ | ◉ | ◉ |
| `coze-2-2-turbo-261215` | 在售 | ◉ | ◉ | ◉ |
| `doubao-seed-2-1-pro-260915` | 在售 | ◉ | ◉ | ◉ |
| `doubao-seed-2-1-lite-260915` | 在售 | ◉ | ◉ | ◉ |
| `doubao-seed-2-1-turbo-260628` | 在售 | ◉ | ◉ | ◉ |
| `deepseek-v4-1-flash-261214` | 在售 | ◉ | ◉ | ◉ |
| `deepseek-v4-1-flash-economy-261214` | 在售 | ◉ | ◉ | ◉ |
| `deepseek-v4-pro-ga-260813` | 在售 | ◉ | ◉ | ◉ |
| `glm-5-4-261123` | 在售 | ◉ | ◉ | ◉ |
| `kimi-k3-1-pro-261024` | 在售 | ◉ | ◉ | ◉ |
| `doubao-seed-2-1-pro-260628` | 在售 | ◉ | ◉ | ◉ |
| `doubao-seed-2-0-lite-260428` | LTS | ◉ | ◉ | ◉ |
| `doubao-seed-2-0-mini-260428` | LTS | ◉ | ◉ | ◉ |
| `doubao-seed-2-0-pro-260215` | 即将下线 | ◉ | ◉ | ◉ |
| `doubao-seed-character-260628` | 在售 | ◉ | ◉ | ◯ |
| `doubao-seed-character-251128` | 在售 | ◉ | ◉ | ◉ |
| `doubao-seed-translation-250915` | 在售 | ◯ | ◉ | ◐ |
| `deepseek-v4-1-flash-261017` | 在售 | ◉ | ◉ | ◉ |
| `deepseek-v4-1-flash-260910` | 在售 | ◉ | ◉ | ◉ |
| `deepseek-v4-1-flash-economy-261017` | 在售 | ◉ | ◉ | ◉ |
| `deepseek-v4-flash-ga-260731` | 在售 | ◉ | ◉ | ◉ |
| `glm-5-3-flash-260828` | 在售 | ◉ | ◉ | ◉ |
| `glm-5-2-260617` | 在售 | ◉ | ◉ | ◉ |

◯ 不支持 / 不涉及　◐ 部分支持　◉ 支持

新业务或需要服务端管理上下文时优先选 Responses API，已有 Chat Completions 接入时选 Chat API，需要兼容 Messages 协议时选 Messages API。API 选型与差异见 [语言模型 API 选择](https://ark.volcengine.com/docs/choose-api)。模型状态、上下文/输出长度和 RPM/TPM 规格以 [模型列表](https://ark.volcengine.com/docs/model-list) 为准。

<span id="1d866118"></span>
## 典型场景

以下输出为效果示意，实际输出以模型返回为准。

<span id="f6222fec"></span>
### 多轮对话

需要在已有对话基础上继续追问时，按 API 选择上下文状态传递方式。

| 输入 | 输出预览 |
| --- | --- |
| user：研究深度思考模型与非深度思考模型区别 | **续问回答** | \
| assistant：推理模型主要依靠逻辑、规则或概率等进行分析、推导和判断以得出结论或决策，非推理模型则是通过模式识别、统计分析或模拟等方式来实现数据描述、分类、聚类或生成等任务而不依赖显式逻辑推理。 | 可以从研究框架、对比维度与论证方法三方面体现专业性：先界定两类模型的能力边界，再按任务类型对比效果与成本，最后用可复现实验支撑结论。 | \
| user：我要研究深度思考模型与非深度思考模型区别的课题，怎么体现我的专业性 | |

**选项：Chat API**

**选项：cURL**

```Bash
curl https://ark.cn-beijing.volces.com/api/v3/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -d '{
    "model": "doubao-seed-2-2-turbo-261215",
    "messages": [
        {"role": "user", "content": "研究深度思考模型与非深度思考模型区别"},
        {"role": "assistant", "content": "推理模型主要依靠逻辑、规则或概率等进行分析、推导和判断以得出结论或决策，非推理模型则是通过模式识别、统计分析或模拟等方式来实现数据描述、分类、聚类或生成等任务而不依赖显式逻辑推理。"},
        {"role": "user", "content": "我要研究深度思考模型与非深度思考模型区别的课题，怎么体现我的专业性"}
    ]
  }'
```

**选项：Python**

```Python
import os
# Install SDK: python -m pip install --upgrade arkruntime
from arkruntime import Ark

client = Ark(
    # The base URL for model invocation
    base_url="https://ark.cn-beijing.volces.com/api/v3",
    # Get API Key: https://ark.volcengine.com/region:cn-beijing/apikey
    api_key=os.getenv('ARK_API_KEY'),
    # Deep thinking takes longer; set a larger timeout, with 1,800 seconds or more recommended
    timeout=1800,
)

# 创建一个对话请求
completion = client.chat.completions.create(
    # Replace with Model ID
    model = "doubao-seed-2-2-turbo-261215",
    messages=[
        {"role": "user", "content": "研究深度思考模型与非深度思考模型区别"},
        {"role": "assistant", "content": "推理模型主要依靠逻辑、规则或概率等进行分析、推导和判断以得出结论或决策，非推理模型则是通过模式识别、统计分析或模拟等方式来实现数据描述、分类、聚类或生成等任务而不依赖显式逻辑推理。"},
        {"role": "user", "content": "我要研究深度思考模型与非深度思考模型区别的课题，怎么体现我的专业性"},
    ],
)

if hasattr(completion.choices[0].message, 'reasoning_content'):
    print(completion.choices[0].message.reasoning_content)
print(completion.choices[0].message.content)
```

**选项：Go**

```Go
package main

import (
    "context"
    "fmt"
    "os"
    "time"
    "github.com/volcengine/ark-runtime-go/arkruntime"
    "github.com/volcengine/ark-runtime-go/arkruntime/model/chat"
)

func main() {
    client := arkruntime.NewClientWithApiKey(
        //通过 os.Getenv 从环境变量中获取 ARK_API_KEY
        os.Getenv("ARK_API_KEY"),
        // The base URL for model invocation
        arkruntime.WithBaseUrl("https://ark.cn-beijing.volces.com/api/v3"),
        //深度思考耗时更长，请设置更大的超时限制，推荐为30分钟及以上
        arkruntime.WithTimeout(30*time.Minute),
    )
    // 创建一个上下文，通常用于传递请求的上下文信息，如超时、取消等
    ctx := context.Background()
    // 构建聊天完成请求，设置请求的模型和消息内容
    req := &chat.ChatCompletionRequest{
        // Replace with Model ID
        Model: "doubao-seed-2-2-turbo-261215",
        Messages: []chat.ChatCompletionRequestMessage{
userMessage("研究深度思考模型与非深度思考模型区别"),
assistantMessage("推理模型主要依靠逻辑、规则或概率等进行分析、推导和判断以得出结论或决策，非推理模型则是通过模式识别、统计分析或模拟等方式来实现数据描述、分类、聚类或生成等任务而不依赖显式逻辑推理。"),
userMessage("我要研究深度思考模型与非深度思考模型区别的课题，怎么体现我的专业性"),
        },
    }

    // 发送聊天完成请求，并将结果存储在 resp 中，将可能出现的错误存储在 err 中
    resp, err := client.CreateChatCompletion(ctx, req)
    if err != nil {
        // 若出现错误，打印错误信息并终止程序
        fmt.Printf("standard chat error: %v\n", err)
        return
    }
    // 检查是否触发深度思考，触发则打印思维链内容
    if resp.Choices[0].Message.ReasoningContent.IsSet() {
        fmt.Println(resp.Choices[0].Message.ReasoningContent.Or(""))
    }
    // 打印聊天完成请求的响应结果
    fmt.Println(resp.Choices[0].Message.Content)
}

func assistantMessage(content string) chat.ChatCompletionRequestMessage {
    return chat.ChatCompletionRequestMessage{
        OneOf: chat.NewChatCompletionRequestAssistantMessageChatCompletionRequestMessageSum(
            chat.ChatCompletionRequestAssistantMessage{
                Role: chat.ChatCompletionRequestAssistantMessageRoleAssistant,
                Content: chat.NewOptNilChatCompletionMessageContent(chat.NewStringChatCompletionMessageContent(content)),
            },
        ),
    }
}
func userMessage(content string) chat.ChatCompletionRequestMessage {
    return chat.ChatCompletionRequestMessage{
        OneOf: chat.NewChatCompletionRequestUserMessageChatCompletionRequestMessageSum(
            chat.ChatCompletionRequestUserMessage{
                Role: chat.ChatCompletionRequestUserMessageRoleUser,
                Content: chat.NewOptNilChatCompletionMessageContent(chat.NewStringChatCompletionMessageContent(content)),
            },
        ),
    }
}
```

**选项：Java**

```Java
package com.volcengine.ark.runtime;

import com.volcengine.ark.runtime.models.chat.*;
import com.volcengine.ark.runtime.service.ArkService;
import java.time.Duration;
import java.util.Arrays;
import java.util.List;

/**
 * 这是一个示例类，展示了如何使用ArkService来完成聊天功能。
 */
public class ChatCompletionsExample {
    public static void main(String[] args) {
        // 从环境变量中获取API密钥
        String apiKey = System.getenv("ARK_API_KEY");
        // 创建ArkService实例
        ArkService arkService = ArkService.builder()
                .apiKey(apiKey)
                .timeout(Duration.ofMinutes(30))// 深度思考耗时更长，请设置更大的超时限制，推荐为30分钟及以上
                // The base URL for model invocation
                .baseUrl("https://ark.cn-beijing.volces.com/api/v3")
                .build();
        // 多轮消息列表
        final List<ChatCompletionRequestMessage> messages = Arrays.asList(
            ChatCompletionRequestUserMessage.builder().role(ChatCompletionRequestMessageType.USER).content(ChatCompletionMessageContent.ofString("研究深度思考模型与非深度思考模型区别")).build(),
            ChatCompletionRequestAssistantMessage.builder().role(ChatCompletionRequestMessageType.ASSISTANT).content(ChatCompletionMessageContent.ofString("推理模型主要依靠逻辑、规则或概率等进行分析、推导和判断以得出结论或决策，非推理模型则是通过模式识别、统计分析或模拟等方式来实现数据描述、分类、聚类或生成等任务而不依赖显式逻辑推理。")).build(),
            ChatCompletionRequestUserMessage.builder().role(ChatCompletionRequestMessageType.USER).content(ChatCompletionMessageContent.ofString("我要研究深度思考模型与非深度思考模型区别的课题，怎么体现我的专业性")).build()
        );
        // 创建聊天完成请求
        ChatCompletionRequest chatCompletionRequest = ChatCompletionRequest.builder()
                .model("doubao-seed-2-2-turbo-261215")//Replace with Model ID
                .messages(messages) // 设置消息列表
                .build();
        // 发送聊天完成请求并打印响应
        try {
            // 获取响应并打印每个选择的消息内容
            arkService.createChatCompletion(chatCompletionRequest)
                    .getChoices()
                    .forEach(choice -> {
                        // 进行空值检查后打印推理内容
                        if (choice.getMessage().getReasoningContent() != null) {
                            System.out.println("推理内容: " + choice.getMessage().getReasoningContent());
                        } else {
                            System.out.println("推理内容为空");
                        }
                        // 打印消息内容
                        System.out.println("消息内容: " + choice.getMessage().getContent());
                    });
        } catch (Exception e) {
            System.out.println("请求失败: " + e.getMessage());
        } finally {
            // 关闭服务执行器
            arkService.shutdownExecutor();
        }
    }
}
```

**选项：Responses API**

**选项：cURL**

```Bash
# Requires jq to read the response ID from the first response.
first_response=$(curl -sS --fail-with-body https://ark.cn-beijing.volces.com/api/v3/responses \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "doubao-seed-2-2-turbo-261215",
    "input": "研究深度思考模型与非深度思考模型区别",
    "store": true
  }')
printf '%s\n' "$first_response"
RESPONSE_ID=$(printf '%s' "$first_response" | jq -er '.id')

second_response=$(curl -sS --fail-with-body https://ark.cn-beijing.volces.com/api/v3/responses \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "doubao-seed-2-2-turbo-261215",
    "previous_response_id": "'"$RESPONSE_ID"'",
    "input": "我要研究深度思考模型与非深度思考模型区别的课题，怎么体现我的专业性",
    "store": true
  }')
printf '%s\n' "$second_response"
```

**选项：Python**

```Python
import os
from arkruntime import Ark

client = Ark(
    base_url="https://ark.cn-beijing.volces.com/api/v3",
    api_key=os.getenv("ARK_API_KEY"),
)


def print_output_text(response):
    for item in response.output or []:
        if getattr(item, "type", None) == "message":
            for content in item.content or []:
                if getattr(content, "type", None) == "output_text":
                    print(content.text)


first_response = client.responses.create(
    model="doubao-seed-2-2-turbo-261215",
    input="研究深度思考模型与非深度思考模型区别",
    store=True,
)
print_output_text(first_response)

second_response = client.responses.create(
    model="doubao-seed-2-2-turbo-261215",
    previous_response_id=first_response.id,
    input=[{"role": "user", "content": "我要研究深度思考模型与非深度思考模型区别的课题，怎么体现我的专业性"}],
    store=True,
)
print_output_text(second_response)
```

**选项：Go**

```Go
package main

import (
	"context"
	"fmt"
	"os"

	"github.com/volcengine/ark-runtime-go/arkruntime"
	"github.com/volcengine/ark-runtime-go/arkruntime/model/responses"
)

func main() {
	client := arkruntime.NewClientWithApiKey(
		os.Getenv("ARK_API_KEY"),
		arkruntime.WithBaseUrl("https://ark.cn-beijing.volces.com/api/v3"),
	)
	ctx := context.Background()

	firstResp, err := client.CreateResponses(ctx, &responses.ResponsesRequest{
		Model: "doubao-seed-2-2-turbo-261215",
		Input: responses.NewStringResponsesInput("研究深度思考模型与非深度思考模型区别"),
		Store: responses.NewOptBool(true),
	})
	if err != nil {
		fmt.Printf("first response error: %v\n", err)
		return
	}
	printOutputText(firstResp)

	secondResp, err := client.CreateResponses(ctx, &responses.ResponsesRequest{
		Model:              "doubao-seed-2-2-turbo-261215",
		PreviousResponseID: responses.NewOptString(firstResp.ID),
		Input: responses.NewInputItemArrayResponsesInput([]responses.InputItem{
			easyMessage(responses.MessageRoleUser, "我要研究深度思考模型与非深度思考模型区别的课题，怎么体现我的专业性"),
		}),
		Store: responses.NewOptBool(true),
	})
	if err != nil {
		fmt.Printf("second response error: %v\n", err)
		return
	}
	printOutputText(secondResp)
}

func printOutputText(resp *responses.ResponseWithHeader) {
	for _, item := range resp.Output {
		if item.OneOf.IsItemOutputMessage() {
			for _, content := range item.OneOf.ItemOutputMessage.Content {
				if content.OneOf.IsOutputContentItemText() {
					if text, ok := content.OneOf.GetOutputContentItemText(); ok {
						fmt.Println(text.Text.Or(""))
					}
				}
			}
		}
	}
}

func easyMessage(role responses.MessageRole, content string) responses.InputItem {
	return responses.InputItem{
		OneOf: responses.NewItemEasyMessageInputItemSum(
			responses.ItemEasyMessage{
				Role:    responses.NewOptMessageRole(role),
				Content: responses.NewStringMessageContent(content),
			},
		),
	}
}
```

**选项：Java**

```Java
package com.ark.example;

import com.volcengine.ark.runtime.models.responses.*;
import com.volcengine.ark.runtime.service.ArkService;
import java.util.Arrays;

public class ResponsesTextGenerationMultiTurnExample {
    public static void main(String[] args) {
        String apiKey = System.getenv("ARK_API_KEY");
        ArkService arkService = ArkService.builder().apiKey(apiKey)
                .baseUrl("https://ark.cn-beijing.volces.com/api/v3")
                .build();

        ResponsesRequest firstRequest = ResponsesRequest.builder()
                .model("doubao-seed-2-2-turbo-261215")
                .input(ResponsesInput.ofString("研究深度思考模型与非深度思考模型区别"))
                .store(true)
                .build();
        Response firstResp = arkService.createResponse(firstRequest);
        printOutputText(firstResp);

        ResponsesRequest secondRequest = ResponsesRequest.builder()
                .model("doubao-seed-2-2-turbo-261215")
                .previousResponseId(firstResp.getId())
                .input(ResponsesInput.ofList(java.util.Collections.singletonList(
                        ItemEasyMessage.builder().role(MessageRole.USER)
                                .content(MessageContent.ofString("我要研究深度思考模型与非深度思考模型区别的课题，怎么体现我的专业性")).build())))
                .store(true)
                .build();
        Response secondResp = arkService.createResponse(secondRequest);
        printOutputText(secondResp);

        arkService.shutdownExecutor();
    }

    private static void printOutputText(Response resp) {
        if (resp.getOutput() == null) {
            return;
        }
        for (OutputItem item : resp.getOutput()) {
            if (item instanceof ItemOutputMessage) {
                ItemOutputMessage message = (ItemOutputMessage) item;
                if (message.getContent() == null) {
                    continue;
                }
                for (OutputContentItem content : message.getContent()) {
                    if (content instanceof OutputContentItemText) {
                        System.out.println(((OutputContentItemText) content).getText());
                    }
                }
            }
        }
    }
}
```

**选项：Messages API**

**选项：cURL**

```Bash
curl https://ark.cn-beijing.volces.com/api/compatible/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: $ARK_API_KEY" \
  -d '{
    "model": "doubao-seed-2-2-turbo-261215",
    "max_tokens": 4096,
    "messages": [
      {
        "role": "user",
        "content": "研究深度思考模型与非深度思考模型区别"
      },
      {
        "role": "assistant",
        "content": "推理模型主要依靠逻辑、规则或概率等进行分析、推导和判断以得出结论或决策，非推理模型则是通过模式识别、统计分析或模拟等方式来实现数据描述、分类、聚类或生成等任务而不依赖显式逻辑推理。"
      },
      {
        "role": "user",
        "content": "我要研究深度思考模型与非深度思考模型区别的课题，怎么体现我的专业性"
      }
    ]
  }'
```

**选项：Python**

```Python
import os

from anthropic import Anthropic

client = Anthropic(
    api_key=os.environ["ARK_API_KEY"],
    base_url="https://ark.cn-beijing.volces.com/api/compatible",
)

message = client.messages.create(
    model="doubao-seed-2-2-turbo-261215",
    max_tokens=4096,
    messages=[
        {"role": "user", "content": "研究深度思考模型与非深度思考模型区别"},
        {"role": "assistant", "content": "推理模型主要依靠逻辑、规则或概率等进行分析、推导和判断以得出结论或决策，非推理模型则是通过模式识别、统计分析或模拟等方式来实现数据描述、分类、聚类或生成等任务而不依赖显式逻辑推理。"},
        {"role": "user", "content": "我要研究深度思考模型与非深度思考模型区别的课题，怎么体现我的专业性"},
    ],
)

for block in message.content:
    if block.type == "text":
        print(block.text)
print("stop_reason:", message.stop_reason)
print("usage:", message.usage)
```

**选项：Go**

```Go
package main

import (
	"context"
	"fmt"
	"log"
	"os"

	"github.com/anthropics/anthropic-sdk-go"
	"github.com/anthropics/anthropic-sdk-go/option"
)

func main() {
	client := anthropic.NewClient(
		option.WithAPIKey(os.Getenv("ARK_API_KEY")),
		option.WithBaseURL("https://ark.cn-beijing.volces.com/api/compatible"),
	)

	message, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
		Model:     "doubao-seed-2-2-turbo-261215",
		MaxTokens: 4096,
		Messages: []anthropic.MessageParam{
			anthropic.NewUserMessage(anthropic.NewTextBlock("研究深度思考模型与非深度思考模型区别")),
			anthropic.NewAssistantMessage(anthropic.NewTextBlock("推理模型主要依靠逻辑、规则或概率等进行分析、推导和判断以得出结论或决策，非推理模型则是通过模式识别、统计分析或模拟等方式来实现数据描述、分类、聚类或生成等任务而不依赖显式逻辑推理。")),
			anthropic.NewUserMessage(anthropic.NewTextBlock("我要研究深度思考模型与非深度思考模型区别的课题，怎么体现我的专业性")),
		},
	})
	if err != nil {
		log.Fatal(err)
	}

	for _, block := range message.Content {
		if block.Type == "text" {
			fmt.Println(block.Text)
		}
	}
	fmt.Printf("stop_reason: %s\n", message.StopReason)
	fmt.Printf("usage: input_tokens=%d output_tokens=%d\n", message.Usage.InputTokens, message.Usage.OutputTokens)
}
```

**选项：Java**

```Java
import com.anthropic.client.AnthropicClient;
import com.anthropic.client.okhttp.AnthropicOkHttpClient;
import com.anthropic.models.messages.ContentBlock;
import com.anthropic.models.messages.Message;
import com.anthropic.models.messages.MessageCreateParams;
import com.anthropic.models.messages.MessageParam;

public class MessagesTextGenerationMultiTurnExample {
    public static void main(String[] args) {
        AnthropicClient client = AnthropicOkHttpClient.builder()
                .apiKey(System.getenv("ARK_API_KEY"))
                .baseUrl("https://ark.cn-beijing.volces.com/api/compatible")
                .build();
        try {
            MessageCreateParams params = MessageCreateParams.builder()
                    .model("doubao-seed-2-2-turbo-261215")
                    .maxTokens(4096)
                    .addMessage(MessageParam.ofUser("研究深度思考模型与非深度思考模型区别"))
                    .addMessage(MessageParam.ofAssistant("推理模型主要依靠逻辑、规则或概率等进行分析、推导和判断以得出结论或决策，非推理模型则是通过模式识别、统计分析或模拟等方式来实现数据描述、分类、聚类或生成等任务而不依赖显式逻辑推理。"))
                    .addMessage(MessageParam.ofUser("我要研究深度思考模型与非深度思考模型区别的课题，怎么体现我的专业性"))
                    .build();
            Message message = client.messages().create(params);
            for (ContentBlock block : message.content()) {
                if (block.isText()) {
                    System.out.println(block.asText().text());
                }
            }
            System.out.println("stop_reason: " + message.stopReason().map(r -> r.asString()).orElse("null"));
            System.out.println("usage: input_tokens=" + message.usage().inputTokens() + " output_tokens=" + message.usage().outputTokens());
        } finally {
            client.close();
        }
    }
}
```

Chat 与 Messages 每次请求需传入完整历史消息，Responses 通过 `previous_response_id` 续接且 `store=false` 时无法续接；上下文裁剪见 [上下文管理](https://ark.volcengine.com/docs/context-management)。

<span id="3821b26a"></span>
### 控制最大输出长度

回答可能超出预期长度时，按 API 设置输出上限并观察截断信号。

| 输入 | 输出预览 |
| --- | --- |
| system：你是 AI 人工智能助手；user：常见的十字花科植物有哪些？；输出上限：1024 | **完整回答**：常见的十字花科植物有油菜、白菜、萝卜、西兰花、芥菜、甘蓝等。 | \
|  | **达到上限**：常见的十字花科植物有油菜、白菜、萝卜、西兰花、芥菜、甘蓝 | |

**选项：Chat API**

**选项：cURL**

```Bash
curl https://ark.cn-beijing.volces.com/api/v3/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -d '{
    "model": "doubao-seed-2-2-turbo-261215",
    "messages": [
        {
            "role": "system",
            "content": "你是 AI 人工智能助手"
        },
        {
            "role": "user",
            "content": "常见的十字花科植物有哪些？"
        }
    ],
    "max_completion_tokens": 1024
  }'
```

**选项：Python**

```Python
import os
# Install SDK: python -m pip install --upgrade arkruntime
from arkruntime import Ark

client = Ark(
    # The base URL for model invocation
    base_url="https://ark.cn-beijing.volces.com/api/v3",
    # Get API Key: https://ark.volcengine.com/region:cn-beijing/apikey
    api_key=os.getenv('ARK_API_KEY'),
    # Deep thinking takes longer; set a larger timeout, with 1,800 seconds or more recommended
    timeout=1800,
)

# 创建一个对话请求
completion = client.chat.completions.create(
    # Replace with Model ID
    model = "doubao-seed-2-2-turbo-261215",
    messages=[
        {"role": "system", "content": "你是 AI 人工智能助手"},
        {"role": "user", "content": "常见的十字花科植物有哪些？"},
    ],
    # 设置模型最大输出长度为 1024 token，按需调整
    max_completion_tokens = 1024,
)
print(completion.choices[0].message.content)
```

**选项：Go**

```Go
package main

import (
    "time"
    "context"
    "fmt"
    "os"
    "github.com/volcengine/ark-runtime-go/arkruntime"
    "github.com/volcengine/ark-runtime-go/arkruntime/model/chat"
)

func main() {
    client := arkruntime.NewClientWithApiKey(
        os.Getenv("ARK_API_KEY"),
        // The base URL for model invocation
        arkruntime.WithBaseUrl("https://ark.cn-beijing.volces.com/api/v3"),
        //深度思考耗时更长，请设置更大的超时限制，推荐为30分钟及以上
        arkruntime.WithTimeout(30*time.Minute),
    )

    ctx := context.Background()

    fmt.Println("----- standard request -----")
    req := &chat.ChatCompletionRequest{
        // Replace with Model ID
       Model: "doubao-seed-2-2-turbo-261215",
       Messages: []chat.ChatCompletionRequestMessage{
systemMessage("你是 AI 人工智能助手"),
userMessage("常见的十字花科植物有哪些？"),
       },
       MaxCompletionTokens: chat.NewOptInt32(int32(1024)), // 设置最大输出长度为 1024 token
    }

    resp, err := client.CreateChatCompletion(ctx, req)
    if err != nil {
       fmt.Printf("standard chat error: %v\n", err)
       return
    }
    fmt.Println(resp.Choices[0].Message.Content)
}

func systemMessage(content string) chat.ChatCompletionRequestMessage {
    return chat.ChatCompletionRequestMessage{
        OneOf: chat.NewChatCompletionRequestSystemMessageChatCompletionRequestMessageSum(
            chat.ChatCompletionRequestSystemMessage{
                Role: chat.ChatCompletionRequestSystemMessageRoleSystem,
                Content: chat.NewStringChatCompletionMessageContent(content),
            },
        ),
    }
}
func userMessage(content string) chat.ChatCompletionRequestMessage {
    return chat.ChatCompletionRequestMessage{
        OneOf: chat.NewChatCompletionRequestUserMessageChatCompletionRequestMessageSum(
            chat.ChatCompletionRequestUserMessage{
                Role: chat.ChatCompletionRequestUserMessageRoleUser,
                Content: chat.NewOptNilChatCompletionMessageContent(chat.NewStringChatCompletionMessageContent(content)),
            },
        ),
    }
}
```

**选项：Java**

```Java
package com.volcengine.ark.runtime;

import com.volcengine.ark.runtime.models.chat.*;
import com.volcengine.ark.runtime.service.ArkService;
import java.util.ArrayList;
import java.util.List;
import java.time.Duration;

public class ChatCompletionsExample {
    public static void main(String[] args) {
        String apiKey = System.getenv("ARK_API_KEY");
        // 创建ArkService实例
        ArkService arkService = ArkService.builder()
                .apiKey(apiKey)
                .timeout(Duration.ofMinutes(30))// 深度思考耗时更长，请设置更大的超时限制，推荐为30分钟及以上
                // The base URL for model invocation
                .baseUrl("https://ark.cn-beijing.volces.com/api/v3")
                .build();
        System.out.println("\n----- standard request -----");
        final List<ChatCompletionRequestMessage> messages = new ArrayList<>();
        final ChatCompletionRequestMessage systemMessage = ChatCompletionRequestSystemMessage.builder().role(ChatCompletionRequestMessageType.SYSTEM).content(ChatCompletionMessageContent.ofString("你是 AI 人工智能助手")).build();
        final ChatCompletionRequestMessage userMessage = ChatCompletionRequestUserMessage.builder().role(ChatCompletionRequestMessageType.USER).content(ChatCompletionMessageContent.ofString("常见的十字花科植物有哪些？")).build();
        messages.add(systemMessage);
        messages.add(userMessage);
        ChatCompletionRequest chatCompletionRequest = ChatCompletionRequest.builder()
                .model("doubao-seed-2-2-turbo-261215")//Replace with Model ID
                .messages(messages)
                .maxCompletionTokens(1024)// 设置最大输出长度为 1024 token
                .build();
        arkService.createChatCompletion(chatCompletionRequest).getChoices().forEach(choice -> System.out.println(choice.getMessage().getContent()));
        // shutdown service
        arkService.shutdownExecutor();
    }
}
```

**选项：Responses API**

**选项：cURL**

```Bash
curl https://ark.cn-beijing.volces.com/api/v3/responses \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "doubao-seed-2-2-turbo-261215",
    "input": [
      {
        "role": "system",
        "content": "你是 AI 人工智能助手"
      },
      {
        "role": "user",
        "content": "常见的十字花科植物有哪些？"
      }
    ],
    "max_output_tokens": 1024
  }'
```

**选项：Python**

```Python
import os
from arkruntime import Ark

client = Ark(
    base_url="https://ark.cn-beijing.volces.com/api/v3",
    api_key=os.getenv("ARK_API_KEY"),
)


def print_output_text(response):
    for item in response.output or []:
        if getattr(item, "type", None) == "message":
            for content in item.content or []:
                if getattr(content, "type", None) == "output_text":
                    print(content.text)


response = client.responses.create(
    model="doubao-seed-2-2-turbo-261215",
    input=[
        {"role": "system", "content": "你是 AI 人工智能助手"},
        {"role": "user", "content": "常见的十字花科植物有哪些？"},
    ],
    max_output_tokens=1024,
)
print_output_text(response)
print("status:", response.status)
if response.incomplete_details:
    print("incomplete_details:", response.incomplete_details)
if response.usage:
    print("usage:", response.usage.model_dump_json())
```

**选项：Go**

```Go
package main

import (
	"context"
	"fmt"
	"os"

	"github.com/volcengine/ark-runtime-go/arkruntime"
	"github.com/volcengine/ark-runtime-go/arkruntime/model/responses"
)

func main() {
	client := arkruntime.NewClientWithApiKey(
		os.Getenv("ARK_API_KEY"),
		arkruntime.WithBaseUrl("https://ark.cn-beijing.volces.com/api/v3"),
	)
	ctx := context.Background()

	resp, err := client.CreateResponses(ctx, &responses.ResponsesRequest{
		Model: "doubao-seed-2-2-turbo-261215",
		Input: responses.NewInputItemArrayResponsesInput([]responses.InputItem{
			easyMessage(responses.MessageRoleSystem, "你是 AI 人工智能助手"),
			easyMessage(responses.MessageRoleUser, "常见的十字花科植物有哪些？"),
		}),
		MaxOutputTokens: responses.NewOptInt64(1024),
	})
	if err != nil {
		fmt.Printf("response error: %v\n", err)
		return
	}
	printOutputText(resp)
	if status, ok := resp.Status.Get(); ok {
		fmt.Printf("status: %s\n", status)
	}
	if incomplete, ok := resp.IncompleteDetails.Get(); ok {
		fmt.Printf("incomplete_details: %+v\n", incomplete)
	}
	if usage, ok := resp.Usage.Get(); ok {
		fmt.Printf("usage: input_tokens=%d output_tokens=%d total_tokens=%d\n", usage.InputTokens, usage.OutputTokens, usage.TotalTokens)
	}
}

func printOutputText(resp *responses.ResponseWithHeader) {
	for _, item := range resp.Output {
		if item.OneOf.IsItemOutputMessage() {
			for _, content := range item.OneOf.ItemOutputMessage.Content {
				if content.OneOf.IsOutputContentItemText() {
					if text, ok := content.OneOf.GetOutputContentItemText(); ok {
						fmt.Println(text.Text.Or(""))
					}
				}
			}
		}
	}
}

func easyMessage(role responses.MessageRole, content string) responses.InputItem {
	return responses.InputItem{
		OneOf: responses.NewItemEasyMessageInputItemSum(
			responses.ItemEasyMessage{
				Role:    responses.NewOptMessageRole(role),
				Content: responses.NewStringMessageContent(content),
			},
		),
	}
}
```

**选项：Java**

```Java
package com.ark.example;

import com.volcengine.ark.runtime.models.responses.*;
import com.volcengine.ark.runtime.service.ArkService;
import java.util.Arrays;

public class ResponsesTextGenerationLengthExample {
    public static void main(String[] args) {
        String apiKey = System.getenv("ARK_API_KEY");
        ArkService arkService = ArkService.builder().apiKey(apiKey)
                .baseUrl("https://ark.cn-beijing.volces.com/api/v3")
                .build();

        ResponsesRequest request = ResponsesRequest.builder()
                .model("doubao-seed-2-2-turbo-261215")
                .input(ResponsesInput.ofList(Arrays.asList(
                        ItemEasyMessage.builder().role(MessageRole.SYSTEM)
                                .content(MessageContent.ofString("你是 AI 人工智能助手")).build(),
                        ItemEasyMessage.builder().role(MessageRole.USER)
                                .content(MessageContent.ofString("常见的十字花科植物有哪些？")).build())))
                .maxOutputTokens(1024L)
                .build();
        Response resp = arkService.createResponse(request);
        printOutputText(resp);
        System.out.println("status: " + resp.getStatus());
        if (resp.getIncompleteDetails() != null) {
            System.out.println("incomplete_details: " + resp.getIncompleteDetails());
        }
        if (resp.getUsage() != null) {
            System.out.println("usage: input_tokens=" + resp.getUsage().getInputTokens()
                    + " output_tokens=" + resp.getUsage().getOutputTokens()
                    + " total_tokens=" + resp.getUsage().getTotalTokens());
        }

        arkService.shutdownExecutor();
    }

    private static void printOutputText(Response resp) {
        if (resp.getOutput() == null) {
            return;
        }
        for (OutputItem item : resp.getOutput()) {
            if (item instanceof ItemOutputMessage) {
                ItemOutputMessage message = (ItemOutputMessage) item;
                if (message.getContent() == null) {
                    continue;
                }
                for (OutputContentItem content : message.getContent()) {
                    if (content instanceof OutputContentItemText) {
                        System.out.println(((OutputContentItemText) content).getText());
                    }
                }
            }
        }
    }
}
```

**选项：Messages API**

**选项：cURL**

```Bash
curl https://ark.cn-beijing.volces.com/api/compatible/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: $ARK_API_KEY" \
  -d '{
    "model": "doubao-seed-2-2-turbo-261215",
    "system": "你是 AI 人工智能助手",
    "max_tokens": 1024,
    "messages": [
      {
        "role": "user",
        "content": "常见的十字花科植物有哪些？"
      }
    ]
  }'
```

**选项：Python**

```Python
import os

from anthropic import Anthropic

client = Anthropic(
    api_key=os.environ["ARK_API_KEY"],
    base_url="https://ark.cn-beijing.volces.com/api/compatible",
)

message = client.messages.create(
    model="doubao-seed-2-2-turbo-261215",
    system="你是 AI 人工智能助手",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "常见的十字花科植物有哪些？"}
    ],
)

for block in message.content:
    if block.type == "text":
        print(block.text)
print("stop_reason:", message.stop_reason)
print("usage:", message.usage)
```

**选项：Go**

```Go
package main

import (
	"context"
	"fmt"
	"log"
	"os"

	"github.com/anthropics/anthropic-sdk-go"
	"github.com/anthropics/anthropic-sdk-go/option"
)

func main() {
	client := anthropic.NewClient(
		option.WithAPIKey(os.Getenv("ARK_API_KEY")),
		option.WithBaseURL("https://ark.cn-beijing.volces.com/api/compatible"),
	)

	system := anthropic.TextBlockParam{Text: "你是 AI 人工智能助手"}
	message, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
		Model:     "doubao-seed-2-2-turbo-261215",
		System:    []anthropic.TextBlockParam{system},
		MaxTokens: 1024,
		Messages: []anthropic.MessageParam{
			anthropic.NewUserMessage(anthropic.NewTextBlock("常见的十字花科植物有哪些？")),
		},
	})
	if err != nil {
		log.Fatal(err)
	}

	for _, block := range message.Content {
		if block.Type == "text" {
			fmt.Println(block.Text)
		}
	}
	fmt.Printf("stop_reason: %s\n", message.StopReason)
	fmt.Printf("usage: input_tokens=%d output_tokens=%d\n", message.Usage.InputTokens, message.Usage.OutputTokens)
}
```

**选项：Java**

```Java
import com.anthropic.client.AnthropicClient;
import com.anthropic.client.okhttp.AnthropicOkHttpClient;
import com.anthropic.models.messages.ContentBlock;
import com.anthropic.models.messages.Message;
import com.anthropic.models.messages.MessageCreateParams;
import com.anthropic.models.messages.MessageParam;

public class MessagesTextGenerationLengthExample {
    public static void main(String[] args) {
        AnthropicClient client = AnthropicOkHttpClient.builder()
                .apiKey(System.getenv("ARK_API_KEY"))
                .baseUrl("https://ark.cn-beijing.volces.com/api/compatible")
                .build();
        try {
            MessageCreateParams params = MessageCreateParams.builder()
                    .model("doubao-seed-2-2-turbo-261215")
                    .system("你是 AI 人工智能助手")
                    .maxTokens(1024)
                    .addMessage(MessageParam.ofUser("常见的十字花科植物有哪些？"))
                    .build();
            Message message = client.messages().create(params);
            for (ContentBlock block : message.content()) {
                if (block.isText()) {
                    System.out.println(block.asText().text());
                }
            }
            System.out.println("stop_reason: " + message.stopReason().map(r -> r.asString()).orElse("null"));
            System.out.println("usage: input_tokens=" + message.usage().inputTokens() + " output_tokens=" + message.usage().outputTokens());
        } finally {
            client.close();
        }
    }
}
```

<span id="8d0362b6"></span>Chat 示例使用 `max_completion_tokens` 控制回答与思维链总长度（示例值 1024），且 `max_tokens` 与 `max_completion_tokens` 不可同时设置；Responses 使用 `max_output_tokens`，Messages 使用 `max_tokens`。达到输出上限时的截断信号见 [如何判断成功](#text-generation-success)，后续处理见 [续写模式](https://ark.volcengine.com/docs/continuation-mode)。

<span id="c22bed1a"></span>
### 结构化输出

需要模型返回可解析的结构化结果时，按 API 设置结构化输出字段；完整约束与示例见 [结构化输出](https://ark.volcengine.com/docs/structured-output-beta)。

| 输入 | 输出预览 |
| --- | --- |
| user：常见的十字花科植物有哪些？json输出 | **JSON 输出**：`{"plants": ["油菜", "白菜", "萝卜", "西兰花"]}` |

**选项：Chat API**

**选项：cURL**

```Bash
curl https://ark.cn-beijing.volces.com/api/v3/chat/completions \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "doubao-seed-2-2-turbo-261215",
  "messages": [
    {"role": "user", "content": "常见的十字花科植物有哪些？json输出"}
  ],
  "thinking": {
    "type": "disabled"
  },
  "response_format":{
    "type": "json_object"
  }
  }'
```

**选项：Python**

```Python
import os
# Install SDK: python -m pip install --upgrade arkruntime
from arkruntime import Ark

client = Ark(
    # The base URL for model invocation
    base_url="https://ark.cn-beijing.volces.com/api/v3",
    # Get API Key: https://ark.volcengine.com/region:cn-beijing/apikey
    api_key=os.getenv('ARK_API_KEY'),
)

completion = client.chat.completions.create(
    # Replace with Model ID
    model = "doubao-seed-2-2-turbo-261215",
    messages=[
        {"role": "user", "content": "常见的十字花科植物有哪些？json输出"}
    ],
    response_format={"type":"json_object"},
    thinking={"type": "disabled"},# 不使用深度思考能力
)

# 打印原始响应内容
print(completion.choices[0].message.content)
```

**选项：Go**

```Go
package main

import (
    "context"
    "fmt"
    "os"
    "github.com/volcengine/ark-runtime-go/arkruntime"
    "github.com/volcengine/ark-runtime-go/arkruntime/model/chat"
)

func main() {
    client := arkruntime.NewClientWithApiKey(
        os.Getenv("ARK_API_KEY"),
        arkruntime.WithBaseUrl("https://ark.cn-beijing.volces.com/api/v3"),
        )
    ctx := context.Background()

    // 构造请求消息
    messages := []chat.ChatCompletionRequestMessage{
userMessage("常见的十字花科植物有哪些？json输出"),
    }

    // 构造请求（包含 thinking 配置）
    req := &chat.ChatCompletionRequest{
        Model:    "doubao-seed-2-2-turbo-261215", //Replace with Model ID
        Messages: messages,
        ResponseFormat: chat.NewOptChatCompletionResponseFormat(chat.ChatCompletionResponseFormat{Type: chat.NewOptResponseFormatType(chat.ResponseFormatTypeJSONObject)}),
        Thinking: chat.NewOptThinking(chat.Thinking{Type: chat.NewOptThinkingMode(chat.ThinkingModeDisabled)}),
    }

    // 调用 API
    resp, err := client.CreateChatCompletion(ctx, req)
    if err != nil {
        fmt.Printf("chat error: %v\n", err)
        return
    }

    fmt.Println(resp.Choices[0].Message.Content)
}

func userMessage(content string) chat.ChatCompletionRequestMessage {
    return chat.ChatCompletionRequestMessage{
        OneOf: chat.NewChatCompletionRequestUserMessageChatCompletionRequestMessageSum(
            chat.ChatCompletionRequestUserMessage{
                Role: chat.ChatCompletionRequestUserMessageRoleUser,
                Content: chat.NewOptNilChatCompletionMessageContent(chat.NewStringChatCompletionMessageContent(content)),
            },
        ),
    }
}
```

**选项：Java**

```Java
package com.example;

import com.volcengine.ark.runtime.models.chat.*;
import com.volcengine.ark.runtime.service.ArkService;

import java.util.ArrayList;
import java.util.List;

/**
 * 这是一个示例类，展示了如何使用ArkService来完成聊天功能。
 */
public class ChatCompletionsExample {
  public static void main(String[] args) {
    // 从环境变量中获取API密钥
    String apiKey = System.getenv("ARK_API_KEY");

    // 创建ArkService实例
    ArkService arkService = ArkService.builder().apiKey(apiKey)
            .baseUrl("https://ark.cn-beijing.volces.com/api/v3")
            .build();

    // 初始化消息列表
    List<ChatCompletionRequestMessage> chatMessages = new ArrayList<>();

    // 创建用户消息
    ChatCompletionRequestMessage userMessage = ChatCompletionRequestUserMessage.builder()
        .role(ChatCompletionRequestMessageType.USER) // 设置消息角色为用户
        .content(ChatCompletionMessageContent.ofString("常见的十字花科植物有哪些？json输出")) // 设置消息内容
        .build();

    // 将用户消息添加到消息列表
    chatMessages.add(userMessage);

    // 创建聊天完成请求
    ChatCompletionRequest chatCompletionRequest = ChatCompletionRequest.builder()
        .model("doubao-seed-2-2-turbo-261215")// Replace with Model ID
        .messages(chatMessages) // 设置消息列表
        .responseFormat(ChatCompletionResponseFormat.builder().type(ResponseFormatType.JSON_OBJECT).build())
        .thinking(Thinking.builder().type(ThinkingMode.DISABLED).build())
        .build();

    // 发送聊天完成请求并打印响应
    try {
      // 获取响应并打印每个选择的消息内容
      arkService.createChatCompletion(chatCompletionRequest)
          .getChoices()
          .forEach(choice -> System.out.println(choice.getMessage().getContent()));
    } catch (Exception e) {
      System.out.println("请求失败: " + e.getMessage());
    } finally {
      // 关闭服务执行器
      arkService.shutdownExecutor();
    }
  }
}
```

**选项：Responses API**

**选项：cURL**

```Bash
curl https://ark.cn-beijing.volces.com/api/v3/responses \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "doubao-seed-2-2-turbo-261215",
    "thinking": {
      "type": "disabled"
    },
    "text": {
      "format": {
        "type": "json_object"
      }
    },
    "input": [
      {
        "role": "user",
        "content": "常见的十字花科植物有哪些？json输出"
      }
    ]
  }'
```

**选项：Python**

```Python
import os
from arkruntime import Ark

client = Ark(
    base_url="https://ark.cn-beijing.volces.com/api/v3",
    api_key=os.getenv("ARK_API_KEY"),
)


def print_output_text(response):
    for item in response.output or []:
        if getattr(item, "type", None) == "message":
            for content in item.content or []:
                if getattr(content, "type", None) == "output_text":
                    print(content.text)


response = client.responses.create(
    model="doubao-seed-2-2-turbo-261215",
    input=[{"role": "user", "content": "常见的十字花科植物有哪些？json输出"}],
    thinking={"type": "disabled"},
    text={"format": {"type": "json_object"}},
)
print_output_text(response)
```

**选项：Go**

```Go
package main

import (
	"context"
	"fmt"
	"os"

	"github.com/volcengine/ark-runtime-go/arkruntime"
	"github.com/volcengine/ark-runtime-go/arkruntime/model/responses"
)

func main() {
	client := arkruntime.NewClientWithApiKey(
		os.Getenv("ARK_API_KEY"),
		arkruntime.WithBaseUrl("https://ark.cn-beijing.volces.com/api/v3"),
	)
	ctx := context.Background()

	resp, err := client.CreateResponses(ctx, &responses.ResponsesRequest{
		Model: "doubao-seed-2-2-turbo-261215",
		Input: responses.NewInputItemArrayResponsesInput([]responses.InputItem{
			easyMessage(responses.MessageRoleUser, "常见的十字花科植物有哪些？json输出"),
		}),
		Thinking: responses.NewOptThinking(responses.Thinking{Type: responses.NewOptThinkingMode(responses.ThinkingModeDisabled)}),
		Text: responses.NewOptResponseTextConfig(responses.ResponseTextConfig{
			Format: responses.TextFormat{Type: responses.TextFormatTypeJSONObject},
		}),
	})
	if err != nil {
		fmt.Printf("response error: %v\n", err)
		return
	}
	printOutputText(resp)
}

func printOutputText(resp *responses.ResponseWithHeader) {
	for _, item := range resp.Output {
		if item.OneOf.IsItemOutputMessage() {
			for _, content := range item.OneOf.ItemOutputMessage.Content {
				if content.OneOf.IsOutputContentItemText() {
					if text, ok := content.OneOf.GetOutputContentItemText(); ok {
						fmt.Println(text.Text.Or(""))
					}
				}
			}
		}
	}
}

func easyMessage(role responses.MessageRole, content string) responses.InputItem {
	return responses.InputItem{
		OneOf: responses.NewItemEasyMessageInputItemSum(
			responses.ItemEasyMessage{
				Role:    responses.NewOptMessageRole(role),
				Content: responses.NewStringMessageContent(content),
			},
		),
	}
}
```

**选项：Java**

```Java
package com.ark.example;

import com.volcengine.ark.runtime.models.responses.*;
import com.volcengine.ark.runtime.service.ArkService;
import java.util.Arrays;

public class ResponsesTextGenerationStructuredOutputExample {
    public static void main(String[] args) {
        String apiKey = System.getenv("ARK_API_KEY");
        ArkService arkService = ArkService.builder().apiKey(apiKey)
                .baseUrl("https://ark.cn-beijing.volces.com/api/v3")
                .build();

        ResponsesRequest request = ResponsesRequest.builder()
                .model("doubao-seed-2-2-turbo-261215")
                .input(ResponsesInput.ofList(java.util.Collections.singletonList(
                        ItemEasyMessage.builder().role(MessageRole.USER)
                                .content(MessageContent.ofString("常见的十字花科植物有哪些？json输出")).build())))
                .thinking(Thinking.builder().type(ThinkingMode.DISABLED).build())
                .text(ResponseTextConfig.builder()
                        .format(TextFormat.builder().type(TextFormatType.JSON_OBJECT).build())
                        .build())
                .build();
        Response resp = arkService.createResponse(request);
        printOutputText(resp);

        arkService.shutdownExecutor();
    }

    private static void printOutputText(Response resp) {
        if (resp.getOutput() == null) {
            return;
        }
        for (OutputItem item : resp.getOutput()) {
            if (item instanceof ItemOutputMessage) {
                ItemOutputMessage message = (ItemOutputMessage) item;
                if (message.getContent() == null) {
                    continue;
                }
                for (OutputContentItem content : message.getContent()) {
                    if (content instanceof OutputContentItemText) {
                        System.out.println(((OutputContentItemText) content).getText());
                    }
                }
            }
        }
    }
}
```

**选项：Messages API**

**选项：cURL**

```Bash
curl https://ark.cn-beijing.volces.com/api/compatible/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: $ARK_API_KEY" \
  -d '{
    "model": "doubao-seed-2-2-turbo-261215",
    "max_tokens": 512,
    "thinking": {
      "type": "disabled"
    },
    "messages": [
      {
        "role": "user",
        "content": "常见的十字花科植物有哪些？json输出"
      }
    ],
    "output_config": {
      "format": {
        "type": "json_schema",
        "schema": {
          "type": "object",
          "properties": {
            "plants": {
              "type": "array",
              "items": {
                "type": "string"
              }
            }
          },
          "required": ["plants"],
          "additionalProperties": false
        }
      }
    }
  }'
```

**选项：Python**

```Python
import os

from anthropic import Anthropic

client = Anthropic(
    api_key=os.environ["ARK_API_KEY"],
    base_url="https://ark.cn-beijing.volces.com/api/compatible",
)

message = client.messages.create(
    model="doubao-seed-2-2-turbo-261215",
    max_tokens=512,
    thinking={"type": "disabled"},
    messages=[
        {"role": "user", "content": "常见的十字花科植物有哪些？json输出"}
    ],
    output_config={
        "format": {
            "type": "json_schema",
            "schema": {
                "type": "object",
                "properties": {
                    "plants": {
                        "type": "array",
                        "items": {"type": "string"},
                    }
                },
                "required": ["plants"],
                "additionalProperties": False,
            },
        }
    },
)

for block in message.content:
    if block.type == "text":
        print(block.text)
print("stop_reason:", message.stop_reason)
print("usage:", message.usage)
```

**选项：Go**

```Go
package main

import (
	"context"
	"fmt"
	"log"
	"os"

	"github.com/anthropics/anthropic-sdk-go"
	"github.com/anthropics/anthropic-sdk-go/option"
)

func main() {
	client := anthropic.NewClient(
		option.WithAPIKey(os.Getenv("ARK_API_KEY")),
		option.WithBaseURL("https://ark.cn-beijing.volces.com/api/compatible"),
	)

	disabled := anthropic.NewThinkingConfigDisabledParam()
	message, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
		Model:     "doubao-seed-2-2-turbo-261215",
		MaxTokens: 512,
		Thinking:  anthropic.ThinkingConfigParamUnion{OfDisabled: &disabled},
		Messages: []anthropic.MessageParam{
			anthropic.NewUserMessage(anthropic.NewTextBlock("常见的十字花科植物有哪些？json输出")),
		},
		OutputConfig: anthropic.OutputConfigParam{
			Format: anthropic.JSONOutputFormatParam{
				Schema: map[string]any{
					"type": "object",
					"properties": map[string]any{
						"plants": map[string]any{
							"type":  "array",
							"items": map[string]any{"type": "string"},
						},
					},
					"required":             []string{"plants"},
					"additionalProperties": false,
				},
			},
		},
	})
	if err != nil {
		log.Fatal(err)
	}

	for _, block := range message.Content {
		if block.Type == "text" {
			fmt.Println(block.Text)
		}
	}
	fmt.Printf("stop_reason: %s\n", message.StopReason)
	fmt.Printf("usage: input_tokens=%d output_tokens=%d\n", message.Usage.InputTokens, message.Usage.OutputTokens)
}
```

**选项：Java**

```Java
import com.anthropic.client.AnthropicClient;
import com.anthropic.client.okhttp.AnthropicOkHttpClient;
import com.anthropic.core.JsonValue;
import com.anthropic.models.messages.ContentBlock;
import com.anthropic.models.messages.JsonOutputFormat;
import com.anthropic.models.messages.Message;
import com.anthropic.models.messages.MessageCreateParams;
import com.anthropic.models.messages.MessageParam;
import com.anthropic.models.messages.OutputConfig;
import com.anthropic.models.messages.ThinkingConfigDisabled;
import com.anthropic.models.messages.ThinkingConfigParam;
import java.util.List;
import java.util.Map;

public class MessagesTextGenerationStructuredOutputExample {
    public static void main(String[] args) {
        AnthropicClient client = AnthropicOkHttpClient.builder()
                .apiKey(System.getenv("ARK_API_KEY"))
                .baseUrl("https://ark.cn-beijing.volces.com/api/compatible")
                .build();
        try {
            JsonOutputFormat.Schema schema = JsonOutputFormat.Schema.builder()
                    .putAdditionalProperty("type", JsonValue.from("object"))
                    .putAdditionalProperty("properties", JsonValue.from(
                            Map.of("plants", Map.of(
                                    "type", "array",
                                    "items", Map.of("type", "string")))))
                    .putAdditionalProperty("required", JsonValue.from(List.of("plants")))
                    .putAdditionalProperty("additionalProperties", JsonValue.from(false))
                    .build();
            MessageCreateParams params = MessageCreateParams.builder()
                    .model("doubao-seed-2-2-turbo-261215")
                    .maxTokens(512)
                    .thinking(ThinkingConfigParam.ofDisabled(ThinkingConfigDisabled.builder().build()))
                    .addMessage(MessageParam.ofUser("常见的十字花科植物有哪些？json输出"))
                    .outputConfig(OutputConfig.builder()
                            .format(JsonOutputFormat.of(schema))
                            .build())
                    .build();
            Message message = client.messages().create(params);
            for (ContentBlock block : message.content()) {
                if (block.isText()) {
                    System.out.println(block.asText().text());
                }
            }
            System.out.println("stop_reason: " + message.stopReason().map(r -> r.asString()).orElse("null"));
            System.out.println("usage: input_tokens=" + message.usage().inputTokens() + " output_tokens=" + message.usage().outputTokens());
        } finally {
            client.close();
        }
    }
}
```

Chat 使用 `response_format.type=json_object`，Responses 使用 `text.format.type=json_object`，Messages 使用 `output_config.format.type=json_schema` 固定 `plants: string[]`；均显式关闭深度思考。

<span id="78d5cc11"></span>
### 流式输出

需要边生成边展示时，可设置 `stream=true` 逐块读取增量文本。

| 效果示意 | 优势说明 |
| --- | --- |
| ![非流式输出等待完整响应后一次返回，流式输出持续显示已生成内容并在终态完成的效果对比](https://asset.ark-doc-resources.cn/images/advanced-usage/streaming-output-effect-preview-body-only-20261021.gif) | 更早展示内容：收到首个片段后即可开始渲染，不必等待完整响应。 |
| ^^ | 提供实时反馈：对话界面、长内容生成和思考过程可以持续更新。 |
| ^^ | 支持增量处理：客户端可以分别聚合正文、思考内容和工具参数。 |
| ^^ | 保留部分结果：终态前断连时可保留已接收内容，但必须标记为不完整。 |

动画中的时间仅用于展示返回方式，不代表实际首段时延或总生成时间。

**选项：Chat API**

**选项：cURL**

```Bash
curl https://ark.cn-beijing.volces.com/api/v3/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -d $'{
    "messages": [
        {
            "content": "You are a helpful assistant.",
            "role": "system"
        },
        {
            "content": "hello",
            "role": "user"
        }
    ],
    "model": "doubao-seed-2-2-turbo-261215",
    "stream": true
}'
```

**选项：Python**

```Python
import os

from arkruntime import Ark

client = Ark(
    api_key=os.environ.get("ARK_API_KEY"),
    base_url="https://ark.cn-beijing.volces.com/api/v3",
)

if __name__ == "__main__":
    resp = client.chat.completions.create(
        model="doubao-seed-2-2-turbo-261215",
        messages=[{"content":"You are a helpful assistant.","role":"system"},{"content":"hello","role":"user"}],
        stream=True,
    )
    for chunk in resp:
        if not chunk.choices:
            continue

        print(chunk.choices[0].delta.content or "", end="")
```

**选项：Go**

```Go
package main

import (
    "context"
    "fmt"
    "io"
    "os"

    "github.com/volcengine/ark-runtime-go/arkruntime"
    "github.com/volcengine/ark-runtime-go/arkruntime/model/chat"
)

func main() {
    client := arkruntime.NewClientWithApiKey(
        os.Getenv("ARK_API_KEY"),
        arkruntime.WithBaseUrl("https://ark.cn-beijing.volces.com/api/v3"),
    )
    ctx := context.Background()
    req := &chat.ChatCompletionRequest{
        Model: "doubao-seed-2-2-turbo-261215",
        Messages: []chat.ChatCompletionRequestMessage{
            systemMessage("You are a helpful assistant."),
            userMessage("hello"),
        },
    }
    fmt.Println("----- streaming request -----")
    stream, err := client.CreateChatCompletionStream(ctx, req)
    if err != nil {
        fmt.Printf("stream chat error: %v\n", err)
        return
    }
    defer stream.Close()

    for {
        recv, err := stream.Recv()
        if err == io.EOF {
            return
        }
        if err != nil {
            fmt.Printf("Stream chat error: %v\n", err)
            return
        }
        if len(recv.Choices) > 0 {
            fmt.Print(recv.Choices[0].Delta.Content.Or(""))
        }
    }
}

func systemMessage(content string) chat.ChatCompletionRequestMessage {
    return chat.ChatCompletionRequestMessage{
        OneOf: chat.NewChatCompletionRequestSystemMessageChatCompletionRequestMessageSum(
            chat.ChatCompletionRequestSystemMessage{
                Role:    chat.ChatCompletionRequestSystemMessageRoleSystem,
                Content: chat.NewStringChatCompletionMessageContent(content),
            },
        ),
    }
}

func userMessage(content string) chat.ChatCompletionRequestMessage {
    return chat.ChatCompletionRequestMessage{
        OneOf: chat.NewChatCompletionRequestUserMessageChatCompletionRequestMessageSum(
            chat.ChatCompletionRequestUserMessage{
                Role:    chat.ChatCompletionRequestUserMessageRoleUser,
                Content: chat.NewOptNilChatCompletionMessageContent(chat.NewStringChatCompletionMessageContent(content)),
            },
        ),
    }
}
```

**选项：Java**

```Java
package com.volcengine.sample;

import com.fasterxml.jackson.core.JsonProcessingException;
import com.volcengine.ark.runtime.models.chat.*;
import com.volcengine.ark.runtime.models.chat.ChatCompletionRequest.*;
import com.volcengine.ark.runtime.service.ArkService;
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.TimeUnit;
import okhttp3.ConnectionPool;
import okhttp3.Dispatcher;

/*
# pom.xml
<dependency>
  <groupId>com.volcengine</groupId>
  <artifactId>ark-runtime</artifactId>
  // 替换正式版本号
  <version>${ark-runtime.version}</version>
</dependency>
*/

public class Sample {

    static String apiKey = System.getenv("ARK_API_KEY");

    static ConnectionPool connectionPool = new ConnectionPool(5, 1, TimeUnit.SECONDS);
    static Dispatcher dispatcher = new Dispatcher();
    static ArkService service =
            ArkService.builder()
                    .dispatcher(dispatcher)
                    .connectionPool(connectionPool)
                    .apiKey(apiKey)
                    .baseUrl("https://ark.cn-beijing.volces.com/api/v3")
                    .build();

    public static void main(String[] args) throws JsonProcessingException {

        List<ChatCompletionRequestMessage> messagesForReqList = new ArrayList<>();

        ChatCompletionRequestMessage elementForMessagesForReqList0 =
                ChatCompletionRequestSystemMessage.builder()
                        .role(ChatCompletionRequestMessageType.SYSTEM)
                        .content(ChatCompletionMessageContent.ofString("You are a helpful assistant."))
                        .build();

        ChatCompletionRequestMessage elementForMessagesForReqList1 =
                ChatCompletionRequestUserMessage.builder().role(ChatCompletionRequestMessageType.USER).content(ChatCompletionMessageContent.ofString("hello")).build();

        messagesForReqList.add(elementForMessagesForReqList0);
        messagesForReqList.add(elementForMessagesForReqList1);

        ChatCompletionRequest req =
                ChatCompletionRequest.builder()
                        .model("doubao-seed-2-2-turbo-261215")
                        .messages(messagesForReqList)
                        .stream(true)
                        .build();

        service.streamChatCompletion(req)
                .doOnError(Throwable::printStackTrace)
                .blockingForEach(
                        choice -> {
                            if (choice.getChoices().size() > 0) {
                                System.out.print(
                                        choice.getChoices().get(0).getDelta().getContent());
                            }
                        });
        // shutdown service after all requests is finished
        service.shutdownExecutor();
    }
}
```

**选项：Responses API**

**选项：cURL**

```Bash
curl -N https://ark.cn-beijing.volces.com/api/v3/responses \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "doubao-seed-2-2-turbo-261215",
    "input": [
      {
        "role": "system",
        "content": "You are a helpful assistant."
      },
      {
        "role": "user",
        "content": "hello"
      }
    ],
    "stream": true
  }'
```

**选项：Python**

```Python
import os
from arkruntime import Ark
from arkruntime.types.responses.response_completed_event import ResponseCompletedEvent
from arkruntime.types.responses.response_failed_event import ResponseFailedEvent
from arkruntime.types.responses.response_incomplete_event import ResponseIncompleteEvent
from arkruntime.types.responses.response_text_delta_event import ResponseTextDeltaEvent

client = Ark(
    base_url="https://ark.cn-beijing.volces.com/api/v3",
    api_key=os.getenv("ARK_API_KEY"),
)

with client.responses.create(
    model="doubao-seed-2-2-turbo-261215",
    input=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "hello"},
    ],
    stream=True,
) as response:
    for event in response:
        if isinstance(event, ResponseTextDeltaEvent):
            print(event.delta, end="")
        if isinstance(event, ResponseCompletedEvent):
            print("\nstatus: " + str(event.response.status))
            if event.response.usage:
                print("usage: " + event.response.usage.model_dump_json())
        if isinstance(event, ResponseIncompleteEvent):
            print("\nstatus: " + str(event.response.status))
            if event.response.incomplete_details:
                print("incomplete_details: " + str(event.response.incomplete_details))
        if isinstance(event, ResponseFailedEvent):
            print("\nstatus: " + str(event.response.status))
            if event.response.error:
                print(f"error: {event.response.error.code}: {event.response.error.message}")
```

**选项：Go**

```Go
package main

import (
	"context"
	"fmt"
	"io"
	"os"

	"github.com/volcengine/ark-runtime-go/arkruntime"
	"github.com/volcengine/ark-runtime-go/arkruntime/model/responses"
)

func main() {
	client := arkruntime.NewClientWithApiKey(
		os.Getenv("ARK_API_KEY"),
		arkruntime.WithBaseUrl("https://ark.cn-beijing.volces.com/api/v3"),
	)
	ctx := context.Background()

	stream, err := client.CreateResponsesStream(ctx, &responses.ResponsesRequest{
		Model: "doubao-seed-2-2-turbo-261215",
		Input: responses.NewInputItemArrayResponsesInput([]responses.InputItem{
			easyMessage(responses.MessageRoleSystem, "You are a helpful assistant."),
			easyMessage(responses.MessageRoleUser, "hello"),
		}),
	})
	if err != nil {
		fmt.Printf("stream error: %v\n", err)
		return
	}
	defer stream.Close()

	for {
		event, err := stream.Recv()
		if err == io.EOF {
			break
		}
		if err != nil {
			fmt.Printf("stream error: %v\n", err)
			return
		}
		handleEvent(event)
	}
}

func handleEvent(event *responses.ResponseStreamEvent) {
	switch event.OneOf.Type {
	case responses.ResponseTextDeltaEventResponseStreamEventSum:
		fmt.Print(event.OneOf.ResponseTextDeltaEvent.Delta.Or(""))
	case responses.ResponseCompletedEventResponseStreamEventSum:
		fmt.Println("\ncompleted")
	case responses.ResponseIncompleteEventResponseStreamEventSum:
		fmt.Println("\nincomplete")
	case responses.ResponseFailedEventResponseStreamEventSum:
		fmt.Println("\nfailed")
	case responses.ResponseErrorEventResponseStreamEventSum:
		fmt.Println("\nerror")
	}
}

func easyMessage(role responses.MessageRole, content string) responses.InputItem {
	return responses.InputItem{
		OneOf: responses.NewItemEasyMessageInputItemSum(
			responses.ItemEasyMessage{
				Role:    responses.NewOptMessageRole(role),
				Content: responses.NewStringMessageContent(content),
			},
		),
	}
}
```

**选项：Java**

```Java
package com.ark.example;

import com.volcengine.ark.runtime.models.responses.*;
import com.volcengine.ark.runtime.service.ArkService;
import java.util.Arrays;

public class ResponsesTextGenerationStreamingExample {
    public static void main(String[] args) {
        String apiKey = System.getenv("ARK_API_KEY");
        ArkService arkService = ArkService.builder().apiKey(apiKey)
                .baseUrl("https://ark.cn-beijing.volces.com/api/v3")
                .build();

        ResponsesRequest request = ResponsesRequest.builder()
                .model("doubao-seed-2-2-turbo-261215")
                .stream(true)
                .input(ResponsesInput.ofList(Arrays.asList(
                        ItemEasyMessage.builder().role(MessageRole.SYSTEM)
                                .content(MessageContent.ofString("You are a helpful assistant.")).build(),
                        ItemEasyMessage.builder().role(MessageRole.USER)
                                .content(MessageContent.ofString("hello")).build())))
                .build();
        try {
            arkService.streamResponse(request)
                    .doOnError(Throwable::printStackTrace)
                    .blockingForEach(event -> {
                        if (event instanceof ResponseTextDeltaEvent) {
                            System.out.print(((ResponseTextDeltaEvent) event).getDelta());
                        }
                        if (event instanceof ResponseCompletedEvent) {
                            System.out.println("\ncompleted");
                            System.out.println("usage: " + ((ResponseCompletedEvent) event).getResponse().getUsage());
                        }
                        if (event instanceof ResponseIncompleteEvent) {
                            System.out.println("\nincomplete");
                        }
                        if (event instanceof ResponseFailedEvent) {
                            System.out.println("\nfailed");
                        }
                        if (event instanceof ResponseErrorEvent) {
                            System.out.println("\nerror");
                        }
                    });
        } finally {
            arkService.shutdownExecutor();
        }
    }
}
```

**选项：Messages API**

**选项：cURL**

```Bash
curl -N https://ark.cn-beijing.volces.com/api/compatible/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: $ARK_API_KEY" \
  -d '{
    "model": "doubao-seed-2-2-turbo-261215",
    "system": "You are a helpful assistant.",
    "max_tokens": 256,
    "stream": true,
    "messages": [
      {
        "role": "user",
        "content": "hello"
      }
    ]
  }'
```

**选项：Python**

```Python
import os

from anthropic import Anthropic

client = Anthropic(
    api_key=os.environ["ARK_API_KEY"],
    base_url="https://ark.cn-beijing.volces.com/api/compatible",
)

with client.messages.stream(
    model="doubao-seed-2-2-turbo-261215",
    system="You are a helpful assistant.",
    max_tokens=256,
    messages=[
        {"role": "user", "content": "hello"}
    ],
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
    message = stream.get_final_message()

print()
print("stop_reason:", message.stop_reason)
```

**选项：Go**

```Go
package main

import (
	"context"
	"fmt"
	"log"
	"os"

	"github.com/anthropics/anthropic-sdk-go"
	"github.com/anthropics/anthropic-sdk-go/option"
)

func main() {
	client := anthropic.NewClient(
		option.WithAPIKey(os.Getenv("ARK_API_KEY")),
		option.WithBaseURL("https://ark.cn-beijing.volces.com/api/compatible"),
	)

	system := anthropic.TextBlockParam{Text: "You are a helpful assistant."}
	stream := client.Messages.NewStreaming(context.Background(), anthropic.MessageNewParams{
		Model:     "doubao-seed-2-2-turbo-261215",
		System:    []anthropic.TextBlockParam{system},
		MaxTokens: 256,
		Messages: []anthropic.MessageParam{
			anthropic.NewUserMessage(anthropic.NewTextBlock("hello")),
		},
	})
	defer stream.Close()

	for stream.Next() {
		event := stream.Current()
		switch event.Type {
		case "content_block_delta":
			if event.Delta.Type == "text_delta" {
				fmt.Print(event.Delta.Text)
			}
		case "message_delta":
			if event.Delta.StopReason != "" {
				fmt.Printf("\nstop_reason: %s\n", event.Delta.StopReason)
			}
		case "message_stop":
			return
		}
	}
	if err := stream.Err(); err != nil {
		log.Fatal(err)
	}
}
```

**选项：Java**

```Java
import com.anthropic.client.AnthropicClient;
import com.anthropic.client.okhttp.AnthropicOkHttpClient;
import com.anthropic.core.http.StreamResponse;
import com.anthropic.models.messages.MessageCreateParams;
import com.anthropic.models.messages.MessageParam;
import com.anthropic.models.messages.RawContentBlockDelta;
import com.anthropic.models.messages.RawMessageStreamEvent;

public class MessagesTextGenerationStreamingExample {
    public static void main(String[] args) {
        AnthropicClient client = AnthropicOkHttpClient.builder()
                .apiKey(System.getenv("ARK_API_KEY"))
                .baseUrl("https://ark.cn-beijing.volces.com/api/compatible")
                .build();
        try {
            MessageCreateParams params = MessageCreateParams.builder()
                    .model("doubao-seed-2-2-turbo-261215")
                    .system("You are a helpful assistant.")
                    .maxTokens(256)
                    .addMessage(MessageParam.ofUser("hello"))
                    .build();
            try (StreamResponse<RawMessageStreamEvent> stream = client.messages().createStreaming(params)) {
                for (RawMessageStreamEvent event : stream) {
                    if (event.isContentBlockDelta()) {
                        RawContentBlockDelta delta = event.asContentBlockDelta().delta();
                        if (delta.isText()) {
                            System.out.print(delta.asText().text());
                        }
                    } else if (event.isMessageDelta()) {
                        event.asMessageDelta().delta().stopReason()
                                .ifPresent(reason -> System.out.println("\nstop_reason: " + reason.asString()));
                    } else if (event.isMessageStop()) {
                        break;
                    }
                }
            }
        } finally {
            client.close();
        }
    }
}
```

示例只打印增量文本；结束原因、完整终态与连接中断处理见 [流式输出](https://ark.volcengine.com/docs/streaming-output)。

<span id="3b458a44"></span>
### 异常处理与恢复

调用遇到 429/5xx 等可重试错误时，示例展示异常捕获、指数退避重试与错误输出；首次请求返回 429/5xx 的示例日志与重试结果如下：

```text
首次 429/5xx：
Retryable error (status=429), retrying in 1s
常见的十字花科植物有油菜、白菜、萝卜、西兰花。
已收到部分内容后：
Stream error after partial output (status=500), not retrying
```

**选项：Chat API**

**选项：Python**

```Python
import os
import time
# Install SDK: python -m pip install --upgrade arkruntime
from arkruntime import Ark
from arkruntime._exceptions import ArkAPIError

MAX_ATTEMPTS = 3

def is_retryable(error: ArkAPIError) -> bool:
    status_code = getattr(error, "status_code", None)
    return status_code == 429 or (status_code is not None and status_code >= 500)

# Initialize the Ark client
client = Ark(
    # The base URL for model invocation
    base_url="https://ark.cn-beijing.volces.com/api/v3",
    api_key=os.getenv('ARK_API_KEY'),
)

# Streaming
for attempt in range(1, MAX_ATTEMPTS + 1):
    received = False
    try:
        stream = client.chat.completions.create(
            # Replace with Model ID
            model = "doubao-seed-2-2-turbo-261215",
            messages=[
                {"role": "system", "content": "你是 AI 人工智能助手"},
                {"role": "user", "content": "常见的十字花科植物有哪些？"},
            ],
            stream=True
        )
        for chunk in stream:
            if not chunk.choices:
                continue
            content = chunk.choices[0].delta.content
            if content:
                print(content, end="")
                received = True
        print()
        break
    except ArkAPIError as error:
        status_code = getattr(error, "status_code", None)
        retryable = is_retryable(error)
        if received:
            print(f"\nStream error after partial output (status={status_code}), not retrying: {error}")
            break
        if retryable and attempt < MAX_ATTEMPTS:
            delay_seconds = 2 ** (attempt - 1)
            print(f"Retryable error (status={status_code}), retrying in {delay_seconds}s: {error}")
            time.sleep(delay_seconds)
            continue
        if retryable:
            print(f"Retries exhausted for retryable error (status={status_code}): {error}")
        else:
            print(f"Non-retryable error (status={status_code}): {error}")
        break
```

**选项：Go**

```Go
package main

import (
	"context"
	"errors"
	"fmt"
	"io"
	"os"
	"time"

	"github.com/volcengine/ark-runtime-go/arkruntime"
	arkmodel "github.com/volcengine/ark-runtime-go/arkruntime/model"
	"github.com/volcengine/ark-runtime-go/arkruntime/model/chat"
)

const maxAttempts = 3

func errorStatus(err error) (int, bool) {
	var apiErr *arkmodel.APIError
	if errors.As(err, &apiErr) {
		return apiErr.HTTPStatusCode, true
	}
	var requestErr *arkmodel.RequestError
	if errors.As(err, &requestErr) {
		return requestErr.HTTPStatusCode, true
	}
	return 0, false
}

func isRetryableStatus(status int) bool {
	return status == 429 || status >= 500
}

func retryDelay(attempt int) time.Duration {
	return time.Duration(1<<(attempt-1)) * time.Second
}

func consumeStream(stream interface {
	Recv() (*chat.ChatCompletionStreamResponse, error)
	Close() error
}, received *bool) error {
	defer stream.Close()
	for {
		recv, err := stream.Recv()
		if err == io.EOF {
			return nil
		}
		if err != nil {
			return err
		}
		if len(recv.Choices) == 0 {
			continue
		}
		if content := recv.Choices[0].Delta.Content.Or(""); content != "" {
			fmt.Print(content)
			*received = true
		}
		if recv.Choices[0].FinishReason.IsSet() {
			fmt.Printf("\nfinish_reason: %s\n", recv.Choices[0].FinishReason.Value)
		}
	}
}

func main() {
	client := arkruntime.NewClientWithApiKey(
		os.Getenv("ARK_API_KEY"),
		// The base URL for model invocation
		arkruntime.WithBaseUrl("https://ark.cn-beijing.volces.com/api/v3"),
	)
	ctx := context.Background()

	fmt.Println("----- streaming request -----")
	req := &chat.ChatCompletionRequest{
		// Replace with Model ID
		Model: "doubao-seed-2-2-turbo-261215",
		Messages: []chat.ChatCompletionRequestMessage{
			systemMessage("你是 AI 人工智能助手"),
			userMessage("常见的十字花科植物有哪些？"),
		},
	}

	for attempt := 1; attempt <= maxAttempts; attempt++ {
		stream, err := client.CreateChatCompletionStream(ctx, req)
		if err != nil {
			status, hasStatus := errorStatus(err)
			if hasStatus && isRetryableStatus(status) && attempt < maxAttempts {
				delay := retryDelay(attempt)
				fmt.Printf("retryable stream chat error (status=%d), retrying in %s: %v\n", status, delay, err)
				time.Sleep(delay)
				continue
			}
			fmt.Printf("stream chat error (status=%d, retryable=%t): %v\n", status, hasStatus && isRetryableStatus(status), err)
			return
		}

		received := false
		err = consumeStream(stream, &received)
		if err == nil {
			return
		}
		status, hasStatus := errorStatus(err)
		if hasStatus && isRetryableStatus(status) && attempt < maxAttempts && !received {
			delay := retryDelay(attempt)
			fmt.Printf("\nretryable stream chat error (status=%d), retrying in %s: %v\n", status, delay, err)
			time.Sleep(delay)
			continue
		}
		fmt.Printf("\nstream chat error (status=%d, retryable=%t): %v\n", status, hasStatus && isRetryableStatus(status), err)
		return
	}
}

func systemMessage(content string) chat.ChatCompletionRequestMessage {
	return chat.ChatCompletionRequestMessage{
		OneOf: chat.NewChatCompletionRequestSystemMessageChatCompletionRequestMessageSum(
			chat.ChatCompletionRequestSystemMessage{
				Role:    chat.ChatCompletionRequestSystemMessageRoleSystem,
				Content: chat.NewStringChatCompletionMessageContent(content),
			},
		),
	}
}
func userMessage(content string) chat.ChatCompletionRequestMessage {
	return chat.ChatCompletionRequestMessage{
		OneOf: chat.NewChatCompletionRequestUserMessageChatCompletionRequestMessageSum(
			chat.ChatCompletionRequestUserMessage{
				Role:    chat.ChatCompletionRequestUserMessageRoleUser,
				Content: chat.NewOptNilChatCompletionMessageContent(chat.NewStringChatCompletionMessageContent(content)),
			},
		),
	}
}
```

**选项：Java**

```Java
package com.volcengine.ark.runtime;

import com.volcengine.ark.runtime.models.chat.*;
import com.volcengine.ark.runtime.exception.ArkHttpException;
import com.volcengine.ark.runtime.service.ArkService;
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.atomic.AtomicBoolean;


public class ChatCompletionsExample {
    private static final int MAX_ATTEMPTS = 3;

    private static boolean isRetryable(ArkHttpException error) {
        return error.statusCode == 429 || error.statusCode >= 500;
    }

    public static void main(String[] args) {

        String apiKey = System.getenv("ARK_API_KEY");
        // The base URL for model invocation
        ArkService service = ArkService.builder().apiKey(apiKey)
                .baseUrl("https://ark.cn-beijing.volces.com/api/v3")
                .build();

        System.out.println("----- streaming request -----");
        final List<ChatCompletionRequestMessage> streamMessages = new ArrayList<>();
        final ChatCompletionRequestMessage streamSystemMessage = ChatCompletionRequestSystemMessage.builder().role(ChatCompletionRequestMessageType.SYSTEM).content(ChatCompletionMessageContent.ofString("你是 AI 人工智能助手")).build();
        final ChatCompletionRequestMessage streamUserMessage = ChatCompletionRequestUserMessage.builder().role(ChatCompletionRequestMessageType.USER).content(ChatCompletionMessageContent.ofString("常见的十字花科植物有哪些？")).build();
        streamMessages.add(streamSystemMessage);
        streamMessages.add(streamUserMessage);

        ChatCompletionRequest streamChatCompletionRequest = ChatCompletionRequest.builder()
               .model("doubao-seed-2-2-turbo-261215") // Replace with Model ID
               .messages(streamMessages)
               .build();

        for (int attempt = 1; attempt <= MAX_ATTEMPTS; attempt++) {
            AtomicBoolean received = new AtomicBoolean(false);
            try {
                service.streamChatCompletion(streamChatCompletionRequest)
                        .blockingForEach(choice -> {
                            if (!choice.getChoices().isEmpty()) {
                                ChatCompletionStreamResponseChoice streamChoice = choice.getChoices().get(0);
                                String content = streamChoice.getDelta().getContent();
                                if (content != null && !content.isEmpty()) {
                                    System.out.print(content);
                                    received.set(true);
                                }
                                if (streamChoice.getFinishReason() != null) {
                                    System.out.println("\nfinish_reason: " + streamChoice.getFinishReason().getValue());
                                }
                            }
                        });
                break;
            } catch (ArkHttpException e) {
                boolean retryable = isRetryable(e);
                if (received.get()) {
                    System.out.printf("%nStream error after partial output (status=%d), not retrying: %s%n", e.statusCode, e);
                    break;
                }
                if (retryable && attempt < MAX_ATTEMPTS) {
                    long delayMs = (1L << (attempt - 1)) * 1000L;
                    System.out.printf("Retryable error (status=%d), retrying in %dms: %s%n", e.statusCode, delayMs, e);
                    try {
                        Thread.sleep(delayMs);
                    } catch (InterruptedException interrupted) {
                        Thread.currentThread().interrupt();
                        break;
                    }
                    continue;
                }
                if (retryable) {
                    System.out.printf("Retries exhausted for retryable error (status=%d): %s%n", e.statusCode, e);
                } else {
                    System.out.printf("Non-retryable error (status=%d): %s%n", e.statusCode, e);
                }
                break;
            } catch (RuntimeException e) {
                if (received.get()) {
                    System.out.printf("%nStream error after partial output, not retrying: %s%n", e);
                } else {
                    System.out.printf("Non-retryable stream error: %s%n", e);
                }
                break;
            }
        }

        // shutdown service
        service.shutdownExecutor();
    }

}
```

**选项：Responses API**

**选项：Python**

```Python
import os
import time
from arkruntime import Ark
from arkruntime._exceptions import ArkAPIError
from arkruntime.types.responses.response_completed_event import ResponseCompletedEvent
from arkruntime.types.responses.response_error_event import ResponseErrorEvent
from arkruntime.types.responses.response_failed_event import ResponseFailedEvent
from arkruntime.types.responses.response_incomplete_event import ResponseIncompleteEvent
from arkruntime.types.responses.response_text_delta_event import ResponseTextDeltaEvent

MAX_ATTEMPTS = 3

def is_retryable(status_code: int) -> bool:
    return status_code == 429 or status_code >= 500

# Initialize the Ark client
client = Ark(
    # The base URL for model invocation
    base_url="https://ark.cn-beijing.volces.com/api/v3",
    api_key=os.getenv("ARK_API_KEY"),
)

# Streaming with retry on retryable API errors
for attempt in range(1, MAX_ATTEMPTS + 1):
    received = False
    stream_failed = False
    try:
        with client.responses.create(
            # Replace with Model ID
            model="doubao-seed-2-2-turbo-261215",
            input=[
                {"role": "system", "content": "你是 AI 人工智能助手"},
                {"role": "user", "content": "常见的十字花科植物有哪些？"},
            ],
            stream=True,
        ) as response:
            for event in response:
                if isinstance(event, ResponseTextDeltaEvent):
                    if event.delta:
                        print(event.delta, end="")
                        received = True
                elif isinstance(event, ResponseCompletedEvent):
                    print("\nstatus: " + str(event.response.status))
                elif isinstance(event, ResponseIncompleteEvent):
                    print("\nstatus: " + str(event.response.status))
                    if event.response.incomplete_details:
                        print("incomplete_details: " + str(event.response.incomplete_details))
                elif isinstance(event, ResponseFailedEvent):
                    stream_failed = True
                    error = event.response.error
                    detail = f"{error.code}: {error.message}" if error else "no error details"
                    if received:
                        print(f"\nStream error after partial output (status={event.response.status}), not retrying: {detail}")
                    else:
                        print(f"\nStream failed (status={event.response.status}): {detail}")
                    break
                elif isinstance(event, ResponseErrorEvent):
                    stream_failed = True
                    detail = f"{event.code}: {event.message}" if event.code else event.message
                    if received:
                        print(f"\nStream error after partial output, not retrying: {detail}")
                    else:
                        print(f"\nStream error: {detail}")
                    break
        if stream_failed:
            break
        print()
        break
    except ArkAPIError as error:
        status_code = getattr(error, "status_code", None)
        retryable = status_code is not None and is_retryable(status_code)
        if received:
            print(f"\nStream error after partial output (status={status_code}), not retrying: {error}")
            break
        if retryable and attempt < MAX_ATTEMPTS:
            delay_seconds = 2 ** (attempt - 1)
            print(f"Retryable error (status={status_code}), retrying in {delay_seconds}s: {error}")
            time.sleep(delay_seconds)
            continue
        if retryable:
            print(f"Retries exhausted for retryable error (status={status_code}): {error}")
        else:
            print(f"Non-retryable error (status={status_code}): {error}")
        break
```

**选项：Go**

```Go
package main

import (
	"context"
	"errors"
	"fmt"
	"io"
	"os"
	"time"

	"github.com/volcengine/ark-runtime-go/arkruntime"
	arkmodel "github.com/volcengine/ark-runtime-go/arkruntime/model"
	"github.com/volcengine/ark-runtime-go/arkruntime/model/responses"
)

const maxAttempts = 3

func errorStatus(err error) (int, bool) {
	var apiErr *arkmodel.APIError
	if errors.As(err, &apiErr) {
		return apiErr.HTTPStatusCode, true
	}
	var requestErr *arkmodel.RequestError
	if errors.As(err, &requestErr) {
		return requestErr.HTTPStatusCode, true
	}
	return 0, false
}

func isRetryableStatus(status int) bool {
	return status == 429 || status >= 500
}

func retryDelay(attempt int) time.Duration {
	return time.Duration(1<<(attempt-1)) * time.Second
}

func consumeStream(stream interface {
	Recv() (*responses.ResponseStreamEvent, error)
	Close() error
}, received *bool) (bool, error) {
	defer stream.Close()
	for {
		event, err := stream.Recv()
		if err == io.EOF {
			return false, nil
		}
		if err != nil {
			return false, err
		}
		if handleEvent(event, received) {
			return true, nil
		}
	}
}

func handleEvent(event *responses.ResponseStreamEvent, received *bool) bool {
	switch event.OneOf.Type {
	case responses.ResponseTextDeltaEventResponseStreamEventSum:
		if delta := event.OneOf.ResponseTextDeltaEvent.Delta.Or(""); delta != "" {
			fmt.Print(delta)
			*received = true
		}
	case responses.ResponseCompletedEventResponseStreamEventSum:
		response := event.OneOf.ResponseCompletedEvent.Response
		fmt.Printf("\nstatus: %s\n", response.Status.Or(responses.ResponseStatusCompleted))
	case responses.ResponseIncompleteEventResponseStreamEventSum:
		response := event.OneOf.ResponseIncompleteEvent.Response
		fmt.Printf("\nstatus: %s\n", response.Status.Or(responses.ResponseStatusIncomplete))
		if details, ok := response.IncompleteDetails.Get(); ok {
			fmt.Printf("incomplete_details: %+v\n", details)
		}
	case responses.ResponseFailedEventResponseStreamEventSum:
		response := event.OneOf.ResponseFailedEvent.Response
		detail := "no error details"
		if responseErr, ok := response.Error.Get(); ok {
			detail = fmt.Sprintf("%s: %s", responseErr.Code, responseErr.Message)
		}
		if *received {
			fmt.Printf("\nStream error after partial output (status=%s), not retrying: %s\n", response.Status.Or(responses.ResponseStatusFailed), detail)
		} else {
			fmt.Printf("\nStream failed (status=%s): %s\n", response.Status.Or(responses.ResponseStatusFailed), detail)
		}
		return true
	case responses.ResponseErrorEventResponseStreamEventSum:
		errEvent := event.OneOf.ResponseErrorEvent
		detail := errEvent.Message
		if code, ok := errEvent.Code.Get(); ok && code != "" {
			detail = fmt.Sprintf("%s: %s", code, detail)
		}
		if *received {
			fmt.Printf("\nStream error after partial output, not retrying: %s\n", detail)
		} else {
			fmt.Printf("\nStream error: %s\n", detail)
		}
		return true
	}
	return false
}

func main() {
	client := arkruntime.NewClientWithApiKey(
		os.Getenv("ARK_API_KEY"),
		// The base URL for model invocation
		arkruntime.WithBaseUrl("https://ark.cn-beijing.volces.com/api/v3"),
	)
	ctx := context.Background()
	req := &responses.ResponsesRequest{
		// Replace with Model ID
		Model: "doubao-seed-2-2-turbo-261215",
		Input: responses.NewInputItemArrayResponsesInput([]responses.InputItem{
			easyMessage(responses.MessageRoleSystem, "你是 AI 人工智能助手"),
			easyMessage(responses.MessageRoleUser, "常见的十字花科植物有哪些？"),
		}),
	}

	for attempt := 1; attempt <= maxAttempts; attempt++ {
		stream, err := client.CreateResponsesStream(ctx, req)
		if err != nil {
			status, hasStatus := errorStatus(err)
			retryable := hasStatus && isRetryableStatus(status)
			if retryable && attempt < maxAttempts {
				delay := retryDelay(attempt)
				fmt.Printf("Retryable error (status=%d), retrying in %s: %v\n", status, delay, err)
				time.Sleep(delay)
				continue
			}
			if retryable {
				fmt.Printf("Retries exhausted for retryable error (status=%d): %v\n", status, err)
			} else {
				fmt.Printf("Non-retryable error (status=%d): %v\n", status, err)
			}
			return
		}

		received := false
		streamFailed, err := consumeStream(stream, &received)
		if streamFailed {
			return
		}
		if err == nil {
			fmt.Println()
			return
		}
		status, hasStatus := errorStatus(err)
		retryable := hasStatus && isRetryableStatus(status)
		if received {
			fmt.Printf("\nStream error after partial output (status=%d), not retrying: %v\n", status, err)
			return
		}
		if retryable && attempt < maxAttempts {
			delay := retryDelay(attempt)
			fmt.Printf("Retryable error (status=%d), retrying in %s: %v\n", status, delay, err)
			time.Sleep(delay)
			continue
		}
		if retryable {
			fmt.Printf("Retries exhausted for retryable error (status=%d): %v\n", status, err)
		} else {
			fmt.Printf("Non-retryable error (status=%d): %v\n", status, err)
		}
		return
	}
}

func easyMessage(role responses.MessageRole, content string) responses.InputItem {
	return responses.InputItem{
		OneOf: responses.NewItemEasyMessageInputItemSum(
			responses.ItemEasyMessage{
				Role:    responses.NewOptMessageRole(role),
				Content: responses.NewStringMessageContent(content),
			},
		),
	}
}
```

**选项：Java**

```Java
package com.ark.example;

import com.volcengine.ark.runtime.exception.ArkHttpException;
import com.volcengine.ark.runtime.models.responses.*;
import com.volcengine.ark.runtime.service.ArkService;
import java.util.Arrays;
import java.util.concurrent.atomic.AtomicBoolean;

public class ResponsesTextGenerationExceptionHandlingExample {
    private static final int MAX_ATTEMPTS = 3;

    private static boolean isRetryable(ArkHttpException error) {
        return error.statusCode == 429 || error.statusCode >= 500;
    }

    private static String responseStatus(Response response) {
        if (response == null || response.getStatus() == null) {
            return "unknown";
        }
        return response.getStatus().getValue();
    }

    public static void main(String[] args) {
        String apiKey = System.getenv("ARK_API_KEY");
        // The base URL for model invocation
        ArkService arkService = ArkService.builder().apiKey(apiKey)
                .baseUrl("https://ark.cn-beijing.volces.com/api/v3")
                .build();

        ResponsesRequest request = ResponsesRequest.builder()
                // Replace with Model ID
                .model("doubao-seed-2-2-turbo-261215")
                .stream(true)
                .input(ResponsesInput.ofList(Arrays.asList(
                        ItemEasyMessage.builder().role(MessageRole.SYSTEM)
                                .content(MessageContent.ofString("你是 AI 人工智能助手")).build(),
                        ItemEasyMessage.builder().role(MessageRole.USER)
                                .content(MessageContent.ofString("常见的十字花科植物有哪些？")).build())))
                .build();

        for (int attempt = 1; attempt <= MAX_ATTEMPTS; attempt++) {
            AtomicBoolean received = new AtomicBoolean(false);
            AtomicBoolean streamFailed = new AtomicBoolean(false);
            try {
                arkService.streamResponse(request)
                        .blockingForEach(event -> {
                            if (streamFailed.get()) {
                                return;
                            }
                            if (event instanceof ResponseTextDeltaEvent) {
                                String delta = ((ResponseTextDeltaEvent) event).getDelta();
                                if (delta != null && !delta.isEmpty()) {
                                    System.out.print(delta);
                                    received.set(true);
                                }
                            } else if (event instanceof ResponseCompletedEvent) {
                                Response response = ((ResponseCompletedEvent) event).getResponse();
                                System.out.println("\nstatus: " + responseStatus(response));
                            } else if (event instanceof ResponseIncompleteEvent) {
                                Response response = ((ResponseIncompleteEvent) event).getResponse();
                                System.out.println("\nstatus: " + responseStatus(response));
                                if (response != null && response.getIncompleteDetails() != null) {
                                    System.out.println("incomplete_details: " + response.getIncompleteDetails());
                                }
                            } else if (event instanceof ResponseFailedEvent) {
                                Response response = ((ResponseFailedEvent) event).getResponse();
                                String detail = "no error details";
                                if (response != null && response.getError() != null) {
                                    detail = response.getError().getCode() + ": " + response.getError().getMessage();
                                }
                                if (received.get()) {
                                    System.out.printf("%nStream error after partial output (status=%s), not retrying: %s%n", responseStatus(response), detail);
                                } else {
                                    System.out.printf("%nStream failed (status=%s): %s%n", responseStatus(response), detail);
                                }
                                streamFailed.set(true);
                            } else if (event instanceof ResponseErrorEvent) {
                                ResponseErrorEvent errorEvent = (ResponseErrorEvent) event;
                                String detail = errorEvent.getMessage();
                                if (errorEvent.getCode() != null && !errorEvent.getCode().isEmpty()) {
                                    detail = errorEvent.getCode() + ": " + detail;
                                }
                                if (received.get()) {
                                    System.out.printf("%nStream error after partial output, not retrying: %s%n", detail);
                                } else {
                                    System.out.printf("%nStream error: %s%n", detail);
                                }
                                streamFailed.set(true);
                            }
                        });
                if (streamFailed.get()) {
                    break;
                }
                System.out.println();
                break;
            } catch (ArkHttpException e) {
                boolean retryable = isRetryable(e);
                if (received.get()) {
                    System.out.printf("%nStream error after partial output (status=%d), not retrying: %s%n", e.statusCode, e);
                    break;
                }
                if (retryable && attempt < MAX_ATTEMPTS) {
                    long delaySeconds = 1L << (attempt - 1);
                    System.out.printf("Retryable error (status=%d), retrying in %ds: %s%n", e.statusCode, delaySeconds, e);
                    try {
                        Thread.sleep(delaySeconds * 1000L);
                    } catch (InterruptedException interrupted) {
                        Thread.currentThread().interrupt();
                        break;
                    }
                    continue;
                }
                if (retryable) {
                    System.out.printf("Retries exhausted for retryable error (status=%d): %s%n", e.statusCode, e);
                } else {
                    System.out.printf("Non-retryable error (status=%d): %s%n", e.statusCode, e);
                }
                break;
            } catch (RuntimeException e) {
                if (received.get()) {
                    System.out.printf("%nStream error after partial output, not retrying: %s%n", e);
                } else {
                    System.out.printf("Non-retryable stream error: %s%n", e);
                }
                break;
            }
        }

        // shutdown service
        arkService.shutdownExecutor();
    }
}
```

**选项：Messages API**

**选项：Python**

```Python
import os
import time

from anthropic import Anthropic, APIConnectionError, APIStatusError

MAX_ATTEMPTS = 3

def is_retryable(status_code: int) -> bool:
    return status_code == 429 or status_code >= 500

# Disable the SDK built-in retries so this example controls retry attempts.
client = Anthropic(
    api_key=os.environ["ARK_API_KEY"],
    # The base URL for model invocation
    base_url="https://ark.cn-beijing.volces.com/api/compatible",
    max_retries=0,
)

for attempt in range(1, MAX_ATTEMPTS + 1):
    received = False
    try:
        with client.messages.stream(
            # Replace with Model ID
            model="doubao-seed-2-2-turbo-261215",
            system="你是 AI 人工智能助手",
            max_tokens=4096,
            messages=[
                {"role": "user", "content": "常见的十字花科植物有哪些？"}
            ],
        ) as stream:
            for text in stream.text_stream:
                if text:
                    print(text, end="", flush=True)
                    received = True
            message = stream.get_final_message()
        print()
        print("stop_reason:", message.stop_reason)
        break
    except APIStatusError as error:
        status_code = error.status_code
        retryable = is_retryable(status_code)
        if received:
            print(f"\nStream error after partial output (status={status_code}), not retrying: {error}")
            break
        if retryable and attempt < MAX_ATTEMPTS:
            delay_seconds = 2 ** (attempt - 1)
            print(f"Retryable error (status={status_code}), retrying in {delay_seconds}s: {error}")
            time.sleep(delay_seconds)
            continue
        if retryable:
            print(f"Retries exhausted for retryable error (status={status_code}): {error}")
        else:
            print(f"Non-retryable error (status={status_code}): {error}")
        break
    except APIConnectionError as error:
        if received:
            print(f"\nStream error after partial output, not retrying: {error}")
        else:
            print(f"Non-retryable connection error: {error}")
        break
```

**选项：Go**

```Go
package main

import (
	"context"
	"errors"
	"fmt"
	"os"
	"time"

	"github.com/anthropics/anthropic-sdk-go"
	"github.com/anthropics/anthropic-sdk-go/option"
)

const maxAttempts = 3

func errorStatus(err error) (int, bool) {
	var apiErr *anthropic.Error
	if errors.As(err, &apiErr) {
		return apiErr.StatusCode, true
	}
	return 0, false
}

func isRetryableStatus(status int) bool {
	return status == 429 || status >= 500
}

func retryDelay(attempt int) time.Duration {
	return time.Duration(1<<(attempt-1)) * time.Second
}

func main() {
	// Disable the SDK built-in retries so this example controls retry attempts.
	client := anthropic.NewClient(
		option.WithAPIKey(os.Getenv("ARK_API_KEY")),
		// The base URL for model invocation
		option.WithBaseURL("https://ark.cn-beijing.volces.com/api/compatible"),
		option.WithMaxRetries(0),
	)

	system := anthropic.TextBlockParam{Text: "你是 AI 人工智能助手"}
	params := anthropic.MessageNewParams{
		// Replace with Model ID
		Model:     "doubao-seed-2-2-turbo-261215",
		System:    []anthropic.TextBlockParam{system},
		MaxTokens: 4096,
		Messages: []anthropic.MessageParam{
			anthropic.NewUserMessage(anthropic.NewTextBlock("常见的十字花科植物有哪些？")),
		},
	}
	ctx := context.Background()

	for attempt := 1; attempt <= maxAttempts; attempt++ {
		stream := client.Messages.NewStreaming(ctx, params)
		received := false
		for stream.Next() {
			event := stream.Current()
			switch event.Type {
			case "content_block_delta":
				if event.Delta.Type == "text_delta" && event.Delta.Text != "" {
					fmt.Print(event.Delta.Text)
					received = true
				}
			case "message_delta":
				if event.Delta.StopReason != "" {
					fmt.Printf("\nstop_reason: %s\n", event.Delta.StopReason)
				}
			}
		}
		streamErr := stream.Err()
		stream.Close()
		if streamErr == nil {
			fmt.Println()
			return
		}

		status, hasStatus := errorStatus(streamErr)
		retryable := hasStatus && isRetryableStatus(status)
		if received {
			fmt.Printf("\nStream error after partial output (status=%d), not retrying: %v\n", status, streamErr)
			return
		}
		if retryable && attempt < maxAttempts {
			delay := retryDelay(attempt)
			fmt.Printf("Retryable error (status=%d), retrying in %s: %v\n", status, delay, streamErr)
			time.Sleep(delay)
			continue
		}
		if retryable {
			fmt.Printf("Retries exhausted for retryable error (status=%d): %v\n", status, streamErr)
		} else {
			fmt.Printf("Non-retryable error (status=%d): %v\n", status, streamErr)
		}
		return
	}
}
```

**选项：Java**

```Java
import com.anthropic.client.AnthropicClient;
import com.anthropic.client.okhttp.AnthropicOkHttpClient;
import com.anthropic.core.http.StreamResponse;
import com.anthropic.errors.AnthropicException;
import com.anthropic.errors.AnthropicIoException;
import com.anthropic.errors.AnthropicServiceException;
import com.anthropic.models.messages.MessageCreateParams;
import com.anthropic.models.messages.MessageParam;
import com.anthropic.models.messages.RawContentBlockDelta;
import com.anthropic.models.messages.RawMessageStreamEvent;
import java.util.concurrent.atomic.AtomicBoolean;

public class MessagesTextGenerationExceptionHandlingExample {
    private static final int MAX_ATTEMPTS = 3;

    private static boolean isRetryable(int statusCode) {
        return statusCode == 429 || statusCode >= 500;
    }

    public static void main(String[] args) {
        // Disable the SDK built-in retries so this example controls retry attempts.
        AnthropicClient client = AnthropicOkHttpClient.builder()
                .apiKey(System.getenv("ARK_API_KEY"))
                // The base URL for model invocation
                .baseUrl("https://ark.cn-beijing.volces.com/api/compatible")
                .maxRetries(0)
                .build();
        try {
            MessageCreateParams params = MessageCreateParams.builder()
                    // Replace with Model ID
                    .model("doubao-seed-2-2-turbo-261215")
                    .system("你是 AI 人工智能助手")
                    .maxTokens(4096)
                    .addMessage(MessageParam.ofUser("常见的十字花科植物有哪些？"))
                    .build();

            for (int attempt = 1; attempt <= MAX_ATTEMPTS; attempt++) {
                AtomicBoolean received = new AtomicBoolean(false);
                try {
                    try (StreamResponse<RawMessageStreamEvent> stream = client.messages().createStreaming(params)) {
                        for (RawMessageStreamEvent event : stream) {
                            if (event.isContentBlockDelta()) {
                                RawContentBlockDelta delta = event.asContentBlockDelta().delta();
                                if (delta.isText()) {
                                    String text = delta.asText().text();
                                    if (text != null && !text.isEmpty()) {
                                        System.out.print(text);
                                        received.set(true);
                                    }
                                }
                            } else if (event.isMessageDelta()) {
                                event.asMessageDelta().delta().stopReason()
                                        .ifPresent(reason -> System.out.println("\nstop_reason: " + reason.asString()));
                            } else if (event.isMessageStop()) {
                                break;
                            }
                        }
                    }
                    System.out.println();
                    break;
                } catch (AnthropicServiceException e) {
                    int statusCode = e.statusCode();
                    boolean retryable = isRetryable(statusCode);
                    if (received.get()) {
                        System.out.printf("%nStream error after partial output (status=%d), not retrying: %s%n", statusCode, e);
                        break;
                    }
                    if (retryable && attempt < MAX_ATTEMPTS) {
                        long delaySeconds = 1L << (attempt - 1);
                        System.out.printf("Retryable error (status=%d), retrying in %ds: %s%n", statusCode, delaySeconds, e);
                        try {
                            Thread.sleep(delaySeconds * 1000L);
                        } catch (InterruptedException interrupted) {
                            Thread.currentThread().interrupt();
                            break;
                        }
                        continue;
                    }
                    if (retryable) {
                        System.out.printf("Retries exhausted for retryable error (status=%d): %s%n", statusCode, e);
                    } else {
                        System.out.printf("Non-retryable error (status=%d): %s%n", statusCode, e);
                    }
                    break;
                } catch (AnthropicIoException e) {
                    if (received.get()) {
                        System.out.printf("%nStream error after partial output, not retrying: %s%n", e);
                    } else {
                        System.out.printf("Non-retryable connection error: %s%n", e);
                    }
                    break;
                } catch (AnthropicException e) {
                    if (received.get()) {
                        System.out.printf("%nStream error after partial output, not retrying: %s%n", e);
                    } else {
                        System.out.printf("Non-retryable stream error: %s%n", e);
                    }
                    break;
                }
            }
        } finally {
            client.close();
        }
    }
}
```

三个 API 各提供 Python/Go/Java 示例（共 9 个）：Chat 与 Responses 使用 Ark SDK，Messages 使用 Anthropic 官方 SDK 并显式关闭默认重试；对 429/5xx 退避重试，参数错误与已收到部分内容后不再重试。错误分类与终态判断见 [如何判断成功](#text-generation-success)。

<span id="10b8a01c"></span>
<span id="19b5e705"></span>
### 相关能力

- <span id="a1d6b42a"></span>**深度思考**：深度思考的档位、模型差异与思考长度配置见 [深度思考](https://ark.volcengine.com/docs/deep-thinking)。
- <span id="39a7195c"></span>**工具调用**：工具定义、调用循环与结果回传见 [工具调用](https://ark.volcengine.com/docs/tools-overview)，函数调用与联网搜索参数限制分别见 [Function Calling](https://ark.volcengine.com/docs/function-calling) 与 [联网搜索工具](https://ark.volcengine.com/docs/web-search)。
- **上下文缓存**：上下文缓存的模式、门槛与使用限制见 [上下文缓存](https://ark.volcengine.com/docs/context-cache)；本页只在 usage 中读取 `cached_tokens`。
- <span id="4f8038b1"></span>**批量推理**：批量任务接入与限制见 [批量推理](https://ark.volcengine.com/docs/batch-inference)。
- **上下文管理**：长对话裁剪、上下文窗口与最大输入/输出长度的完整规则见 [上下文管理](https://ark.volcengine.com/docs/context-management)。
- <span id="8783d86f"></span><span id="async-output"></span>**异步调用**：异步调用方式与示例见 [SDK 常见使用示例](https://ark.volcengine.com/docs/sdk-common-examples#async-call)。
- **提示词工程**：提示词优化与 Prompt Pilot 见 [提示词工程](https://ark.volcengine.com/docs/prompt-engineering)。
- <span id="1d4349e1"></span>**错误码**：错误码分类、含义与排查建议见 [错误码](https://ark.volcengine.com/docs/error-codes)。

<span id="ca2551d7"></span>
## 使用说明与限制

<span id="text-generation-success"></span>
### 如何判断成功

运行后，Chat 可看 `choices[0].message.content`、Responses 看 `output`、Messages 看 `content`，并读取 `usage`、`finish_reason` / `status` / `stop_reason`；返回文本非空且 usage 可读取即完成最小验证。401/403/400/404 等错误码排查见 [错误码](https://ark.volcengine.com/docs/error-codes)，429 按 [突发流量处理最佳实践](https://ark.volcengine.com/docs/traffic-burst-handling-best-practices) 退避，截断按下表判断并按 [续写模式](https://ark.volcengine.com/docs/continuation-mode) 处理。

| 维度 | Chat API | Responses API | Messages API |
| --- | --- | --- | --- |
|**正常结束** | **choices[].finish_reason** | 完成： | 停止生成： | \
| | **choices[].message.content** | **status** | **stop_reason** | \
| | **usage** | **output** | **content** | \
| |  | **usage** | **usage** | \
|**↳ 字段** |  |  |  |
|**正常结束** | **choices[].finish_reason**：`stop` | **status**：`completed` | **stop_reason**：表示停止原因，具体取值以 Messages API 参考为准 | \
| | **choices[].message.content**：完整回答 | **output**：响应完整生成 | **content**：可读取 | \
| | **usage**：可读取完整用量 | **usage**：可读取完整用量 | **usage**：可读取 | \
|**↳ 字段取值** |  |  |  |
|**正常结束** | 无需重试 | 无需重试 | 读取 **content** 与 **usage**，并按 **stop_reason** 判断是否截断或停止 | \
|**↳ 异常处理** |  |  |  |
|**长度截断** | **choices[].finish_reason** | 未完成： | 停止生成： | \
| | **choices[].message.content** | **status** | **stop_reason** | \
| |  | **incomplete_details.reason** |  | \
| |  | **usage** |  | \
|**↳ 字段** |  |  |  |
|**长度截断** | **choices[].finish_reason**：`length` | **status**：`incomplete`，响应未完整生成，可能是部分结果 | **stop_reason**：表示停止原因，具体取值以 Messages API 参考为准；截断时按 **stop_reason** 判断是否截断 | \
| | **choices[].message.content**：可能不完整；回答或思维链被截断，非完整结果 | **incomplete_details.reason**：未完成原因 |  | \
| |  | **usage**：可读取 |  | \
|**↳ 字段取值** |  |  |  |
|**长度截断** | 按业务决定保留部分结果、提高长度或续写；调整长度或续写后再请求，避免原样重试 | 读取 **incomplete_details.reason**，决定保留部分结果或调整长度；调整 **max_output_tokens** 或输入后再请求 | 截断时按 **stop_reason** 判断是否截断或续写，并调整长度或输入后再请求 | \
|**↳ 异常处理** |  |  |  |
|**内容过滤** | **choices[].finish_reason** | 未完成： | — | \
| | **moderation_hit_type** | **status** |  | \
| |  | **incomplete_details.reason** |  | \
| |  | **usage** |  | \
|**↳ 字段** |  |  |  |
|**内容过滤** | **choices[].finish_reason**：`content_filter`，输出被内容策略中止 | **status**：`incomplete` | — | \
| | **moderation_hit_type**：审核命中类型 | **incomplete_details.reason**：内容过滤原因（`content_filter`，具体取值以 Responses API 参考为准） |  | \
| |  | **usage**：可读取 |  | \
|**↳ 字段取值** |  |  |  |
|**内容过滤** | 按审核结果调整输入或终止；不建议原样重试 | 读取 **incomplete_details.reason**，按原因调整输入或终止；具体处理以 Responses API 参考为准 | — | \
|**↳ 异常处理** |  |  |  |
|**工具调用** | **choices[].finish_reason** | **output**（含 `function_call` 输出） | 停止生成： | \
| | **choices[].message.tool_calls** | **tools** | **stop_reason** | \
| |  | **tool_choice** | **content** | \
| |  |  | **usage** | \
|**↳ 字段** |  |  |  |
|**工具调用** | **choices[].finish_reason**：`tool_calls`，模型请求调用工具，尚未完成用户任务 | **output**：包含 `function_call` 项（**type**：`function_call`，具体字段以 Responses API 参考为准）；模型请求调用工具，尚未完成用户任务 | **stop_reason**：`tool_use`，模型请求调用工具，尚未完成用户任务 | \
| | **choices[].message.tool_calls**：模型返回的工具调用 | **tools**：工具列表 | **content**：含 `tool_use` 内容块（**type**：`tool_use`，具体字段以 Messages API 参考为准） | \
| |  | **tool_choice**：工具调用策略 | **usage**：可读取 | \
|**↳ 字段取值** |  |  |  |
|**工具调用** | 执行工具并回传 tool 消息；按工具调用流程继续，不直接重试原请求 | 执行工具并回传 **function_call_output**（关联 **call_id**）继续请求；按工具调用流程继续，不直接重试原请求 | 执行工具并回传 **tool_result**（关联 **tool_use_id**）继续请求；按工具调用流程继续，不直接重试原请求 | \
|**↳ 异常处理** |  |  |  |
|**失败 / 错误响应** | HTTP 错误状态与错误体 | 失败： | 错误响应： | \
| | **error.code** | **status** | **error.type** | \
| | **error.message** | **error.code** | **error.code** | \
| | 其他错误字段与取值以错误码文档/API SoT 为准 | **error.message** | **error.message** | \
| |  | **usage** |  | \
|**↳ 字段** |  |  |  |
|**失败 / 错误响应** | HTTP 错误状态与错误体 | **status**：`failed`，生成失败，未得到完整结果 | HTTP 错误状态与错误体 | \
| | 失败，未得到完整结果 | **error.code**：错误码 | 失败，未得到完整结果 | \
| |  | **error.message**：错误信息 |  | \
| |  | **usage**：用量信息 |  | \
|**↳ 字段取值** |  |  |  |
|**失败 / 错误响应** | 根据错误码修正请求或重试；401/403/400/404 等按错误码文档排查，可重试错误退避重试，参数错误修正后再试 | 根据 **error.code** / **error.message** 修正请求或终止；仅对可重试错误退避重试，参数错误先修正 | 根据错误码修正请求或重试；可重试错误按退避重试，参数错误修正后再试 | \
|**↳ 异常处理** |  |  |  |
|**限流** | HTTP 状态码 | HTTP 状态码 | HTTP 状态码 | \
| | `ServerOverloaded` | `ServerOverloaded` | `ServerOverloaded` | \
| | `RequestBurstTooFast` 等错误码 | `RequestBurstTooFast` 等错误码 | `RequestBurstTooFast` 等错误码 | \
|**↳ 字段** |  |  |  |
|**限流** | HTTP `429`；请求被限流，非模型生成失败 | HTTP `429`；请求被限流，非模型生成失败 | HTTP `429`；请求被限流，非模型生成失败 | \
|**↳ 字段取值** |  |  |  |
|**限流** | 按限流文档退避重试、平滑流量或提交提额工单；指数退避重试，避免高频重试 | 按限流文档退避重试、平滑流量或提交提额工单；指数退避重试，避免高频重试 | 按限流文档退避重试、平滑流量或提交提额工单；指数退避重试，避免高频重试 | \
|**↳ 异常处理** |  |  |  |

表中 `—` 表示本表未列出该 API 的对应判断项，不代表 API 不支持；完整信号见各 API 参考与相关能力页。工具调用与错误响应的字段名、取值及流程因 API 而异，请按所选 API 参考与相关能力页执行。

### 如何查看用量（usage）

未返回的明细字段表示本次响应未提供或未命中。

| 维度 | Chat API | Responses API | Messages API |
| --- | --- | --- | --- |
|**基础 token 用量** | **usage.prompt_tokens**：输入，token | **usage.input_tokens**：输入，token | **usage.input_tokens**：输入，token | \
| | **usage.completion_tokens**：输出，token | **usage.output_tokens**：输出，token | **usage.output_tokens**：输出，token | \
| | **usage.total_tokens**：总 token 用量，token | **usage.total_tokens**：总 token 用量，token |  | \
|**↳ 含义与单位** |  |  |  |
|**基础 token 用量** | **usage.prompt_tokens**：本次请求统计；流式可通过 **stream_options.include_usage** 或模型默认返回 | **usage.input_tokens**：本次响应统计 | **usage.input_tokens**：本次响应统计 | \
| | **usage.completion_tokens**：本次请求统计；流式可通过 **stream_options.include_usage** 或模型默认返回 | **usage.output_tokens**：本次响应统计 | **usage.output_tokens**：本次响应统计 | \
| | **usage.total_tokens**：本次请求统计；流式可通过 **stream_options.include_usage** 或模型默认返回 | **usage.total_tokens**：本次响应统计 |  | \
|**↳ 累计或读取方式** |  |  |  |
|**明细与缓存** | **usage.prompt_tokens_details**：缓存命中与音频 / 文本 / 图片输入明细，token | **usage.input_tokens_details.cached_tokens**：缓存命中 token，token | **usage.cache_read_input_tokens**：缓存读取 token，token | \
| | **usage.completion_tokens_details**：思维链等输出明细，token | **usage.output_tokens_details.reasoning_tokens**：思维链 token，token | **usage.cache_creation_input_tokens**：缓存创建 token（当前固定为 `0`），token | \
| | **usage.tool_usage**：联网搜索工具用量，次数 |  |  | \
|**↳ 含义与单位** |  |  |  |
|**明细与缓存** | **usage.prompt_tokens_details**：本次请求明细 | **usage.input_tokens_details.cached_tokens**：本次响应明细 | **usage.cache_read_input_tokens**：本次响应明细 | \
| | **usage.completion_tokens_details**：本次请求明细 | **usage.output_tokens_details.reasoning_tokens**：本次响应明细 | **usage.cache_creation_input_tokens**：本次响应明细 | \
| | **usage.tool_usage**：本次请求明细 |  |  | \
|**↳ 累计或读取方式** |  |  |  |
|**流式 / 迭代 / 工具用量** | **stream_options.include_usage**：流式输出结束时返回本次请求用量（单位 token）的选项，取值 `true` / `false` | **usage.tool_usage**：工具用量，次数 | **usage.iterations[]**：单次迭代用量，token / 次数 | \
| | **stream_options.chunk_include_usage**：流式每个 chunk 返回截至当前累计用量（单位 token）的选项，取值 `true` / `false` |  | **usage.server_tool_use**：服务端工具用量，次数 | \
|**↳ 含义与单位** |  |  |  |
|**流式 / 迭代 / 工具用量** | **stream_options.include_usage**：本次请求统计；或由模型默认返回 | **usage.tool_usage**：本次响应统计 | **usage.iterations[]**：需按迭代记录读取 | \
| | **stream_options.chunk_include_usage**：累计值，不可逐块相加 |  | **usage.server_tool_use**：本次响应统计 | \
|**↳ 累计或读取方式** |  |  |  |

usage 是用量观测字段，不是费用本身；模型输入、输出、缓存与服务档位单价见 [模型价格](https://ark.volcengine.com/docs/model-pricing)。Token 计数与分词方式见 [分词 API](https://ark.volcengine.com/docs/tokenization-api)。

### 如何评价性能

评价文本生成性能时，可从观测与评测、容量与限流、优化路径、异常保护四方面检查：

- **观测与评测**：在客户端记录请求延迟、首字时间（TTFT）与输出 token 数（吞吐）；延迟、吞吐与性能评测指标及压测方法见 [模型接入指南（LLM） - 性能评测](https://ark.volcengine.com/docs/go-live-benchmark-guide)。
- **容量与限流**：按业务峰值评估 RPM/TPM/并发余量，关注 429、限流错误码与 [模型列表](https://ark.volcengine.com/docs/model-list) 中的模型状态；限流、排队与提额见 [突发流量处理最佳实践](https://ark.volcengine.com/docs/traffic-burst-handling-best-practices)，错误码含义见 [错误码](https://ark.volcengine.com/docs/error-codes)。
- **优化路径**：服务档位（default / fast / flex）的配额、降级与计费见 [在线推理（低延迟）](https://ark.volcengine.com/docs/online-inference-low-latency) 与 [在线推理（低优）](https://ark.volcengine.com/docs/online-inference-flex)。需要降低延迟或 token 消耗时，可结合 [上下文缓存](https://ark.volcengine.com/docs/context-cache)、[上下文管理](https://ark.volcengine.com/docs/context-management)、[提示词工程](https://ark.volcengine.com/docs/prompt-engineering)，离线大批量场景使用 [批量推理](https://ark.volcengine.com/docs/batch-inference)。
- **异常保护**：结合业务 SLA 设置客户端超时；对 429/5xx 使用退避重试，已收到部分流内容后不重试；超时或连接中断按 [流式输出](https://ark.volcengine.com/docs/streaming-output) 处理。

### 其他参数

| 参数/组合 | 配置方式 | 配置效果 | 不适用或限制 |
| --- | --- | --- | --- |
| 采样（**temperature** / **top_p**） | 在请求体设置 **temperature** 或 **top_p**；通常建议只调整二者之一 | 调整采样随机性与核采样阈值；Chat / Responses 默认 **temperature** `1.0`、**top_p** `0.7`；Messages 按模型默认 | `doubao-seed-2-2-turbo-261215`、`coze-2-2-turbo-261215`、`doubao-seed-2-0-pro-260215` 固定 **temperature** `1.0`、**top_p** `0.95` 并忽略手动传值；`kimi-k3-1-pro-261024` 固定 **temperature** `1.0`、**top_p** `0.95`，传入其他值会报错；`deepseek-v4-1-flash` 系列思考模式下 **temperature** 不生效 |
| **instructions**（Responses API） | 在 Responses API 请求体设置 **instructions**（字符串）；Chat API、Messages API 不支持该字段 | 作为系统消息或开发者指令插入模型上下文；响应中通过 **instructions** 回显本次生效的系统指令 | 仅 Responses API 使用 **instructions** 字段；与 **previous_response_id** 一起使用时，上一响应的指令不会延续到下一响应，需每次传入；配置后本轮无法写入或使用缓存：**caching** 配置为 `{"type":"enabled"}` 时报错，传入带缓存的 **previous_response_id** 时 **cached_tokens** 为 `0` |

完整字段类型、必填、默认值与取值范围见 [Chat API](https://ark.volcengine.com/docs/chat-api)、[Responses API](https://ark.volcengine.com/docs/create-model-responses-api) 与 [Messages API](https://ark.volcengine.com/docs/messages-api)。

<span id="b411f06e"></span>
### 数据安全与隐私保护

数据安全、内容审核与应用层加密见 [安全管理总览](https://ark.volcengine.com/docs/security-management-overview)、[内容安全护栏](https://ark.volcengine.com/docs/content-safety-guardrails) 与 [应用层加密](https://ark.volcengine.com/docs/application-layer-encryption-for-inference-session-data)。

<span id="faq"></span>
<span id="901dd971"></span>
## 常见问题

更多通用问题见 [火山方舟常见问题](https://ark.volcengine.com/docs/modelark-faq)。

- [如何关闭深度思考](https://ark.volcengine.com/docs/modelark-faq#text-generation-disable-deep-thinking)
- [Messages API 是否无状态](https://ark.volcengine.com/docs/modelark-faq#messages-api-stateless)
- [输出截断怎么办](https://ark.volcengine.com/docs/modelark-faq#text-generation-output-truncation)
