# DashScope API 参考

> 通过 DashScope API 调用千问模型，查看输入输出参数说明及调用示例。



<Tabs>
  <Tab title="华北2（北京）">
    HTTP 请求地址：

    - 纯文本模型（如qwen-plus）：`POST https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1/services/aigc/text-generation/generation`
    - 多模态模型（如qwen3.7-plus或qwen3-vl-plus）：`POST https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1/services/aigc/multimodal-generation/generation`

    SDK调用的地域配置：

    <Tabs>
      <Tab title="Python代码">
        ```python
        import os
        import dashscope

        # 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
        client = dashscope.Client(
            # 若没有配置环境变量，请用阿里云百炼API Key将下行替换为：api_key="sk-xxx"
            # 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
            api_key=os.getenv("DASHSCOPE_API_KEY"),
            workspace="{WorkspaceId}",
            region="cn-beijing",
        )
        ```
      </Tab>

      <Tab title="Java代码">
        ```java
        import com.alibaba.dashscope.DashScopeClient;

        // 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
        // 文本生成与多模态模型的调用均使用此 client。
        DashScopeClient client = DashScopeClient.builder()
                // 若没有配置环境变量，请用阿里云百炼API Key将下行替换为：.apiKey("sk-xxx")
                // 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                .apiKey(System.getenv("DASHSCOPE_API_KEY"))
                .workspace("{WorkspaceId}")
                .region("cn-beijing")
                .build();
        ```
      </Tab>
    </Tabs>
  </Tab>

  <Tab title="新加坡">
    HTTP 请求地址：

    - 纯文本模型（如qwen-plus）：`POST https://{WorkspaceId}.ap-southeast-1.maas.aliyuncs.com/api/v1/services/aigc/text-generation/generation`
    - 多模态模型（如qwen3.7-plus或qwen3-vl-plus）`POST https://{WorkspaceId}.ap-southeast-1.maas.aliyuncs.com/api/v1/services/aigc/multimodal-generation/generation`

    SDK调用的地域配置：

    <Tabs>
      <Tab title="Python代码">
        ```python
        import os
        import dashscope

        # 以下为新加坡地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
        client = dashscope.Client(
            # 若没有配置环境变量，请用阿里云百炼API Key将下行替换为：api_key="sk-xxx"
            # 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
            api_key=os.getenv("DASHSCOPE_API_KEY"),
            workspace="{WorkspaceId}",
            region="ap-southeast-1",
        )
        ```
      </Tab>

      <Tab title="Java代码">
        ```java
        import com.alibaba.dashscope.DashScopeClient;

        // 以下为新加坡地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
        // 文本生成与多模态模型的调用均使用此 client。
        DashScopeClient client = DashScopeClient.builder()
                // 若没有配置环境变量，请用阿里云百炼API Key将下行替换为：.apiKey("sk-xxx")
                // 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                .apiKey(System.getenv("DASHSCOPE_API_KEY"))
                .workspace("{WorkspaceId}")
                .region("ap-southeast-1")
                .build();
        ```
      </Tab>
    </Tabs>
  </Tab>

  <Tab title="美国（弗吉尼亚）">
    HTTP 请求地址：

    - 纯文本模型（如qwen-plus）：`POST https://{WorkspaceId}.us-east-1.maas.aliyuncs.com/api/v1/services/aigc/text-generation/generation`
    - 多模态模型（如qwen3.7-plus或qwen3-vl-plus）：`POST https://{WorkspaceId}.us-east-1.maas.aliyuncs.com/api/v1/services/aigc/multimodal-generation/generation`

    SDK调用的地域配置：

    <Tabs>
      <Tab title="Python代码">
        ```python
        import os
        import dashscope

        # 以下为美国（弗吉尼亚）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
        client = dashscope.Client(
            # 若没有配置环境变量，请用阿里云百炼API Key将下行替换为：api_key="sk-xxx"
            # 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
            api_key=os.getenv("DASHSCOPE_API_KEY"),
            workspace="{WorkspaceId}",
            region="us-east-1",
        )
        ```
      </Tab>

      <Tab title="Java代码">
        ```java
        import com.alibaba.dashscope.DashScopeClient;

        // 以下为美国（弗吉尼亚）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
        // 文本生成与多模态模型的调用均使用此 client。
        DashScopeClient client = DashScopeClient.builder()
                // 若没有配置环境变量，请用阿里云百炼API Key将下行替换为：.apiKey("sk-xxx")
                // 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                .apiKey(System.getenv("DASHSCOPE_API_KEY"))
                .workspace("{WorkspaceId}")
                .region("us-east-1")
                .build();
        ```
      </Tab>
    </Tabs>
  </Tab>

  <Tab title="德国（法兰克福）">
    HTTP 请求地址：

    - 纯文本模型（如qwen-plus）：`POST https://{WorkspaceId}.eu-central-1.maas.aliyuncs.com/api/v1/services/aigc/text-generation/generation`
    - 多模态模型（如qwen3.7-plus或qwen3-vl-plus）：`POST https://{WorkspaceId}.eu-central-1.maas.aliyuncs.com/api/v1/services/aigc/multimodal-generation/generation`

    SDK调用的地域配置：

    <Tabs>
      <Tab title="Python代码">
        ```python
        import os
        import dashscope

        # 以下为德国（法兰克福）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
        client = dashscope.Client(
            # 若没有配置环境变量，请用阿里云百炼API Key将下行替换为：api_key="sk-xxx"
            # 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
            api_key=os.getenv("DASHSCOPE_API_KEY"),
            workspace="{WorkspaceId}",
            region="eu-central-1",
        )
        ```
      </Tab>

      <Tab title="Java代码">
        ```java
        import com.alibaba.dashscope.DashScopeClient;

        // 以下为德国（法兰克福）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
        // 文本生成与多模态模型的调用均使用此 client。
        DashScopeClient client = DashScopeClient.builder()
                // 若没有配置环境变量，请用阿里云百炼API Key将下行替换为：.apiKey("sk-xxx")
                // 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                .apiKey(System.getenv("DASHSCOPE_API_KEY"))
                .workspace("{WorkspaceId}")
                .region("eu-central-1")
                .build();
        ```
      </Tab>
    </Tabs>
  </Tab>

  <Tab title="日本（东京）">
    HTTP 请求地址：

    - 纯文本模型（如qwen-plus）：`POST https://{WorkspaceId}.ap-northeast-1.maas.aliyuncs.com/api/v1/services/aigc/text-generation/generation`
    - 多模态模型（如qwen3.7-plus或qwen3-vl-plus）：`POST https://{WorkspaceId}.ap-northeast-1.maas.aliyuncs.com/api/v1/services/aigc/multimodal-generation/generation`

    SDK调用的地域配置：

    <Tabs>
      <Tab title="Python代码">
        ```python
        import os
        import dashscope

        # 以下为日本（东京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
        client = dashscope.Client(
            # 若没有配置环境变量，请用阿里云百炼API Key将下行替换为：api_key="sk-xxx"
            # 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
            api_key=os.getenv("DASHSCOPE_API_KEY"),
            workspace="{WorkspaceId}",
            region="ap-northeast-1",
        )
        ```
      </Tab>

      <Tab title="Java代码">
        ```java
        import com.alibaba.dashscope.DashScopeClient;

        // 以下为日本（东京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
        // 文本生成与多模态模型的调用均使用此 client。
        DashScopeClient client = DashScopeClient.builder()
                // 若没有配置环境变量，请用阿里云百炼API Key将下行替换为：.apiKey("sk-xxx")
                // 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                .apiKey(System.getenv("DASHSCOPE_API_KEY"))
                .workspace("{WorkspaceId}")
                .region("ap-northeast-1")
                .build();
        ```
      </Tab>
    </Tabs>
  </Tab>

  <Tab title="中国香港">
    HTTP 请求地址：

    - 纯文本模型（如qwen-plus）：`POST https://{WorkspaceId}.cn-hongkong.maas.aliyuncs.com/api/v1/services/aigc/text-generation/generation`
    - 多模态模型（如qwen3.7-plus或qwen3-vl-plus）：`POST https://{WorkspaceId}.cn-hongkong.maas.aliyuncs.com/api/v1/services/aigc/multimodal-generation/generation`

    SDK调用的地域配置：

    <Tabs>
      <Tab title="Python代码">
        ```python
        import os
        import dashscope

        # 以下为中国香港地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
        client = dashscope.Client(
            # 若没有配置环境变量，请用阿里云百炼API Key将下行替换为：api_key="sk-xxx"
            # 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
            api_key=os.getenv("DASHSCOPE_API_KEY"),
            workspace="{WorkspaceId}",
            region="cn-hongkong",
        )
        ```
      </Tab>

      <Tab title="Java代码">
        ```java
        import com.alibaba.dashscope.DashScopeClient;

        // 以下为中国香港地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
        // 文本生成与多模态模型的调用均使用此 client。
        DashScopeClient client = DashScopeClient.builder()
                // 若没有配置环境变量，请用阿里云百炼API Key将下行替换为：.apiKey("sk-xxx")
                // 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                .apiKey(System.getenv("DASHSCOPE_API_KEY"))
                .workspace("{WorkspaceId}")
                .region("cn-hongkong")
                .build();
        ```
      </Tab>
    </Tabs>
  </Tab>
</Tabs>

调用时请将`{WorkspaceId}`替换为真实的[业务空间ID](regions.md#h2_migrate_domain)。若暂无业务空间，可省略`workspace`参数（SDK 将回退至共享网关，建议创建业务空间以获得更优的稳定性）。

您需要已[获取与配置 API Key](get-api-key.md)并[配置API Key到环境变量](https://help.aliyun.com/zh/model-studio/configure-api-key-through-environment-variables)。如果通过DashScope SDK进行调用，需要[安装DashScope SDK](https://help.aliyun.com/zh/model-studio/install-sdk)。

<Tip>
  阿里云百炼为华北2（北京）、新加坡、中国香港地域推出了业务空间专属域名，<strong>能够为推理请求提供卓越的性能和更高的稳定性</strong>，建议迁移至新域名：

  - 华北2（北京）地域：从 `https://dashscope.aliyuncs.com` 迁移至 `https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com`
  - 新加坡地域：从 `https://dashscope-intl.aliyuncs.com` 迁移至 `https://{WorkspaceId}.ap-southeast-1.maas.aliyuncs.com`

  其中 `{WorkspaceId}` 为您的业务空间 ID，可在阿里云百炼控制台的<strong>业务空间详情</strong>页面查看。现有域名仍可正常使用。
</Tip>

<table className="text-api-table" bordertype="no-border" style={{     display: "table", tableLayout: "fixed", width: "100%", overflowWrap: "anywhere"     }}>
  <colgroup>
    <col style={{ width: "50%" }} />

    <col style={{ width: "50%" }} />
  </colgroup>

  <tbody>
    <tr>
      <td style={{  verticalAlign: "top"  }}>
        ## 请求体 <span id="2a1c410015otp" />

        > **SDK 参数透传**：本页部分参数（如 `reasoning_effort`、`thinking_display`、`tool_stream`、`enable_code_interpreter`、`frequency_penalty` 等，各参数说明中会单独标注）在 Python SDK 与 Java SDK 中无显式入参，调用时需通过 `parameters` 传入，SDK 会将其原样并入 HTTP 请求的 `parameters` 对象：

        <Tabs>
          <Tab title="Python">
            ```python
            response = client.chat.completions.create(
                # 此处以qwen-plus为例，可按需更换为其它文本生成模型
                model="qwen-plus",
                messages=messages,
                parameters={"reasoning_effort": "high", "thinking_display": "summarized"},
            )
            ```
          </Tab>

          <Tab title="Java">
            ```java
            Map<String, Object> parameters = new HashMap<>();
            parameters.put("reasoning_effort", "high");
            parameters.put("thinking_display", "summarized");
            ChatCompletion response = client.chat().completions().create(
                    // 此处以qwen-plus为例，可按需更换为其它文本生成模型
                    ChatCompletionCreateParams.builder()
                            .model("qwen-plus")
                            .messages(messages)
                            .parameters(parameters)
                            .build());
            ```
          </Tab>
        </Tabs>

        <strong>model</strong>`string`<strong>（必选）</strong>

        模型名称。

        支持的模型：Qwen 大语言模型（商业版、开源版）、Qwen-VL、Qwen-Coder、千问Audio、DeepSeek（阿里云直供、硅基流动直供）、Kimi（阿里云直供）、GLM（阿里云直供）、MiniMax（阿里云直供、稀宇科技直供）。

        稀宇科技直供的 MiniMax/MiniMax-M2.7、MiniMax/MiniMax-M2.5 和 MiniMax/MiniMax-M2.1 将于 2027 年 1 月 1 日下线。请参见[迁移建议](/zh/model-studio/model-depreciation#cn2027jan01h)。

        <strong>具体模型名称和计费，请参见</strong>[选择模型](/zh/model-studio/models)。

        <strong>messages</strong>`array`<strong>（必选）</strong>

        传递给大模型的上下文，按对话顺序排列。

        > 通过HTTP调用时，请将<strong>messages</strong>放入 <strong>input</strong> 对象中。

        <Accordion title="消息类型">
          System Message`object`（可选）

          系统消息，用于设定大模型的角色、语气、任务目标或约束条件等。一般放在`messages`数组的第一位。

          <Accordion title="属性">
            <strong>content</strong>`string`<strong>（必选）</strong>

            消息内容。

            <strong>role</strong>`string`<strong>（必选）</strong>

            系统消息的角色，固定为 `system` 。
          </Accordion>

          User Message`object`<strong>（必选）</strong>

          用户消息，用于向模型传递问题、指令或上下文等。

          <Accordion title="属性">
            <strong>content</strong>`string 或 array`<strong>（必选）</strong>

            消息内容。若输入只有文本，则为 string 类型；若输入包含图像等多模态数据，或启用显式缓存，则为 array 类型。

            <Accordion title="属性">
              <strong>text</strong>`string`<strong>（必选）</strong>

              输入的文本。

              <strong>image</strong>`string`（可选）

              指定用于图片理解的图像文件，图像支持以下三种方式传入：

              - 公网 URL：公网可访问的图像链接
              - 图片的 Base64 编码，格式为 `data:image/<format>;base64,<data>`
              - 本地文件：本地文件的绝对路径

              适用模型：[Qwen-VL](/zh/model-studio/vision)、[DeepSeek V4.1 Flash](/zh/model-studio/deepseek-v4-1-flash#deepseek-image-input)

              示例值：`{"image":"https://xxxx.jpeg"}`

              <strong>detail</strong> `string` （可选）

              图片处理精度。以下默认值和像素处理规则适用于自 Qwen4 起的 Max、Plus 和 Flash 模型，默认值为 `high`。

              未传入 `max_pixels` 时：

              - `high`：按原图分辨率处理，上限为 `16777216` 像素。
              - `low`：像素上限为 `2621440`。
              - `auto`：与 `low` 相同。

              显式传入 `max_pixels` 时，以该值作为像素上限，优先于 `detail`。最大值为 `16777216`。Chat Completions 的 `max_pixels` 与 `image_url` 同级；DashScope 与 `image` 同级。

              高分辨率图片使用 `high` 时，输入 Token 用量通常高于 `low`。

              Chat Completions 可在 `image_url` 内或与 `image_url` 同级传入 `detail`；DashScope 与 `image` 同级传入。

              ```json
              {"image":"https://example.com/image.jpg","detail":"high"}
              ```

              **DeepSeek V4.1 Flash：**`deepseek-v4.1-flash` 和 `deepseek-v4.1-flash-1017` 支持 `auto`、`low`、`high` 和 `original`。`original` 与 `high` 使用相同的图像处理策略，与 DeepSeek 官方兼容，迁移时无需修改该参数。省略 `detail` 或使用 `auto`、`low`、`high` 的既有行为保持不变；空串、未知值或错误类型返回参数错误。其他模型仍遵循各自的取值范围、默认值和错误行为。

              将 `detail` 与 `image` 放在同一个图片内容对象中，例如：

              ```json
              {"image":"https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20241022/emyrja/dog_and_girl.jpeg","detail":"original"}
              ```

              <strong>video</strong>`array 或 string`（可选）

              Qwen4-Max、Qwen3.8、Qwen3.7、Qwen3.6、Qwen3.5 系列以公网 URL 图像列表传入视频时，支持 4–8000 张图片；以 Base64 图像列表传入时，最多 250 张图片。

              使用[Qwen-VL 模型](/zh/model-studio/vision)传入的视频。

              - 若传入图像列表，则为`array`类型；
              - 若传入视频文件，则为`string`类型*。*

              传入本地文件请参见[本地文件](/zh/model-studio/vision#d987f8de5395x)。

              示例值：

              - 图像列表：`{"video":["https://xx1.jpg",...,"https://xxn.jpg"]}`
              - 视频文件：`{"video":"https://xxx.mp4"}`

              <strong>fps</strong>`float`（可选）

              每秒抽帧数。取值范围为 \[0.1, 10]，默认值为2.0。

              <Accordion title="功能说明">
                fps有两个功能：

                - 输入视频文件时，控制抽帧频率，每 f p s 1 ​秒抽取一帧。

                  > 适用于[Qwen-VL 模型](/zh/model-studio/vision)。
                - 告知模型相邻帧之间的时间间隔，帮助其更好地理解视频的时间动态。同时适用于输入视频文件与图像列表时。该功能同时支持视频文件和图像列表输入，适用于事件时间定位或分段内容摘要等场景。

                  > 支持 Qwen3.7、Qwen3.6、Qwen3.5、`Qwen3-VL`、`Qwen2.5-VL` 模型。

                较大的`fps`适合高速运动的场景（如体育赛事、动作电影等），较小的`fps`适合长视频或内容偏静态的场景。
              </Accordion>

              <Accordion title="示例值">
                - 图像列表传入：`{"video":["https://xx1.jpg",...,"https://xxn.jpg"]，"fps":2}`
                - 视频文件传入：`{"video": "https://xx1.mp4"，"fps":2}`
              </Accordion>

              <strong>max\_frames</strong>`integer`（可选）

              视频抽取帧数的上限。当按`fps`计算的帧数超过 `max_frames`时，系统将自动调整为：在`max_frames`内均匀抽帧，确保总帧数不超过限制。

              <Accordion title="取值范围">
                - qwen3.7系列、qwen3.6系列、qwen3.5系列：最大值和默认值均为 8000。
                - `qwen3-vl-plus`系列：最大值和默认值均为 2000。
              </Accordion>

              <Accordion title="示例值">
                `{"type": "video_url","video_url": {"url":"https://xxxx.mp4"},"max_frame": 2000}`
              </Accordion>

              > 使用 OpenAI 兼容API调用时，不支持自定义`max_frames`参数，API 将自动使用各模型对应的默认值。

              <strong>min\_pixels</strong>`integer`（可选）

              设定输入图像或视频帧的最小像素阈值。当输入图像或视频帧的像素小于`min_pixels`时，会将其进行放大，直到总像素高于`min_pixels`。

              <Accordion title="取值范围">
                - <strong>输入图像：</strong>

                  - `qwen4-max`、`Qwen3.7、Qwen3.6、Qwen3.5`、`Qwen3-VL`：默认值和最小值均为：`65536`
                  - `Qwen2.5-VL`开源系列模型：默认值和最小值均为`3136`
                - <strong>输入视频文件或图像列表：</strong>

                  - `qwen4-max`、`qwen3-omni-flash`、`qwen3-vl-plus`、`qwen3.5-122b-a10b`、`qwen3.5-27b`、`qwen3.5-35b-a3b`、`qwen3.5-397b-a17b`、`qwen3.5-flash`、`qwen3.5-flash-2026-02-23`、`qwen3.5-omni-flash`、`qwen3.5-omni-flash-2026-03-15`、`qwen3.5-omni-plus`、`qwen3.5-omni-plus-2026-03-15`、`qwen3.5-plus`、`qwen3.5-plus-2026-02-15`、`qwen3.5-plus-2026-04-20`、`qwen3.6-27b`、`qwen3.6-35b-a3b`、`qwen3.6-flash`、`qwen3.6-flash-2026-04-16`、`qwen3.6-plus`、`qwen3.6-plus-2026-04-02`、`qwen3.7-flash`、`qwen3.7-flash-2026-07-15`、`qwen3.7-max-2026-06-08`、`qwen3.7-plus`、`qwen3.7-plus-2026-05-26`、`qwen3.8-27b`、`qwen3.8-flash`、`qwen3.8-max`、`qwen3.8-max-0902`、`qwen3.8-omni-flash`：默认值为 `65536`，最小值为 `4096`。
                  - `kimi-k2.5`、`kimi-k2.6`、`kimi-k2.7-code`：最小值为 `3136`。
                  - `Qwen2.5-VL`开源系列模型：默认值为`50176`，最小值为`3136`
              </Accordion>

              <Accordion title="示例值">
                - 输入图像：`{"type": "image_url","image_url": {"url":"https://xxxx.jpg"},"min_pixels": 65536}`
                - 输入视频文件时：`{"type": "video_url","video_url": {"url":"https://xxxx.mp4"},"min_pixels": 65536}`
                - 输入图像列表时：`{"type": "video","video": ["https://xx1.jpg",...,"https://xxn.jpg"],"min_pixels": 65536}`
              </Accordion>

              <strong>max\_pixels</strong>`integer`（可选）

              用于设定输入图像或视频帧的最大像素阈值。当输入图像或视频的像素在`[min_pixels, max_pixels]`区间内时，模型会按原图进行识别。当输入图像像素大于`max_pixels`时，会将图像进行缩小，直到总像素低于`max_pixels`。

              <Accordion title="取值范围">
                - <strong>输入图像：</strong>

                  - `qwen4-max`：最大值为 `16777216`。未传入时按 `detail` 处理图像；显式传入的 `max_pixels` 不受 `vl_high_resolution_images` 影响。

                  其他模型：`max_pixels` 的取值与是否开启`vl_high_resolution_images`参数有关。

                  - 当`vl_high_resolution_images`为`False`时：

                    - `Qwen3.7、Qwen3.6、Qwen3.5`、`Qwen3-VL`：默认值为`2621440`，最大值为：`16777216`
                    - `Qwen2.5-VL`开源系列模型：默认值为`1003520` ，最大值为`12845056`

                  - 当`vl_high_resolution_images`为`True`时：

                    - `Qwen3.7、Qwen3.6、Qwen3.5`、Qwen3-VL：`max_pixels`无效，输入图像的最大像素固定为`16777216`
                    - `Qwen2.5-VL`开源系列模型：`max_pixels`无效，输入图像的最大像素固定为`12845056`
                - <strong>输入视频文件或图像列表：</strong>

                  同时设置 `min_pixels` 和 `max_pixels` 时，`max_pixels` 不得小于 `min_pixels`。

                  - `qwen4-max`、`qwen3-vl-plus`、`qwen3.5-122b-a10b`、`qwen3.5-27b`、`qwen3.5-35b-a3b`、`qwen3.5-397b-a17b`、`qwen3.5-flash`、`qwen3.5-flash-2026-02-23`、`qwen3.5-omni-flash`、`qwen3.5-omni-flash-2026-03-15`、`qwen3.5-omni-plus`、`qwen3.5-omni-plus-2026-03-15`、`qwen3.5-plus`、`qwen3.5-plus-2026-02-15`、`qwen3.5-plus-2026-04-20`、`qwen3.6-27b`、`qwen3.6-35b-a3b`、`qwen3.6-flash`、`qwen3.6-flash-2026-04-16`、`qwen3.6-plus`、`qwen3.6-plus-2026-04-02`、`qwen3.7-flash`、`qwen3.7-flash-2026-07-15`、`qwen3.7-max-2026-06-08`、`qwen3.7-plus`、`qwen3.7-plus-2026-05-26`、`qwen3.8-27b`、`qwen3.8-flash`、`qwen3.8-max`、`qwen3.8-max-0902`、`qwen3.8-omni-flash`：默认值为 `655360`，最大值为 `2048000`。
                  - `qwen3-omni-flash`：默认值为 `655360`，最大值为 `786432`。
                  - `kimi-k2.5`、`kimi-k2.6`、`kimi-k2.7-code`：最大值为 `1568000`。
                  - 其他`Qwen3-VL`开源模型：默认值`655360`，最大值为`786432`
                  - `Qwen2.5-VL`开源系列模型：默认值为`501760`，最大值为`602112`
              </Accordion>

              <Accordion title="示例值">
                - 输入图像：`{"type": "image_url","image_url": {"url":"https://xxxx.jpg"},"max_pixels": 8388608}`
                - 输入视频文件时：`{"type": "video_url","video_url": {"url":"https://xxxx.mp4"},"max_pixels": 655360}`
                - 输入图像列表时：`{"type": "video","video": ["https://xx1.jpg",...,"https://xxn.jpg"],"max_pixels": 655360}`
              </Accordion>

              <strong>total\_pixels</strong>`integer`（可选）

              视频抽帧后的总像素预算。

              <Accordion title="最大值">
                - **`268435456`**： `qwen4-max`, `qwen3.8-max`、`qwen3.8-max-0902`。
                - **`234881024`**：`qwen3.5-plus`、`qwen3.5-plus-2026-02-15`、`qwen3.5-plus-2026-04-20`、`qwen3.6-plus`、`qwen3.6-plus-2026-04-02`、`qwen3.7-max-2026-06-08`、`qwen3.7-plus`、`qwen3.7-plus-2026-05-26`。
                - **`819200000`**：`qwen3.5-122b-a10b`、`qwen3.5-27b`、`qwen3.5-35b-a3b`、`qwen3.5-397b-a17b`、`qwen3.5-flash`、`qwen3.5-flash-2026-02-23`、`qwen3.6-27b`、`qwen3.6-35b-a3b`、`qwen3.6-flash`、`qwen3.6-flash-2026-04-16`、`qwen3.7-flash`、`qwen3.7-flash-2026-07-15`、`qwen3.8-27b`、`qwen3.8-flash`。
                - **`184549376`**：`qwen3.5-omni-flash`、`qwen3.5-omni-flash-2026-03-15`、`qwen3.5-omni-plus`、`qwen3.5-omni-plus-2026-03-15`、`qwen3.8-omni-flash`。
                - **`16777216`**：`qwen3-omni-flash`。
                - **`102760448`**：`kimi-k2.5`、`kimi-k2.6`、`kimi-k2.7-code`。
                - **`134217728`**：`qwen3-vl-plus`。
              </Accordion>

              <Accordion title="示例值">
                - 输入视频文件时：`{"type": "video_url","video_url": {"url":"https://xxxx.mp4"},"total_pixels": 134217728}`
                - 输入图像列表时：`{"type": "video","video": ["https://xx1.jpg",...,"https://xxn.jpg"],"total_pixels": 134217728}`
              </Accordion>

              <strong>audio</strong>`string`

              > 模型为音频理解时，是必选参数，如模型为qwen-audio-turbo等。

              使用音频理解功能时，传入的音频文件。

              示例值：`{"audio":"https://xxx.mp3"}`

              <strong>cache\_control</strong>`object`<strong>（可选）</strong>

              仅支持[显式缓存](/zh/model-studio/context-cache#825f201c5fy6o)的模型支持，用于开启显式缓存。

              <Accordion title="属性">
                <strong>type</strong> `string`<strong>（必选）</strong>

                固定为`ephemeral`。

                <strong>ttl</strong> `string`（可选）

                显式缓存的有效期，相关文档：[显式缓存](/zh/model-studio/context-cache#825f201c5fy6o)。可选值：

                - `5m`（默认）：缓存有效期 5 分钟；
                - `1h`：缓存有效期 1 小时，目前仅 `kimi-k3.1-pro`、`kimi-k3` 支持设置，其余模型固定为 5 分钟。创建该档位缓存的 Token 用量记录在响应的 `usage.prompt_tokens_details.cache_creation.ephemeral_1h_input_tokens` 字段。
              </Accordion>
            </Accordion>

            <strong>role</strong>`string`<strong>（必选）</strong>

            用户消息的角色，固定为`user`。
          </Accordion>

          Assistant Message `object`（可选）

          模型对用户消息的回复。

          <Accordion title="属性">
            <strong>content</strong>`string`（可选）

            消息内容。仅当助手消息中指定`tool_calls`参数时非必选。

            <strong>role</strong>`string`<strong>（必选）</strong>

            固定为`assistant`。

            <strong>partial</strong>`boolean`（可选）

            是否开启前缀续写。相关文档与支持的模型：[前缀续写](/zh/model-studio/partial-mode)。

            <strong>encrypted\_content</strong>`string`（可选）

            上一轮响应返回的加密思维链。开启思维链摘要（`thinking_display="summarized"`）时，多轮对话需将历史轮次返回的 `encrypted_content` 原样回传，用于恢复历史思考状态。回传规则详见[思维链摘要与加密](/zh/model-studio/cot-summary#multi-turn)。

            <strong>reasoning\_content</strong>`string`（可选）

            上一轮响应返回的思考内容。开启 `preserve_thinking` 时，需将历史轮次的 `reasoning_content` 原样回传，见 `preserve_thinking` 参数说明。

            <strong>reasoning\_signature</strong>`string`（可选）

            上一轮响应返回的思考签名，与历史轮次的 `reasoning_content` 配套回传。

            <strong>tool\_calls</strong> `array`（可选）

            发起 Function Calling 后，返回的工具与入参信息，包含一个或多个对象。由上一轮模型响应的`tool_calls`字段获得。

            <Accordion title="属性">
              <strong>id</strong> `string`

              工具响应的ID。

              <strong>type</strong> `string`

              工具类型，当前只支持设为`function`。

              <strong>function</strong> `object`

              工具与入参信息。

              <Accordion title="属性">
                <strong>name</strong> `string`

                工具名称。

                <strong>arguments</strong> `string`

                入参信息，为JSON格式字符串。
              </Accordion>

              <strong>index</strong> `integer`

              当前工具信息在`tool_calls`数组中的索引。
            </Accordion>
          </Accordion>

          Tool Message`object`（可选）

          工具的输出信息。

          <Accordion title="属性">
            <strong>content</strong>`string`<strong>（必选）</strong>

            工具函数的输出内容，必须为字符串格式。

            <strong>role</strong>`string`<strong>（必选）</strong>

            固定为`tool`。

            <strong>tool\_call\_id</strong>`string`<strong>（可选）</strong>

            发起 Function Calling 后返回的 id，可以通过`response.output.choices[0].message.tool_calls[$index]["id"]`获取，用于标记 Tool Message 对应的工具。
          </Accordion>
        </Accordion>

        <strong>temperature</strong>`float`（可选）

        采样温度，控制模型生成文本的多样性。

        temperature越高，生成的文本更多样，反之，生成的文本更确定。

        取值范围：`[0.0, 2.0)`。glm-5.4 支持传入 `0`。

        <Accordion title="temperature默认值">
          - `qwen4-max`、`qwen4-35b-a3b`：思考模式为 `1.0`，非思考模式为 `0.7`。

          - qwen3.8-max/qwen3.8-flash（思考模式）：视觉理解0.6，文本输入1.0，0.6以下的temperature值会默认改为0.6

          - （非思考模式）、Qwen3.8（非思考模式）、Qwen3.7（非思考模式）、Qwen3.6（非思考模式）、Qwen3.5（非思考模式）、Qwen3（非思考模式）、Qwen3-Instruct系列、Qwen3-Coder系列、qwen-max系列、qwen-plus系列（非思考模式）、qwen-flash系列（非思考模式）、qwen开源系列、qwen-coder系列、qwen-doc-turbo、Qwen3-VL（非思考）：0.7；

          - qwen-audio-turbo系列：0.00001；

          - qwen-vl系列：0.01；

          - Qwen3.7（思考模式）、Qwen3.6（思考模式）、Qwen3.5（思考模式）、Qwen3（思考模式）、Qwen3-Thinking：0.6；

          - qwen-long系列： 1.0；

          - qwen-plus-character：0.92

          - Qwen3-VL（思考模式）：0.8

          - DeepSeek系列（阿里云直供）：deepseek-v4.1-flash、deepseek-v4-pro: 1.0；deepseek-r1-distill-qwen 蒸馏版: 0.6；

          - DeepSeek系列（硅基流动直供）：siliconflow/deepseek-v3.2、siliconflow/deepseek-v3.1-terminus、siliconflow/deepseek-r1-0528、siliconflow/deepseek-v3-0324: 1.0；

          - DeepSeek系列（快手万擎直供）：vanchin/deepseek-v3.2-think（思考模式）: 0.6；vanchin/deepseek-v3.1-terminus: 0.7；vanchin/deepseek-v3.2-speciale、vanchin/deepseek-r1、vanchin/deepseek-v3、vanchin/deepseek-ocr: 1.0；

          - Kimi系列（阿里云直供）：kimi-k2.7-code、kimi-k2.6（思考模式）、kimi-k2.5（思考模式）: 1.0；kimi-k2.6（非思考模式）、kimi-k2.5（非思考模式）: 0.6；

          - Kimi系列（月之暗面直供）：kimi/kimi-k3、kimi/kimi-k3.1-pro、kimi/kimi-k3.1-pro-highspeed、kimi/kimi-k2.7-code-highspeed、kimi/kimi-k2.7-code、kimi/kimi-k2.6（思考模式）、kimi/kimi-k2.5（思考模式）: 1.0；kimi/kimi-k2.6（非思考模式）、kimi/kimi-k2.5（非思考模式）: 0.6；

          - GLM系列（阿里云直供）：glm-5.1、glm-5: 1.0；

          - GLM系列（智谱直供）：ZHIPU/GLM-5.1、ZHIPU/GLM-5: 0.6；

          - MiniMax系列（阿里云直供）：MiniMax-M2.5: 1.0；

          - MiniMax系列（稀宇科技直供）：MiniMax/MiniMax-M3、MiniMax/MiniMax-M2.7、MiniMax/MiniMax-M2.5、MiniMax/MiniMax-M2.1: 1.0。

          - MiMo系列（小米直供）：mimo-v2.5-pro: 1.0，范围 \[0, 1.5]；xiaomi/mimo-v2.6-pro-ultraspeed: 1.0，不支持自定义，传入其他值时仍按 1.0 生效。
        </Accordion>

        > 通过HTTP调用时，请将 <strong>temperature</strong>放入 <strong>parameters</strong> 对象中。

        <strong>top\_p</strong>`float`（可选）

        核采样的概率阈值，控制模型生成文本的多样性。

        top\_p越高，生成的文本更多样。反之，生成的文本更确定。

        取值范围：（0,1.0]。

        <Accordion title="top_p默认值">
          - `qwen4-max`、`qwen4-35b-a3b`：思考模式为 `0.95`，非思考模式为 `0.8`。

          （非思考模式）、Qwen3.8（非思考模式）、Qwen3.7（非思考模式）、Qwen3.6（非思考模式）、Qwen3.5（非思考模式）、Qwen3（非思考模式）、Qwen3-Instruct系列、Qwen3-Coder系列、qwen-max系列、qwen-plus系列（非思考模式）、qwen-flash系列（非思考模式）、Qwen 2.5开源系列、qwen-coder系列、qwen-long、qwen-doc-turbo、Qwen3-VL（非思考）：0.8；

          （思考模式）、Qwen3.8（思考模式）、Qwen3.7（思考模式）、Qwen3.6（思考模式）、Qwen3.5（思考模式）、Qwen3（思考模式）、Qwen3-VL（思考模式）、Qwen3-Thinking、qwen-plus-character：0.95

          DeepSeek系列（阿里云直供）：deepseek-v4-pro、deepseek-r1-distill-qwen 蒸馏版: 0.95；

          DeepSeek系列（硅基流动直供）：siliconflow/deepseek-v3.2、siliconflow/deepseek-v3.1-terminus、siliconflow/deepseek-r1-0528、siliconflow/deepseek-v3-0324: 1.0；

          DeepSeek系列（快手万擎直供）：vanchin/deepseek-v3.2-think、vanchin/deepseek-v3.1-terminus: 0.95；vanchin/deepseek-v3.2-speciale: 0.9；vanchin/deepseek-r1: 0.8；vanchin/deepseek-v3、vanchin/deepseek-ocr: 1.0；

          Kimi系列（阿里云直供）：kimi-k2.7-code、kimi-k2.6、kimi-k2.5: 0.95；

          Kimi系列（月之暗面直供）：kimi/kimi-k3、kimi/kimi-k3.1-pro、kimi/kimi-k3.1-pro-highspeed、kimi/kimi-k2.7-code-highspeed、kimi/kimi-k2.7-code、kimi/kimi-k2.6、kimi/kimi-k2.5: 0.95；

          GLM系列（阿里云直供）：0.95；

          GLM系列（智谱直供）：ZHIPU/GLM-5.1、ZHIPU/GLM-5: 0.95；

          MiniMax系列（阿里云直供）：MiniMax-M2.5: 0.95；

          MiniMax系列（稀宇科技直供）：MiniMax/MiniMax-M3: 0.95；MiniMax/MiniMax-M2.7、MiniMax/MiniMax-M2.5、MiniMax/MiniMax-M2.1: 0.9。

          MiMo系列（小米直供）：xiaomi/mimo-v2.5-pro: 0.95，范围 \[0.01, 1.0]；xiaomi/mimo-v2.6-pro-ultraspeed: 0.95，不支持自定义，传入其他值时仍按 0.95 生效。
        </Accordion>

        > Java SDK中为<strong>topP</strong>*。*通过HTTP调用时，请将 <strong>top\_p</strong>放入 <strong>parameters</strong> 对象中。

        <strong>top\_k</strong>`integer`（可选）

        生成过程中采样候选集的大小。例如，取值为50时，仅将单次生成中得分最高的50个Token组成随机采样的候选集。取值越大，生成的随机性越高；取值越小，生成的确定性越高。取值为None或当top\_k大于100时，表示不启用top\_k策略，此时仅有top\_p策略生效。

        取值需要大于或等于0。

        <Accordion title="top_k默认值">
          qwen-audio-turbo系列：1；

          其余模型均为20；

          GLM系列（阿里云直供）：20；

          DeepSeek/Kimi/MiniMax系列均不支持top\_k参数。
        </Accordion>

        > Java SDK中为<strong>topK</strong>*。*通过HTTP调用时，请将 <strong>top\_k</strong>放入 <strong>parameters</strong> 对象中。

        <strong>enable\_thinking</strong> `boolean` （可选）

        使用混合思考模型时，是否开启思考模式，适用于Qwen4、Qwen3.8、Qwen3.7、Qwen3.6、Qwen3.5、Qwen3、Qwen3-VL模型，以及 DeepSeek-V4-Pro/V4-Flash 系列（阿里云直供）、DeepSeek-V3.2/V3.2-exp/V3.1 系列（阿里云直供、硅基流动直供）、Kimi-K2.6/K2.5 系列（阿里云直供）、GLM 系列。DeepSeek-V4 系列默认开启思考，可通过 `reasoning_effort` 参数调整推理力度。

        可选值：

        - `true`：开启

          > 开启后，思考内容将通过`reasoning_content`字段返回。
        - `false`：不开启

        不同模型的默认值：[支持的模型](/zh/model-studio/deep-thinking#78286fdc35hlw)

        > Java SDK 为enableThinking；通过HTTP调用时，请将 <strong>enable\_thinking</strong> 放入 <strong>parameters</strong> 对象中。

        <strong>thinking\_display</strong> `string` （可选）

        思维链的返回形式。默认返回完整明文；开启摘要后，返回用于展示的摘要和用于恢复历史思考的完整密文。

        `qwen4-max`：设为 `"summarized"` 开启摘要。 [思维链摘要与加密](/zh/model-studio/cot-summary#enable)

        每轮请求均需开启摘要，并原样回传历史密文；摘要不能替代密文。密文不可读取、截断、重新编码、修改或跨轮拼接。

        > Python SDK 与 Java SDK 均无该参数的显式入参，需通过 `parameters` 透传。通过 HTTP 调用时，请将 `thinking_display` 放入 `parameters` 对象中。

        <strong>preserve\_thinking</strong> `boolean` （可选）默认值为 `false`（<strong>qwen4-max、qwen3.8-max/qwen3.8-flash 默认值为</strong>`true`）

        是否将对话历史中 assistant 消息的 reasoning\_content 拼接至模型输入。适用于需要模型参考历史思考过程的场景。

        kimi/kimi-k3.1-pro 和 kimi/kimi-k3.1-pro-highspeed 支持此参数，默认关闭。

        目前支持qwen4-max、qwen3.8-max、qwen3.8-max-0902、qwen3.8-flash（默认开启）、qwen3.7-max、qwen3.7-max-2026-05-20以及后续快照、qwen3.7-plus、qwen3.7-plus-2026-05-26、qwen3.6-plus、qwen3.6-plus-2026-04-02、qwen3.7-flash、qwen3.7-flash-2026-07-15、qwen3.6-flash、qwen3.6-flash-2026-04-16、kimi-k2.6（阿里云百炼部署）、kimi-k2.7-code（阿里云百炼部署，默认开启）、kimi/kimi-k2.7-code-highspeed（月之暗面直供，默认开启）、kimi/kimi-k2.7-code（月之暗面直供，默认开启）。

        > <strong>重要：</strong>使用 qwen4-max、qwen3.8-max/qwen3.8-flash 时，preserve\_thinking 默认为 true，必须将历史对话中所有的 reasoning\_content 完整回传。<strong>不支持将 reasoning\_content 拼接到 content 字段中回传。</strong>

        - 若历史消息中不包含 reasoning\_content，开启此参数不会报错，正常兼容。
        - 开启后，历史对话中的 reasoning\_content 会计入输入 Token 数量并计费。

        > 通过 HTTP 调用时，请将 `preserve_thinking` 放入 `parameters` 对象中。Python SDK 与 Java SDK 均无该参数的显式入参，需通过 `parameters` 透传（Java SDK 3.x：`.parameters(Collections.singletonMap("preserve_thinking", true))`）。

        <strong>thinking\_budget</strong> `integer` （可选）

        思考过程的最大长度。适用于Qwen4、Qwen3.8、Qwen3.7、Qwen3.6、Qwen3.5、Qwen3-VL、Qwen3、GLM（阿里云直供）、Kimi（阿里云直供）系列模型，其中 kimi-k3 和 kimi-k3.1-pro 不支持该参数。相关文档：[限制思考长度](/zh/model-studio/deep-thinking#e7c0002fe4meu)。 `qwen4-max` 和 `qwen4-35b-a3b` 的默认值为 `131072`。 deepseek-v4.1-flash 会忽略该参数，设置后不生效。

        其他模型: 默认值为模型最大思维链长度，请参见：[选择模型](/zh/model-studio/models)

        > Java SDK 为 thinkingBudget。通过HTTP调用时，请将 <strong>thinking\_budget</strong> 放入 <strong>parameters</strong> 对象中。

        > 其他模型: 默认值为模型最大思维链长度。

        > <strong>重要：</strong>`qwen4-max`、`qwen4-35b-a3b` 和 qwen3.8 系列模型不支持同时设置 `thinking_budget` 与 `reasoning_effort`，同一请求只能使用其中一个，同时设置会报错。两者的取值与映射关系见本文 `reasoning_effort` 参数说明。

        <strong>reasoning\_effort</strong> `string` （可选）

        控制模型的推理力度，不同模型支持的可选值和默认值不同。

        > Python SDK 与 Java SDK 均无该参数的显式入参，需通过 `parameters` 透传。通过 HTTP 调用时，请将 `reasoning_effort` 放入 `parameters` 对象中。

        **`qwen4-max`、`qwen4-35b-a3b`**

        默认值: `reasoning_effort=high`.

| `reasoning_effort` | 实际档位    |
| ------------------ | ------- |
| `minimal`, `low`   | `low`   |
| `medium`, `high`   | `high`  |
| `xhigh`, `max`     | `xhigh` |
| `none`             | 关闭思考    |

        `thinking_budget` 必须为正整数，不能设为 `0`。

        仅设置 `thinking_budget` 时，按下表确定思考档位，保留传入的预算值。

| `thinking_budget` | 实际档位    |
| ----------------- | ------- |
| `1–4096`          | `low`   |
| `4097–131072`     | `high`  |
| `131073–262144`   | `xhigh` |

        两者均未设置时，使用 `high` 和 `131072`。

        **kimi-k3.1-pro（阿里云百炼部署）**：默认值为 `max`。

        - `max`（默认）：深度推理
        - `high`：增强推理
        - `medium`：中度推理
        - `low`：轻度推理

        `enable_thinking` 默认为 `true`。支持设为 `false` 关闭思考，但建议保持开启，关闭会显著影响模型输出效果。

        <strong>DeepSeek-V4、GLM 系列</strong>（默认值为 `high`）

        可选值：

        - `high`：高力度推理
        - `max`：最大力度推理

        low和medium映射为high，xhigh映射为max。

        适用于glm-5.2、glm-5.1、glm-5、deepseek-v4.1-flash、deepseek-v4-pro（deepseek-v4-flash-0731 除外）

        <strong>kimi/kimi-k3、kimi/kimi-k3.1-pro、kimi/kimi-k3.1-pro-highspeed（月之暗面直供）</strong>（默认值为 `max`，仅支持 `max`）

        可选值：

        - `max`：最大力度推理

        glm-5.4 的可选值为 `low`、`high` 和 `max`。

        <strong>glm-5.3、ZHIPU/GLM-5.4、ZHIPU/GLM-5.3、ZHIPU/GLM-5.3-Flash、ZHIPU/GLM-5.3-FlashX 与 kimi-k3（阿里云直供）模型：默认值为</strong>`max`

        可选值：

        - `max`（默认）：深度推理
        - `high`：增强推理
        - `low`：轻度推理

        该模型始终开启思考，`enable_thinking` 仅支持 `true`，传入 `false` 会导致 API 请求失败。

        <strong>deepseek-v4-flash-0731 与 deepseek-v4-pro-0813 模型：默认值为</strong>`high`

        可选值：

        - `max`：最大力度推理
        - `high`（默认）：高力度推理
        - `low`：低力度推理

        出于兼容性考虑，`medium` 映射为 high，`xhigh` 映射为 high。

        <strong>qwen3.8系列模型：默认值为</strong>`xhigh`

        可选值：

        - `xhigh`（默认）：高力度推理
        - `medium`：中力度推理
        - `low`：低力度推理

        `max` 映射为 xhigh，`high` 映射为 xhigh，`minimal` 映射为 low，`none` 映射为 enable\_thinking=False。

        > 设置上述可选值及映射值以外的值将会报错。

        <strong>重要：</strong>qwen3.8 系列不支持 reasoning\_effort 与 thinking\_budget 同时设置，同时设置会报错。但两者支持互转：

        - 未设置 thinking\_budget 时，reasoning\_effort 档位自动映射 thinking\_budget：`low` 对应 4096，`medium` 对应 16384，`xhigh` 对应 262144。
        - 未设置 reasoning\_effort 时，thinking\_budget 自动映射回 reasoning\_effort：0\~4096 对应 `low`，4097\~16384 对应 `medium`，16385\~262144 对应 `xhigh`。
        - 两者均未设置时，使用默认 thinking\_budget（131072），默认 reasoning\_effort（xhigh）。

        > 通过 HTTP 调用时，请将 `reasoning_effort` 放入 `parameters` 对象中。

        <strong>tool\_stream</strong> `boolean` （可选）默认值为 `false`

        仅影响复杂工具参数的流式输出行为，仅在流式调用时生效。普通工具参数（所有参数类型均为string）只要开启流式调用即可流式输出，`tool_stream`对其无影响。复杂工具是指工具定义中某些参数类型为array或object。当前仅Qwen和GLM系列支持。

        <strong>Qwen系列支持列表：</strong>

        - qwen-max系列：qwen4-max、qwen3.8-max系列、qwen3.7-max系列的文本模态
        - qwen-plus系列：qwen3.7-plus系列、qwen3.6-plus系列的文本模态，以及qwen3.5-plus系列的全模态
        - qwen-flash系列：qwen3.8-flash系列、qwen3.7-flash系列、qwen3.6-flash系列、qwen3.5-flash的全模态

        <strong>Qwen系列使用参考：</strong>

        - `tool_stream=false`：复杂工具参数会一次性输出，默认行为，复杂格式会更准确。
        - `tool_stream=true`：复杂工具参数会流式输出，复杂格式没有超时风险。

        > 复杂工具是指工具定义中某些参数类型为array或object。

        <strong>GLM系列支持列表：</strong>glm-5、glm-5.1（阿里云直供）。

        <strong>GLM系列使用参考：</strong>

        - `tool_stream=false`：工具参数会一次性输出，默认行为，复杂格式会更准确。
        - `tool_stream=true`：工具参数会流式输出，复杂格式没有超时风险。

        > Python SDK 与 Java SDK 均无该参数的显式入参，需通过 `parameters` 透传。通过 HTTP 调用时，请将 `tool_stream` 放入 `parameters` 对象中。

        <strong>enable\_code\_interpreter</strong> `boolean` （可选）默认值为 `false`

        是否开启代码解释器功能。相关文档：[代码解释器](/zh/model-studio/qwen-code-interpreter)

        可选值：

        - `true`：开启
        - `false`：不开启

        > Python SDK 与 Java SDK 均无该参数的显式入参，需通过 `parameters` 透传；Java SDK 中也可通过 `tools` 传入代码解释器工具实现同等功能。通过 HTTP 调用时，请将 `enable_code_interpreter` 放入 `parameters` 对象中。

        <strong>clear\_thinking</strong>`boolean`（可选）默认值为false

        用于控制多轮对话中是否将历史轮次的 `reasoning_content`（思考过程）作为上下文输入给模型。仅 GLM 系列glm-5.3、glm-5.2、glm-5.1、glm-5模型支持。其中 glm-5.3 的默认值为 `true`，其余模型的默认值为 `false`。

        - `true`：开启。忽略历史轮次的 `reasoning_content`，仅使用可见文本、工具调用与结果等非推理内容作为上下文输入，可降低上下文长度与成本。
        - `false`（默认）：不开启。保留历史轮次的 `reasoning_content` 并随上下文一同提供给模型。若希望启用 Preserved Thinking，必须在 messages 中完整、未修改、按原顺序透传历史 `reasoning_content`，缺失、裁剪、改写或重排会导致效果下降或无法生效。

        <strong>repetition\_penalty</strong>`float`（可选）

        模型生成时连续序列中的重复度。提高repetition\_penalty时可以降低模型生成的重复度，1.0表示不做惩罚。没有严格的取值范围，只要大于0即可。

        <Accordion title="repetition_penalty默认值">
          - qwen4-max、qwen-max、qwen-audio-turbo系列、Qwen3-VL： 1.0；
          - qwen-coder系列：1.1；
          - 其余模型为1.05。
          - GLM系列（阿里云直供）：1.0；
        </Accordion>

        > Java SDK中为<strong>repetitionPenalty</strong>*。*通过HTTP调用时，请将 <strong>repetition\_penalty</strong>放入 <strong>parameters</strong> 对象中。

        <strong>frequency\_penalty</strong> `float` （可选）

        按 Token 已出现的次数施加惩罚，以调整重复内容的生成。

        > Python SDK 与 Java SDK 均无该参数的显式入参，需通过 `parameters` 透传。通过 HTTP 调用时，请将 `frequency_penalty` 放入 `parameters` 对象中。

        <strong>presence\_penalty</strong>`float`（可选）

        控制模型生成文本时的内容重复度。

        取值范围：\[-2.0, 2.0]。正值降低重复度，负值增加重复度。

        在创意写作或头脑风暴等需要多样性、趣味性或创造力的场景中，建议调高该值；在技术文档或正式文本等强调一致性与术语准确性的场景中，建议调低该值。

        <Accordion title="presence_penalty默认值">
          `qwen4-max`（非思考模式）、Qwen3.8（非思考模式）、Qwen3.7（非思考模式）、Qwen3.6（非思考模式）、Qwen3.5（非思考模式）、Qwen3（非思考模式）、Qwen3-Instruct系列/1.7b/4b（思考模式）、qwen-max、qwen2.5-vl系列、Qwen3-VL（非思考）：1.5；

          qwen-plus/qwen-plus-latest/2025-04-28（思考模式）：0.5；

          其余均为0.0。

          DeepSeek系列（阿里云直供）：deepseek-r1-distill-qwen 蒸馏版: 1；

          Kimi系列（阿里云直供）：kimi-k2.7-code、kimi-k2.6、kimi-k2.5: 0.0；

          Kimi系列（月之暗面直供）：0.0；

          MiniMax系列（阿里云直供）：MiniMax-M2.5: 0.0；

          其余DeepSeek/Kimi/GLM/MiniMax模型无默认值。
        </Accordion>

        <Accordion title="原理介绍">
          如果参数值是正数，模型将对目前文本中已存在的Token施加一个惩罚值（惩罚值与文本出现的次数无关），减少这些Token重复出现的几率，从而减少内容重复度，增加用词多样性。
        </Accordion>

        <Accordion title="示例">
          提示词：把这句话翻译成中文“This movie is good. The plot is good, the acting is good, the music is good, and overall, the whole movie is just good. It is really good, in fact. The plot is so good, and the acting is so good, and the music is so good.”

          参数值为2.0：这部电影很好。剧情很棒，演技棒，音乐也非常好听，总的来说，整部电影都好得不得了。实际上它真的很优秀。剧情非常精彩，演技出色，音乐也是那么的动听。

          参数值为0.0：这部电影很好。剧情好，演技好，音乐也好，总的来说，整部电影都很好。事实上，它真的很棒。剧情非常好，演技也非常出色，音乐也同样优秀。

          参数值为-2.0：这部电影很好。情节很好，演技很好，音乐也很好，总的来说，整部电影都很好。实际上，它真的很棒。情节非常好，演技也非常好，音乐也非常好。
        </Accordion>

        > Java SDK 3.x 文本生成（chat().completions()）为 <strong>presencePenalty</strong>，多模态（multimodal().chat()）无该显式入参、需经 <strong>parameters</strong> 透传。通过HTTP调用时，请将 <strong>presence\_penalty</strong>放入 <strong>parameters</strong> 对象中。

        <strong>vl\_high\_resolution\_images</strong>`boolean`（可选）默认值为`false`

        是否将输入图像的像素上限提升至 16384 Token 对应的像素值。相关文档：[处理高分辨率图像](/zh/model-studio/vision)。

        对 `qwen4-max`，即使 `vl_high_resolution_images=true`，显式传入的 `max_pixels` 仍生效。

        - 除 `qwen4-max` 外，`vl_high_resolution_images：true`，使用固定分辨率策略，忽略 `max_pixels` 设置，超过此分辨率时会将图像总像素缩小至此上限内。

          <Accordion title="点击查看各模型像素上限">
            `vl_high_resolution_images`为`True`时，不同模型像素上限不同：

            - Qwen3.7系列、`Qwen3.6`系列、`Qwen3.5`系列、`Qwen3-VL系列`模型：`16777216`（每`Token`对应`32*32`像素，即`16384*32*32`）
            - `Qwen2.5-VL系列`模型：`12845056`（每`Token`对应`28*28`像素，即 `16384*28*28`）
          </Accordion>
        - `vl_high_resolution_images`为`false`，像素上限由 `max_pixels` 决定，输入图像的像素超过`max_pixels`会将图像缩小至`max_pixels`内。各模型的默认像素上限即`max_pixels`的默认值。

        > Java SDK 3.x 多模态（multimodal().chat()）为类型化字段 vlHighResolutionImages，文本生成（chat().completions()）无该入参，需经 `parameters` 透传。Python SDK 需经 `parameters` 透传。通过 HTTP 调用时，请将 `vl_high_resolution_images` 放入 `parameters` 对象中。

        <strong>vl\_enable\_image\_hw\_output</strong>`boolean`（可选）默认值为 `false`

        是否返回图像缩放后的尺寸。模型会对输入的图像进行缩放处理，配置为 True 时会返回图像缩放后的高度和宽度，开启流式输出时，该信息在最后一个数据块（chunk）中返回。支持[Qwen-VL模型](/zh/model-studio/vision)。

        > Python SDK 与 Java SDK 3.x 均无该参数的显式入参，需通过 `parameters` 透传。通过 HTTP 调用时，请将 `vl_enable_image_hw_output`放入 `parameters` 对象中。

        <strong>max\_tokens</strong>`integer`（可选，<strong>即将废弃</strong>）

        > 该参数即将废弃，新接入请使用 `max_completion_tokens`。

        该参数的含义随模型不同，具体如下：

        - deepseek-v4.1-flash、deepseek-v4-pro、deepseek-v4-pro-0813、deepseek-v4-flash-0731：模型回答与思维链内容之和的最大 Token 数。模型输出超过此值时生成将提前停止，返回的 `finish_reason` 为 `length`。其中 deepseek-v4.1-flash 会忽略 `thinking_budget` 参数。
        - `qwen4-max`: 最大 Token 数（思考与最终回答之和）。`max_tokens` 与 `max_completion_tokens` 等价；超过此上限时，生成提前停止，`finish_reason` 为 `length`。
        - glm-5.3：`max_tokens` 为模型回答与思维链内容之和的最大 Token 数，模型输出超过此值时生成将提前停止，返回的 `finish_reason` 为 `length`。glm-5.3 会忽略 `thinking_budget` 参数。
        - glm-5.2：不传入 `thinking_budget` 参数时，`max_tokens` 为模型回答与思维链内容之和的最大 Token 数，模型输出超过此值时生成将提前停止，返回的 `finish_reason` 为 `length`；传入 `thinking_budget` 参数时，`max_tokens` 仅为模型回答的最大 Token 数，思维链部分的 Token 数由 `thinking_budget` 单独控制。
        - 其他模型：模型回答的最大 Token 数（不包含思维链）。若生成内容超过此值，生成将提前停止，返回的 `finish_reason` 为 `length`。

        GLM 模型的默认值与最大值如下表所示，其他模型的默认值与最大值均为模型的最大输出长度。

| 供应方式  | 模型                                                                                             | 默认值   | 最大值    |
| ----- | ---------------------------------------------------------------------------------------------- | ----- | ------ |
| 阿里云直供 | glm-5.3、glm-5.2、glm-5.2-fast-preview、glm-5.1、glm-5                                             | 65536 | 131072 |
| 智谱直供  | ZHIPU/GLM-5.3、ZHIPU/GLM-5.3-Flash、ZHIPU/GLM-5.3-FlashX、ZHIPU/GLM-5.2、ZHIPU/GLM-5.1、ZHIPU/GLM-5 | 65536 | 131072 |

        > Java SDK 3.x 中为 `maxTokens`（已标记弃用）。与 `max_completion_tokens` 同时设置时，两个 SDK 的处理不同：Python SDK 会直接抛出 `ValueError`（包括经 `parameters` 透传的场景，该校验在文件上传等操作执行之前进行）；Java SDK 3.x 以 `maxCompletionTokens` 为准，不再发送 `max_tokens`。通过 HTTP 调用时，请将 `max_tokens` 放入 `parameters` 对象中。

        <strong>max\_completion\_tokens</strong>`integer`（可选）

        模型输出的最大长度，包含思维链和模型回答。模型输出超过此值时生成将提前停止，返回的 `finish_reason` 为 `length`。

        GLM 模型的默认值与最大值见 `max_tokens` 参数中的表格，其他模型的默认值与最大值均为模型的最大输出长度。

        与 `max_tokens` 的区别：`max_completion_tokens` 始终限制模型完整输出（思维链 + 回答）；`max_tokens` 的具体限制范围随模型及 `thinking_budget` 设置而异，见上文说明。思考类模型推荐使用 `max_completion_tokens`。

        支持以下模型：

        - 千问 Max：Qwen3.7-Max 及之后的模型
        - 千问 Plus：Qwen3.5-Plus 及之后的模型
        - 千问 Flash：Qwen3.5-Flash 及之后的模型
        - Kimi：kimi-k2.5 及其之后推出的Kimi模型
        - GLM：上表所列的阿里云直供和智谱直供模型
        - MiniMax：MiniMax-M2.5 及之后推出的MiniMax模型
        - DeepSeek：deepseek-v4-pro 及之后推出的DeepSeek模型

        > 除上表所列的智谱直供 GLM 模型外，以上模型均不包含其他三方直供模型。

        > 实际输出 Token 数与设置的 `max_completion_tokens` 值之间最多可能存在 10 个 Token 的误差。

        > Java SDK 3.x 文本生成与多模态均为类型化字段 <strong>maxCompletionTokens</strong>。与 `max_tokens` 同时设置时的 SDK 行为见 `max_tokens` 参数说明。通过 HTTP 调用时，请将 <strong>max\_completion\_tokens</strong>放入 <strong>parameters</strong> 对象中。

        <strong>seed</strong>`integer`（可选）

        随机数种子。用于确保在相同输入和参数下生成结果可复现。若调用时传入相同的 `seed` 且其他参数不变，模型将尽可能返回相同结果。

        取值范围：`[0,2 31 −1]`。

        <Accordion title="seed默认值">
          其余模型均为1234。
        </Accordion>

        > 通过HTTP调用时，请将 <strong>seed</strong>放入 <strong>parameters</strong> 对象中。

        <strong>stream</strong>`boolean`（可选）默认值为`false`

        是否流式输出回复。参数值：

        - false：模型生成完所有内容后一次性返回结果。
        - true：边生成边输出，即每生成一部分内容就立即输出一个片段（chunk）。

        > 该参数仅适用于 Python SDK（`create` 调用时传入）。Java SDK 3.x 无需该参数，直接调用 `createStreaming` 接口实现流式输出；通过HTTP实现流式输出请在Header中指定`X-DashScope-SSE`为`enable`。

        > Qwen3 商业版（思考模式）和 Qwen3 开源版只支持流式输出。

        <strong>incremental\_output</strong>`boolean`（可选）默认为`false`（Qwen3-Max、Qwen3-VL 和 [Qwen3 开源版](/zh/model-studio/models)模型默认值为 `true`）

        在流式输出模式下是否开启增量输出。推荐您优先设置为`true`。

        > Python SDK 2.0 流式输出默认增量返回（incremental\_output 默认 true），无需设置该参数。

        参数值：

        - false：每次输出为当前已经生成的整个序列，最后一次输出为生成的完整结果。

        ```plaintext
        I
        I like
        I like apple
        I like apple.
        ```

        - true（推荐）：增量输出，即后续输出内容不包含已输出的内容。您需要实时地逐个读取这些片段以获得完整的结果。

        ```plaintext
        I
        like
        apple
        .
        ```

        > Java SDK中为<strong>incrementalOutput</strong>*。*通过HTTP调用时，请将 <strong>incremental\_output</strong>放入 <strong>parameters</strong> 对象中。

        > 思考模式下的 Qwen3 模型只支持设置为 `true`。由于 Qwen3 商业版模型默认值为`false`，您需要在思考模式下手动设置为 `true`。

        > Qwen3 开源版模型不支持设置为 `false`。

        <strong>response\_format</strong>`object` （可选） 默认值为`{"type": "text"}`

        返回内容的格式。可选值：

        - `{"type": "text"}`：输出文字回复；
        - `{"type": "json_object"}`：输出标准格式的JSON字符串。
        - `{"type": "json_schema", "json_schema": {...}}`：输出严格符合指定 JSON Schema 的JSON字符串，可精确控制输出结构与字段类型。

        > 相关文档：[结构化输出](/zh/model-studio/qwen-structured-output)。`json_object` 与 `json_schema` 支持的模型不同，参见[支持的模型](/zh/model-studio/qwen-structured-output#7a8e438e89xeq)。

        > 若指定为`{"type": "json_object"}`，需在提示词中明确指示模型输出JSON，如：“请按照json格式输出”，否则会报错；若指定为`{"type": "json_schema", ...}`，提示词无需包含 JSON 关键词。

        > Java SDK中为responseFormat*。*通过HTTP调用时，请将 <strong>response\_format</strong>放入 <strong>parameters</strong> 对象中。

        <Accordion title="属性">
          <strong>type</strong>`string`<strong>（必选）</strong>

          返回内容的格式。可选值：

          - `text`：输出文字回复；
          - `json_object`：输出标准格式的JSON字符串；
          - `json_schema`：输出严格符合 `json_schema` 字段所定义结构的JSON字符串。

          <strong>json\_schema</strong>`object`（可选）

          `type` 为 `json_schema` 时必须设置，用于定义模型输出需要遵循的 JSON 结构。相关文档：[获取指定格式的输出](/zh/model-studio/qwen-structured-output#a4f5d7108anxd)。

          > DashScope 方式需手动构造 JSON Schema，格式与示例参见[获取指定格式的输出](/zh/model-studio/qwen-structured-output#a4f5d7108anxd)。Java SDK 3.x 通过 `responseFormat` 传入完整 Map（含 `type` 与 `json_schema`）即可使用。

          <Accordion title="属性">
            <strong>name</strong>`string`<strong>（必选）</strong>

            Schema 的名称。

            <strong>schema</strong>`object`<strong>（必选）</strong>

            描述输出结构的 JSON Schema 对象。通过 `properties` 定义字段结构，通过 `required` 声明必填字段列表，通过 `additionalProperties` 控制是否允许输出未在 Schema 中定义的字段（推荐设置为 `false`，即只输出已定义的字段）。支持的数据类型：string、number、integer、boolean、object、array、enum。相关文档：[配置指南](/zh/model-studio/qwen-structured-output#001cb6ae072tc)。

            <strong>strict</strong>`boolean`（可选）

            是否严格遵循 `schema` 定义的结构。推荐设置为 `true`。
          </Accordion>
        </Accordion>

        <strong>result\_format</strong>`string`（可选）默认为`text`（Qwen3-Max、Qwen3-VL、Qwen3 开源模型与 Qwen-Long 模型默认值为 `message`）

        返回数据的格式。推荐您优先设置为`message`，可以更方便地进行[多轮对话](/zh/model-studio/multi-round-conversation)。

        > Python SDK 2.0 固定返回 message 形态，无需设置该参数；该参数仅 HTTP 接口调用需关注。

        > 平台后续将统一调整默认值为`message`。

        > Java SDK 3.x 无该参数的入参，固定以 `message` 格式返回，无需设置。通过 HTTP 调用时，请将 <strong>result\_format</strong>放入 <strong> parameters</strong> 对象中。

        > 模型为千问 VL 或 Audio 时，设置`text`不生效。

        > Qwen3-Max、Qwen3-VL、思考模式下的 Qwen3 模型只能设置为`message`，由于 Qwen3 商业版模型默认值为`text`，您需要将其设置为`message`。

        > 如果您使用 Java SDK 调用Qwen3 开源模型，并且传入了 `text`，依然会以 `message`格式进行返回。

        <strong>logprobs</strong> `boolean` （可选）默认值为 `false`

        是否返回生成 Token 的对数概率。设为 `true` 时，通过 `output.choices[].logprobs.content` 返回。

        支持以下模型：

        - Qwen 大语言模型（Max、Plus、Flash、开源版）
        - Qwen3-VL-Plus 系列（包含稳定版模型）

        > 通过HTTP调用时，请将 <strong>logprobs</strong>放入 <strong>parameters</strong> 对象中。

        <strong>top\_logprobs</strong> `integer` （可选）默认值为0

        指定在每一步生成时，返回模型最大概率的候选 Token 个数。

        取值范围：\[0,5]

        仅当 `logprobs` 为 `true` 时生效。

        > Java SDK中为<strong>topLogprobs</strong>*。*通过HTTP调用时，请将 <strong>top\_logprobs</strong>放入 <strong>parameters</strong> 对象中。

        <strong>n</strong>`integer`（可选） 默认值为1

        生成响应的个数，取值范围是`1-4`。对于需要生成多个响应的场景（如创意写作、广告文案等），可以设置较大的 n 值。

        > kimi/kimi-k3.1-pro 和 kimi/kimi-k3.1-pro-highspeed 不支持此参数。

        > 当前仅支持 `qwen4-max`、[Qwen3（非思考模式）](/zh/model-studio/deep-thinking)、qwen-plus-character 模型，且在传入 tools 参数时固定为1。

        > 设置较大的 n 值不会增加输入 Token 消耗，会增加输出 Token 的消耗。

        > 通过HTTP调用时，请将 <strong>n</strong>放入 <strong>parameters</strong> 对象中。

        <strong>stop</strong>`string 或 array`（可选）

        用于指定停止词。当模型生成的文本中出现 `stop` 指定的字符串或 `token_id` 时，生成将立即终止。

        可传入敏感词以控制模型的输出。

        > stop为数组时，不可将`token_id`和字符串同时作为元素输入，比如不可以指定为`["你好",104307]`。

        > 通过HTTP调用时，请将 <strong>stop</strong>放入 <strong>parameters</strong> 对象中。

        <strong>tools</strong>`array`（可选）

        包含一个或多个工具对象的数组，供模型在 Function Calling 中调用。相关文档：[Function Calling](/zh/model-studio/qwen-function-calling)

        使用 `tools` 时，必须将`result_format`设为`message`。

        发起 Function Calling，或提交工具执行结果时，都必须设置`tools`参数。

        <Accordion title="属性">
          <strong>type</strong>`string`<strong>（必选）</strong>

          工具类型，当前仅支持`function`。

          <strong>function</strong>`object`<strong>（必选）</strong>

          <Accordion title="属性">
            <strong>name</strong>`string`<strong>（必选）</strong>

            工具函数的名称，必须是字母、数字，可以包含下划线和短划线，最大长度为64。

            <strong>description</strong>`string`<strong>（必选）</strong>

            工具函数的描述，供模型选择何时以及如何调用工具函数。

            <strong>parameters</strong>`object`（可选）默认值为 `{}`

            工具的参数描述，需要是一个合法的JSON Schema。JSON Schema的描述可以见[链接](https://json-schema.org/understanding-json-schema)。若`parameters`参数为空，表示该工具没有入参（如时间查询工具）。

            > 为提高工具调用的准确性，建议传入 `parameters`。
          </Accordion>
        </Accordion>

        > 通过HTTP调用时，请将 <strong>tools</strong>放入 <strong>parameters</strong> 对象中。暂时不支持qwen-vl与qwen-audio系列模型。

        <strong>tool\_choice</strong>`string 或 object`（可选）默认值为 `auto`

        工具选择策略。若需对某类问题强制指定工具调用方式（例如始终使用某工具或禁用所有工具），可设置此参数。

        - `auto`

          大模型自主选择工具策略；
        - `none`

          若在特定请求中希望临时禁用工具调用，可设定`tool_choice`参数为`none`；
        - `required`

          若希望强制调用至少一个工具，可设定`tool_choice`参数为`required`，模型将始终返回工具调用信息。

          > Qwen 系列模型暂不支持`required`：非思考模式下无法保证一定调用工具，思考模式下当前不支持`required`。
        - `{"type": "function", "function": {"name": "the_function_to_call"}}`

          若希望强制调用某个工具，可设定`tool_choice`参数为`{"type": "function", "function": {"name": "the_function_to_call"}}`，其中`the_function_to_call`是指定的工具函数名称。

          > 思考模式的模型不支持强制调用某个工具。

        > Java SDK中为<strong>toolChoice</strong>*。*通过HTTP调用时，请将 <strong>tool\_choice</strong>放入 <strong>parameters</strong> 对象中。

        <strong>parallel\_tool\_calls</strong> `boolean` （可选）默认值为 `false`

        是否开启并行工具调用。

        > kimi/kimi-k3.1-pro 和 kimi/kimi-k3.1-pro-highspeed 不支持此参数。

        可选值：

        - `true`：开启
        - `false`：不开启。

        并行工具调用详情请参见：[并行工具调用](/zh/model-studio/qwen-function-calling#cb6b5c484bt4x)。

        > Java SDK中为<strong>parallelToolCalls</strong>*。*通过HTTP调用时，请将 <strong>parallel\_tool\_calls</strong>放入 <strong>parameters</strong> 对象中。

        <strong>enable\_search</strong>`boolean`（可选）默认值为`false`

        模型在生成文本时是否使用互联网搜索结果进行参考。取值如下：

        - true：启用互联网搜索，模型会将搜索结果作为文本生成过程中的参考信息，但模型会基于其内部逻辑判断是否使用互联网搜索结果。

          > 若开启后未联网搜索，可优化提示词，或设置`search_options`中的`forced_search`参数开启强制搜索。
        - false：关闭互联网搜索。

        计费信息请参见[计费说明](/zh/model-studio/web-search#92ce83df3a599)。

        > Java SDK中为<strong>enableSearch</strong>*。*通过HTTP调用时，请将 <strong>enable\_search</strong>放入 <strong>parameters</strong> 对象中。

        > 启用互联网搜索功能可能会增加 Token 的消耗。

        <strong>search\_options</strong>`object`（可选）

        联网搜索的策略。仅当`enable_search`为`true`时生效。详情参见[联网搜索](/zh/model-studio/web-search)。

        > 通过HTTP调用时，请将 <strong>search\_options</strong>放入 <strong>parameters</strong> 对象中。Java SDK中为<strong>searchOptions</strong>。

        <Accordion title="属性">
          <strong>enable\_source</strong>`boolean`（可选）默认值为`false`

          在返回结果中是否展示搜索到的信息。参数值：

          - true：展示；
          - false：不展示。

          <strong>enable\_citation</strong> `boolean`（可选）默认值为`false`

          是否开启\[1]或\[ref\_1]样式的角标标注功能。在`enable_source`为`true`时生效。参数值：

          - true：开启；
          - false：不开启。

          <strong>citation\_format</strong> `string`（可选）默认值为`"[<number>]"`

          角标样式。在`enable_citation`为`true`时生效。参数值：

          - \[\<number>]：角标形式为`[1]`；
          - \[ref\_\<number>]：角标形式为`[ref_1]`。

          <strong>forced\_search</strong> `boolean`（可选）默认值为`false`

          是否强制开启搜索。参数值：

          - true：强制开启；
          - false：不强制开启。

          <strong>search\_strategy</strong> `string`（可选）默认值为`turbo`

          搜索互联网信息的策略。

          可选值：

          - `turbo` （默认）: 兼顾响应速度与搜索效果，适用于大多数场景。
          - `max`: 采用更全面的搜索策略，可调用多源搜索引擎，以获取更详尽的搜索结果，但响应时间可能更长。
          - `agent`：可多次调用联网搜索工具与大模型，实现多轮信息检索与内容整合。

            > 对于 qwen3.7-max、qwen3.7-max-2026-05-20、qwen3.5-plus、qwen3.5-plus-2026-02-15、qwen3.5-flash 和 qwen3.5-flash-2026-02-23，该策略仅适用于非思考模式（仅支持流式输出）。

            > 启用该策略时，仅支持<strong>返回搜索来源</strong>（`enable_source: true`），其他联网搜索功能不可用。

          deepseek-v4.1-flash-1017：`turbo`、`max`、`agent` 或 `agent_max`（[联网搜索](/zh/model-studio/web-search)）。

          <strong>enable\_search\_extension</strong> `boolean`（可选）默认值为`false`

          是否开启特定领域增强。参数值：

          - `true`

            开启。
          - `false`（默认值）

            不开启。

          <strong>prepend\_search\_result</strong> `boolean`（可选）默认值为`false`

          在流式输出且`enable_source`为`true`时，可通过`prepend_search_result`配置<strong>第一个返回的数据包</strong>是否只包含搜索来源信息。可选值：

          - `true`

            只包含搜索来源信息。
          - `false`（默认值）

            包含搜索来源信息与大模型回复信息。

          > Python SDK 经 `search_options` 的 `prepend_search_result` 字段传入；Java SDK 3.x 经 `searchOptions`（Map 中含 `prepend_search_result` 字段）传入。
        </Accordion>

        <strong>X-DashScope-DataInspection</strong>`string` （可选）

        在千问 API 的内容安全能力基础上，可通过 AI 安全护栏进一步识别输入输出内容的违规信息。参数值为 JSON 字符串，`input` 和 `output` 分别对应输入和输出，取值为 `cip` 时使用 AI 安全护栏进一步识别该方向的违规信息，可分别设置：

        - `'{"input":"cip","output":"cip"}'`：输入和输出均使用 AI 安全护栏进一步识别；
        - `'{"input":"cip"}'`：仅对输入使用 AI 安全护栏进一步识别；
        - `'{"output":"cip"}'`：仅对输出使用 AI 安全护栏进一步识别；
        - 不设置该参数：不启用 AI 安全护栏。

        通过 HTTP 调用时请放入请求头：`-H "X-DashScope-DataInspection: {\"input\": \"cip\", \"output\": \"cip\"}"`；

        通过 Python SDK 调用时请通过`headers`配置：`headers={'X-DashScope-DataInspection': '{"input":"cip","output":"cip"}'}`。

        详细使用方法请参见[输入输出 AI 安全护栏](/zh/model-studio/content-security)；若不想修改调用代码，可通过[业务空间维度开关](/zh/model-studio/content-security#h2-workspace-switch)启用护栏。

        > Java SDK 3.x 通过请求级 `RequestOptions` 设置：`.header("X-DashScope-DataInspection", "{\"input\": \"cip\", \"output\": \"cip\"}")`，随 `create(params, options)` 传入。

        > 不适用于Qwen-Audio 系列模型。

        <strong>X-DashScope-WorkSpace</strong>`string`（可选）

        通过共享域名（如 `https://dashscope.aliyuncs.com`）调用时，用于指定请求所属的业务空间 ID，域名与地域对照参见 [Base URL 总览](/zh/model-studio/base-url)。使用业务空间专属域名（`https://{WorkspaceId}.{region}.maas.aliyuncs.com`）调用时无需设置。

        > Python SDK 与 Java SDK 在 Client/builder 中配置 `workspace` 后会自动携带该请求头。

        <strong>X-DashScope-OssResourceResolve</strong>`string`（可选）

        是否由服务端解析请求中的 OSS 路径输入。设为 `enable` 时，消息中传入的 `oss://` 路径（需为阿里云百炼可访问的 OSS 地址）将由服务端直接读取，无需先下载再上传。

        > Python SDK 传入 `oss://` 输入时自动携带该请求头；传入 `file://` 本地文件路径时，SDK 会先将文件自动上传至临时 OSS，再以 URL 形式发送请求。

        <strong>skill</strong>`array`（可选）

        技能参数，用于启用特定生成技能（如PPT生成）。仅`qwen-doc-turbo`模型支持。详细用法请参见[生成PPT](/zh/model-studio/data-mining-qwen-doc#f6a7b8c9d0pp1)。

        > 通过HTTP调用时，请将 <strong>skill</strong>放入 <strong>parameters</strong> 对象中。

        > 使用 <strong>skill 时，stream</strong> 必须设置为 <strong>true</strong>。

        <Accordion title="属性">
          <strong>type</strong>`string`<strong>（必选）</strong>

          技能类型。当前支持：

          - `ppt`：PPT生成。

          <strong>mode</strong>`string` （可选）

          PPT生成模式。可选值：

          - `general` （默认值）：模板模式，需配合`template_id` 使用，生成HTML格式的PPT。
          - `creative` ：创意模式，无需模板，生成图版PPT（每页为图片）。

          <strong>template\_id</strong>`string`（可选）

          PPT模板ID。与`mode`为`general`或未设置`mode`时配合使用。可选值：

          - `news_01`：新闻模板
          - `summary_01`：总结模板
          - `internet_01`：互联网模板
          - `thesis_01`：论文模板
        </Accordion>

        <strong>translation\_options</strong>`object`（可选）

        翻译模型（Qwen-MT 系列）专用参数，用于设置源语种、目标语种及术语干预、翻译记忆、领域提示等翻译定制能力。完整用法与示例：[翻译能力（Qwen-MT）](/zh/model-studio/machine-translation)。

        <Accordion title="属性">
          <strong>source\_lang</strong> `string`<strong>（必选）</strong>

          源语种的英文全称（如 `Chinese`、`English`）。设为 `auto` 时自动检测源语种；显式指定有利于提升翻译准确率。支持的语种列表：[支持的语言](/zh/model-studio/machine-translation#038d2865bbydc)。

          <strong>target\_lang</strong> `string`<strong>（必选）</strong>

          目标语种的英文全称。

          <strong>domains</strong> `string`（可选）

          领域提示，传入领域名称后模型按该领域的语言风格翻译，详见[领域提示](/zh/model-studio/machine-translation#4af23a31db7lf)。

          <strong>terms</strong> `array`（可选）

          术语表，用于术语干预。每个元素包含 `source`（术语原文）与 `target`（指定译文），模型将参考术语表翻译，详见[术语干预](/zh/model-studio/machine-translation#2bf54a5ab5voe)。

          <strong>tm\_list</strong> `array`（可选）

          翻译记忆库。每个元素为一组源文-译文句对（`source`/`target`），模型将在当次翻译任务中模仿这些示例的风格，详见[翻译记忆](/zh/model-studio/machine-translation#17e15234e7gfp)。
        </Accordion>

        > Python SDK 与 Java SDK 均无该参数的显式入参，需通过 `parameters` 透传。通过 HTTP 调用时，请将 `translation_options` 放入 `parameters` 对象中。

        <strong>ocr\_options</strong>`object`（可选）

        Qwen-VL-OCR 模型专用参数，用于指定 OCR 内置任务及字段抽取模板。完整用法与各任务的输出格式：[文字提取（Qwen-OCR）](/zh/model-studio/qwen-vl-ocr#3ea70c9a1a4lz)。

        <Accordion title="属性">
          <strong>task</strong> `string`<strong>（必选）</strong>

          OCR 内置任务类型。可选值：

          - `advanced_recognition`：高精识别，同时识别文本内容与位置坐标，结果从 `ocr_result` 字段获取；
          - `key_information_extraction`：键值信息提取，从票据、证件、表单中提取结构化信息；
          - `text_recognition`：通用文字识别；
          - `table_parsing`：表格解析，以 HTML 格式返回；
          - `document_parsing`：文档解析；
          - `formula_recognition`：公式识别；
          - `multi_lan`：多语种文字识别。

          <strong>task\_config</strong> `object`（可选）

          任务配置。属性 `result_schema`：自定义 JSON 抽取模板，定义字段名（key）后模型自动填充对应值（value），最多支持 3 层嵌套；不传入时模型自动提取图像中全部字段。
        </Accordion>

        > Python SDK 与 Java SDK 均无该参数的显式入参，需通过 `parameters` 透传。通过 HTTP 调用时，请将 `ocr_options` 放入 `parameters` 对象中。

        <strong>modalities</strong>`array`（可选）默认值为`["text"]`

        输出数据的模态，仅适用于 Qwen-Omni 系列模型。相关文档：[非实时（Qwen-Omni）](/zh/model-studio/qwen-omni)。

        可选值：

        - `["text","audio"]`：输出文本与音频，适用于支持音频输出的模型；
        - `["text"]`：仅输出文本。

        <strong>audio</strong>`object`（可选）

        输出音频的配置，仅在 `modalities` 包含 `audio` 时生效。输出音频数据从响应的 `output.audio` 字段获取。

        <Accordion title="属性">
          <strong>voice</strong>`string`<strong>（必选）</strong>

          输出音频的音色。支持的音色列表参见[非实时（Qwen-Omni）](/zh/model-studio/qwen-omni#554204e17eih2)。

          <strong>format</strong>`string`<strong>（必选）</strong>

          输出音频的格式，仅支持设定为`wav`。
        </Accordion>

        > Python SDK 与 Java SDK 均无该参数的显式入参，需通过 `parameters` 透传。通过 HTTP 调用时，请将 `modalities` 与 `audio` 放入 `parameters` 对象中。
      </td>

      <td style={{  verticalAlign: "top"  }}>
        <div className="text-api-example stick-top">
          <Tabs>
            <Tab title="文本输入">
              <Tabs>
                <Tab title="Python">
                  ```python
                  import os
                  import dashscope

                  # 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
                  client = dashscope.Client(
                      # 若没有配置环境变量，请用百炼API Key将下行替换为：api_key="sk-xxx"
                      # 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                      api_key=os.getenv('DASHSCOPE_API_KEY'),
                      workspace="{WorkspaceId}",
                      region="cn-beijing",
                  )

                  messages = [
                      {'role': 'system', 'content': [{'text': 'You are a helpful assistant.'}]},
                      {'role': 'user', 'content': [{'text': '你是谁？'}]}
                  ]
                  response = client.multimodal.chat.create(
                      # 此处以qwen4-max为例，可按需更换模型名称。模型列表：https://help.aliyun.com/zh/model-studio/getting-started/models
                      model="qwen4-max",
                      messages=messages,
                      )
                  print(response)
                  ```
                </Tab>

                <Tab title="Java">
                  ```java expandable
                  // 建议dashscope SDK的版本 >= 3.0.0
                  import java.util.Arrays;
                  import java.util.Collections;
                  import java.util.List;
                  import com.alibaba.dashscope.DashScopeClient;
                  import com.alibaba.dashscope.types.multimodal.ContentPart;
                  import com.alibaba.dashscope.types.multimodal.MultimodalChatCompletion;
                  import com.alibaba.dashscope.types.multimodal.MultimodalChatCreateParams;
                  import com.alibaba.dashscope.types.multimodal.MultimodalMessage;

                  public class Main {
                      public static void main(String[] args) {
                          // 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
                          try (DashScopeClient client = DashScopeClient.builder()
                                  // 若没有配置环境变量，请用百炼API Key将下行替换为：.apiKey("sk-xxx")
                                  // 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                                  .apiKey(System.getenv("DASHSCOPE_API_KEY"))
                                  .workspace("{WorkspaceId}")
                                  .region("cn-beijing")
                                  .build()) {
                              List<MultimodalMessage> messages = Arrays.asList(
                                      MultimodalMessage.system(Collections.singletonList(ContentPart.text("You are a helpful assistant."))),
                                      MultimodalMessage.user(Collections.singletonList(ContentPart.text("你是谁？"))));
                              // 此处以qwen4-max为例，可按需更换模型名称。模型列表：https://help.aliyun.com/zh/model-studio/getting-started/models
                              MultimodalChatCompletion response = client.multimodal().chat().create(
                                      MultimodalChatCreateParams.builder()
                                              .model("qwen4-max")
                                              .messages(messages)
                                              .build());
                              System.out.println(response.outputText());
                          } catch (Exception e) {
                              // 使用日志框架记录异常信息
                              System.err.println("An error occurred while calling the generation service: " + e.getMessage());
                          }
                      }
                  }
                  ```
                </Tab>

                <Tab title="PHP（HTTP）">
                  ```php expandable
                  <?php

                  $url = "https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1/services/aigc/multimodal-generation/generation";
                  $apiKey = getenv('DASHSCOPE_API_KEY');

                  $data = [
                      // 此处以qwen4-max为例，可按需更换模型名称。模型列表：https://help.aliyun.com/zh/model-studio/getting-started/models
                      "model" => "qwen4-max",
                      "input" => [
                          "messages" => [
                              [
                                  "role" => "system",
                                  "content" => [["text" => "You are a helpful assistant."]]
                              ],
                              [
                                  "role" => "user",
                                  "content" => [["text" => "你是谁？"]]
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
                  curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
                  curl_setopt($ch, CURLOPT_HTTPHEADER, [
                      "Authorization: Bearer $apiKey",
                      "Content-Type: application/json"
                  ]);

                  $response = curl_exec($ch);
                  $httpCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);

                  if ($httpCode == 200) {
                      echo "Response: " . $response;
                  } else {
                      echo "Error: " . $httpCode . " - " . $response;
                  }

                  curl_close($ch);
                  ?>
                  ```
                </Tab>

                <Tab title="Node.js（HTTP）">
                  DashScope 未提供 Node.js 环境的 SDK。如需通过 OpenAI Node.js SDK调用，请参考本文的[OpenAI](/zh/model-studio/qwen-api-reference)章节。

                  ```javascript expandable
                  import fetch from 'node-fetch';

                  const apiKey = process.env.DASHSCOPE_API_KEY;

                  const data = {
                      model: "qwen4-max", // 此处以qwen4-max为例，可按需更换模型名称。模型列表：https://help.aliyun.com/zh/model-studio/getting-started/models
                      input: {
                          messages: [
                              {
                                  role: "system",
                                  content: [{ text: "You are a helpful assistant." }]
                              },
                              {
                                  role: "user",
                                  content: [{ text: "你是谁？" }]
                              }
                          ]
                      },
                      parameters: {
                          result_format: "message"
                      }
                  };

                  fetch('https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1/services/aigc/multimodal-generation/generation', {
                      method: 'POST',
                      headers: {
                          'Authorization': `Bearer ${apiKey}`,
                          'Content-Type': 'application/json'
                      },
                      body: JSON.stringify(data)
                  })
                  .then(response => response.json())
                  .then(data => {
                      console.log(JSON.stringify(data));
                  })
                  .catch(error => {
                      console.error('Error:', error);
                  });
                  ```
                </Tab>

                <Tab title="C#（HTTP）">
                  ```csharp expandable
                  using System.Net.Http.Headers;
                  using System.Text;

                  class Program
                  {
                      private static readonly HttpClient httpClient = new HttpClient();

                      static async Task Main(string[] args)
                      {
                          // 若没有配置环境变量，请用百炼API Key将下行替换为：string? apiKey = "sk-xxx";
                          string? apiKey = Environment.GetEnvironmentVariable("DASHSCOPE_API_KEY");

                          if (string.IsNullOrEmpty(apiKey))
                          {
                              Console.WriteLine("API Key 未设置。请确保环境变量 'DASHSCOPE_API_KEY' 已设置。");
                              return;
                          }

                          // 设置请求 URL 和内容
                          string url = "https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1/services/aigc/multimodal-generation/generation";
                          // 此处以qwen4-max为例，可按需更换模型名称。模型列表：https://help.aliyun.com/zh/model-studio/getting-started/models
                          string jsonContent = @"{
                              ""model"": ""qwen4-max"",
                              ""input"": {
                                  ""messages"": [
                                      {
                                          ""role"": ""system"",
                                          ""content"": [{""text"": ""You are a helpful assistant.""}]
                                      },
                                      {
                                          ""role"": ""user"",
                                          ""content"": [{""text"": ""你是谁？""}]
                                      }
                                  ]
                              },
                              ""parameters"": {
                                  ""result_format"": ""message""
                              }
                          }";

                          // 发送请求并获取响应
                          string result = await SendPostRequestAsync(url, jsonContent, apiKey);

                          // 输出结果
                          Console.WriteLine(result);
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
                </Tab>

                <Tab title="Go（HTTP）">
                  DashScope 未提供 Go 的 SDK。如需通过 OpenAI Go SDK调用，请参考本文的[OpenAI-Go](/zh/model-studio/qwen-api-reference)章节。

                  ```go expandable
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

                  type ContentItem struct {
                  	Text string `json:"text"`
                  }

                  type Message struct {
                  	Role    string        `json:"role"`
                  	Content []ContentItem `json:"content"`
                  }

                  type Input struct {
                  	Messages []Message `json:"messages"`
                  }

                  type Parameters struct {
                  	ResultFormat string `json:"result_format"`
                  }

                  type RequestBody struct {
                  	Model      string     `json:"model"`
                  	Input      Input      `json:"input"`
                  	Parameters Parameters `json:"parameters"`
                  }

                  func main() {
                  	// 创建 HTTP 客户端
                  	client := &http.Client{}

                  	// 构建请求体
                  	requestBody := RequestBody{
                  		// 此处以qwen4-max为例，可按需更换模型名称。模型列表：https://help.aliyun.com/zh/model-studio/getting-started/models
                  		Model: "qwen4-max",
                  		Input: Input{
                  			Messages: []Message{
                  				{
                  					Role:    "system",
                  					Content: []ContentItem{{Text: "You are a helpful assistant."}},
                  				},
                  				{
                  					Role:    "user",
                  					Content: []ContentItem{{Text: "你是谁？"}},
                  				},
                  			},
                  		},
                  		Parameters: Parameters{
                  			ResultFormat: "message",
                  		},
                  	}

                  	jsonData, err := json.Marshal(requestBody)
                  	if err != nil {
                  		log.Fatal(err)
                  	}

                  	// 创建 POST 请求
                  	req, err := http.NewRequest("POST", "https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1/services/aigc/multimodal-generation/generation", bytes.NewBuffer(jsonData))
                  	if err != nil {
                  		log.Fatal(err)
                  	}

                  	// 设置请求头
                  	// 若没有配置环境变量，请用百炼API Key将下行替换为：apiKey := "sk-xxx"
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
                  	bodyText, err := io.ReadAll(resp.Body)
                  	if err != nil {
                  		log.Fatal(err)
                  	}

                  	// 打印响应内容
                  	fmt.Printf("%s\n", bodyText)
                  }
                  ```
                </Tab>

                <Tab title="curl">
                  ```bash
                  curl --location "https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1/services/aigc/multimodal-generation/generation" \
                  --header "Authorization: Bearer $DASHSCOPE_API_KEY" \
                  --header "Content-Type: application/json" \
                  --data '{
                      "model": "qwen4-max",
                      "input":{
                          "messages":[
                              {
                                  "role": "system",
                                  "content": [{"text": "You are a helpful assistant."}]
                              },
                              {
                                  "role": "user",
                                  "content": [{"text": "你是谁？"}]
                              }
                          ]
                      },
                      "parameters": {
                          "result_format": "message"
                      }
                  }'
                  ```
                </Tab>

                <Tab title="dashscope CLI">
                  通过 dashscope 命令行调用。

                  ```bash
                  export DASHSCOPE_API_KEY="your-api-key"
                  # 将 {WorkspaceId} 替换为业务空间ID，cn-beijing 替换为对应地域（新加坡: ap-southeast-1, 美东: us-east-1）
                  export DASHSCOPE_HTTP_BASE_URL="https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1"
                  dashscope generation create -m qwen-plus -p "你好"
                  ```

                  <Tip>SDK Expert 交互式助手可按自然语言完成同样的开发与排障，见 [DashScope SDK Expert](/zh/model-studio/dashscope-sdk-expert)。</Tip>

                  完整地域表见 [Base URL 总览](/zh/model-studio/base-url)。
                </Tab>
              </Tabs>
            </Tab>

            <Tab title="流式输出">
              > 相关文档：[流式输出](/zh/model-studio/stream)。

              <Tabs>
                <Tab title="文本生成模型">
                  <CodeGroup dropdown>
                    ```python Python
                    import os
                    import dashscope

                    # 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
                    client = dashscope.Client(
                        # 若没有配置环境变量，请用百炼API Key将下行替换为：api_key="sk-xxx"
                        # 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                        api_key=os.getenv('DASHSCOPE_API_KEY'),
                        workspace="{WorkspaceId}",
                        region="cn-beijing",
                    )

                    messages = [
                        {'role':'system','content':'you are a helpful assistant'},
                        {'role': 'user','content': '你是谁？'}
                    ]
                    responses = client.chat.completions.create(
                        # 此处以qwen-plus为例，可按需更换为其它文本生成模型
                        model="qwen-plus",
                        messages=messages,
                        stream=True,
                        # 流式输出默认为增量模式：每个数据块仅包含新生成的内容。
                        )
                    for response in responses:
                        print(response.choices[0].delta.content, end="")
                    ```

                    ```java Java expandable
                    import java.util.Arrays;
                    import java.util.List;
                    import com.alibaba.dashscope.DashScopeClient;
                    import com.alibaba.dashscope.types.common.ResponseStream;
                    import com.alibaba.dashscope.types.completions.ChatCompletionChunk;
                    import com.alibaba.dashscope.types.completions.ChatCompletionCreateParams;
                    import com.alibaba.dashscope.types.completions.Delta;
                    import com.alibaba.dashscope.types.messages.Message;

                    public class Main {
                        public static void main(String[] args) {
                            // 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
                            try (DashScopeClient client = DashScopeClient.builder()
                                    // 若没有配置环境变量，请用百炼API Key将下行替换为：.apiKey("sk-xxx")
                                    // 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                                    .apiKey(System.getenv("DASHSCOPE_API_KEY"))
                                    .workspace("{WorkspaceId}")
                                    .region("cn-beijing")
                                    .build()) {
                                List<Message> messages = Arrays.asList(
                                        Message.system("you are a helpful assistant"),
                                        Message.user("你是谁？"));
                                // 流式输出默认为增量模式：每个数据块仅包含新生成的内容。
                                try (ResponseStream<ChatCompletionChunk> responses = client.chat().completions().createStreaming(
                                        // 此处以qwen-plus为例，可按需更换为其它文本生成模型
                                        ChatCompletionCreateParams.builder()
                                                .model("qwen-plus")
                                                .messages(messages)
                                                .build())) {
                                    for (ChatCompletionChunk response : responses) {
                                        Delta delta = response.delta();
                                        if (delta != null && delta.getContent() != null) {
                                            System.out.print(delta.getContent());
                                        }
                                    }
                                }
                            } catch (Exception e) {
                                System.err.println("An exception occurred: " + e.getMessage());
                            }
                        }
                    }
                    ```

                    ```bash curl
                    curl --location "https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1/services/aigc/text-generation/generation" \
                    --header "Authorization: Bearer $DASHSCOPE_API_KEY" \
                    --header "Content-Type: application/json" \
                    --header "X-DashScope-SSE: enable" \
                    --data '{
                        "model": "qwen-plus",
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
                            "result_format": "message",
                            "incremental_output":true
                        }
                    }'
                    ```
                  </CodeGroup>
                </Tab>

                <Tab title="多模态模型">
                  <CodeGroup dropdown>
                    ```python Python expandable
                    import os
                    import dashscope

                    # 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
                    # 若使用新加坡地域的模型，请将下行region替换为：region="ap-southeast-1"
                    client = dashscope.Client(
                        # 若没有配置环境变量，请用百炼API Key将下行替换为：api_key="sk-xxx"
                        # 新加坡和北京地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                        api_key=os.getenv("DASHSCOPE_API_KEY"),
                        workspace="{WorkspaceId}",
                        region="cn-beijing",
                    )

                    messages = [
                        {
                            "role": "user",
                            "content": [
                                {"image": "https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20241022/emyrja/dog_and_girl.jpeg"},
                                {"text": "图中描绘的是什么景象?"}
                            ]
                        }
                    ]

                    responses = client.multimodal.chat.create(
                        # 可按需更换为其它多模态模型，并修改相应的 messages
                        model='qwen3-vl-plus',
                        messages=messages,
                        stream=True,
                        # 流式输出默认为增量模式：每个数据块仅包含新生成的内容。
                        )

                    full_content = ""
                    print("流式输出内容为：")
                    for response in responses:
                        if response.choices[0].delta.content:
                            print(response.choices[0].delta.content)
                            full_content += response.choices[0].delta.content
                    print(f"完整内容为：{full_content}")
                    ```

                    ```java Java expandable
                    import java.util.Arrays;
                    import java.util.Collections;
                    import java.util.List;
                    import com.alibaba.dashscope.DashScopeClient;
                    import com.alibaba.dashscope.types.common.ResponseStream;
                    import com.alibaba.dashscope.types.multimodal.ContentPart;
                    import com.alibaba.dashscope.types.multimodal.MultimodalChatChunk;
                    import com.alibaba.dashscope.types.multimodal.MultimodalChatCreateParams;
                    import com.alibaba.dashscope.types.multimodal.MultimodalChoice;
                    import com.alibaba.dashscope.types.multimodal.MultimodalMessage;

                    public class Main {

                        public static void main(String[] args) {
                            // 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
                            // 若使用新加坡地域的模型，请将下行region替换为：.region("ap-southeast-1")
                            try (DashScopeClient client = DashScopeClient.builder()
                                    // 若没有配置环境变量，请用百炼API Key将下行替换为：.apiKey("sk-xxx")
                                    // 新加坡和北京地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                                    .apiKey(System.getenv("DASHSCOPE_API_KEY"))
                                    .workspace("{WorkspaceId}")
                                    .region("cn-beijing")
                                    .build()) {
                                List<MultimodalMessage> messages = Collections.singletonList(
                                        MultimodalMessage.user(Arrays.asList(
                                                ContentPart.image("https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20241022/emyrja/dog_and_girl.jpeg"),
                                                ContentPart.text("图中描绘的是什么景象？"))));
                                // 流式输出默认为增量模式：每个数据块仅包含新生成的内容。
                                try (ResponseStream<MultimodalChatChunk> responses = client.multimodal().chat().createStreaming(
                                        // 可按需更换为其它多模态模型，并修改相应的 messages
                                        MultimodalChatCreateParams.builder()
                                                .model("qwen3-vl-plus")
                                                .messages(messages)
                                                .build())) {
                                    for (MultimodalChatChunk response : responses) {
                                        MultimodalChoice choice = response.firstChoice();
                                        // 判断choice与消息是否存在
                                        if (choice == null || choice.getMessage() == null) {
                                            continue;
                                        }
                                        String text = choice.getMessage().text();
                                        if (!text.isEmpty()) {
                                            System.out.print(text);
                                        }
                                    }
                                }
                            } catch (Exception e) {
                                System.err.println("An exception occurred: " + e.getMessage());
                            }
                        }
                    }
                    ```

                    ```bash curl expandable
                    # ======= 重要提示 =======
                    # 新加坡和北京地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                    # 以下为北京地域url，若使用新加坡地域的模型，需将url替换为：https://{WorkspaceId}.ap-southeast-1.maas.aliyuncs.com/api/v1/services/aigc/multimodal-generation/generation
                    # === 执行时请删除该注释 ===

                    curl -X POST https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1/services/aigc/multimodal-generation/generation \
                    -H "Authorization: Bearer $DASHSCOPE_API_KEY" \
                    -H 'Content-Type: application/json' \
                    -H 'X-DashScope-SSE: enable' \
                    -d '{
                        "model": "qwen3-vl-plus",
                        "input":{
                            "messages":[
                                {
                                    "role": "user",
                                    "content": [
                                        {"image": "https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20241022/emyrja/dog_and_girl.jpeg"},
                                        {"text": "图中描绘的是什么景象？"}
                                    ]
                                }
                            ]
                        },
                        "parameters": {
                            "incremental_output": true
                        }
                    }'
                    ```
                  </CodeGroup>
                </Tab>
              </Tabs>
            </Tab>

            <Tab title="图像输入">
              > 关于大模型分析图像的更多用法，请参见[图像与视频理解](/zh/model-studio/vision)。

              <CodeGroup dropdown>
                ```python Python
                import os
                import dashscope

                # 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
                client = dashscope.Client(
                    # 若没有配置环境变量，请用百炼API Key将下行替换为：api_key="sk-xxx"
                    # 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                    api_key=os.getenv('DASHSCOPE_API_KEY'),
                    workspace="{WorkspaceId}",
                    region="cn-beijing",
                )

                messages = [
                    {
                        "role": "user",
                        "content": [
                            {"image": "https://dashscope.oss-cn-beijing.aliyuncs.com/images/dog_and_girl.jpeg"},
                            {"image": "https://dashscope.oss-cn-beijing.aliyuncs.com/images/tiger.png"},
                            {"image": "https://dashscope.oss-cn-beijing.aliyuncs.com/images/rabbit.png"},
                            {"text": "这些是什么?"}
                        ]
                    }
                ]
                response = client.multimodal.chat.create(
                    # 此处以qwen3-vl-plus为例，可按需更换模型名称。模型列表：https://help.aliyun.com/zh/model-studio/getting-started/models
                    model='qwen3-vl-plus',
                    messages=messages
                    )
                print(response)
                ```

                ```java Java expandable
                import java.util.Arrays;
                import java.util.Collections;
                import java.util.List;
                import com.alibaba.dashscope.DashScopeClient;
                import com.alibaba.dashscope.types.multimodal.ContentPart;
                import com.alibaba.dashscope.types.multimodal.MultimodalChatCompletion;
                import com.alibaba.dashscope.types.multimodal.MultimodalChatCreateParams;
                import com.alibaba.dashscope.types.multimodal.MultimodalMessage;

                public class Main {
                    public static void main(String[] args) {
                        // 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
                        try (DashScopeClient client = DashScopeClient.builder()
                                // 若没有配置环境变量，请用百炼API Key将下行替换为：.apiKey("sk-xxx")
                                // 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                                .apiKey(System.getenv("DASHSCOPE_API_KEY"))
                                .workspace("{WorkspaceId}")
                                .region("cn-beijing")
                                .build()) {
                            List<MultimodalMessage> messages = Collections.singletonList(
                                    MultimodalMessage.user(Arrays.asList(
                                            ContentPart.image("https://dashscope.oss-cn-beijing.aliyuncs.com/images/dog_and_girl.jpeg"),
                                            ContentPart.image("https://dashscope.oss-cn-beijing.aliyuncs.com/images/tiger.png"),
                                            ContentPart.image("https://dashscope.oss-cn-beijing.aliyuncs.com/images/rabbit.png"),
                                            ContentPart.text("这些是什么?"))));
                            // 此处以qwen3-vl-plus为例，可按需更换模型名称。模型列表：https://help.aliyun.com/zh/model-studio/getting-started/models
                            MultimodalChatCompletion response = client.multimodal().chat().create(
                                    MultimodalChatCreateParams.builder()
                                            .model("qwen3-vl-plus")
                                            .messages(messages)
                                            .build());
                            System.out.println(response.outputText());
                        } catch (Exception e) {
                            System.err.println("An exception occurred: " + e.getMessage());
                        }
                    }
                }
                ```

                ```bash curl
                curl --location 'https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1/services/aigc/multimodal-generation/generation' \
                --header "Authorization: Bearer $DASHSCOPE_API_KEY" \
                --header 'Content-Type: application/json' \
                --data '{
                    "model": "qwen3-vl-plus",
                    "input":{
                        "messages":[
                            {
                                "role": "user",
                                "content": [
                                    {"image": "https://dashscope.oss-cn-beijing.aliyuncs.com/images/dog_and_girl.jpeg"},
                                    {"image": "https://dashscope.oss-cn-beijing.aliyuncs.com/images/tiger.png"},
                                    {"image": "https://dashscope.oss-cn-beijing.aliyuncs.com/images/rabbit.png"},
                                    {"text": "这些是什么?"}
                                ]
                            }
                        ]
                    }
                }'
                ```
              </CodeGroup>
            </Tab>

            <Tab title="视频输入">
              > 以下为传入视频帧的示例代码，关于更多用法（如传入视频文件），请参见[视觉理解](/zh/model-studio/vision#80dbf6ca8fh6s)。

              <CodeGroup dropdown>
                ```python Python
                import os
                # 需要 dashscope 2.0.1 及以上版本
                import dashscope
                from dashscope import DashScopeError

                # 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
                client = dashscope.Client(
                    # 若没有配置环境变量，请用百炼API Key将下行替换为：api_key="sk-xxx"
                    # 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                    api_key=os.getenv("DASHSCOPE_API_KEY"),
                    workspace="{WorkspaceId}",
                    region="cn-beijing",
                )

                messages = [{"role": "user",
                             "content": [
                                 {"video":["https://img.alicdn.com/imgextra/i3/O1CN01K3SgGo1eqmlUgeE9b_!!6000000003923-0-tps-3840-2160.jpg",
                                           "https://img.alicdn.com/imgextra/i4/O1CN01BjZvwg1Y23CF5qIRB_!!6000000003000-0-tps-3840-2160.jpg",
                                           "https://img.alicdn.com/imgextra/i4/O1CN01Ib0clU27vTgBdbVLQ_!!6000000007859-0-tps-3840-2160.jpg",
                                           "https://img.alicdn.com/imgextra/i1/O1CN01aygPLW1s3EXCdSN4X_!!6000000005710-0-tps-3840-2160.jpg"]},
                                 {"text": "描述这个视频的具体过程"}]}]
                try:
                    response = client.multimodal.chat.create(
                        # 此处以qwen3-vl-plus为例，可按需更换模型名称。模型列表：https://help.aliyun.com/zh/model-studio/getting-started/models
                        model='qwen3-vl-plus',
                        messages=messages
                    )
                    print(response)
                except DashScopeError as e:
                    print(f"HTTP返回码：{e.status_code}")
                    print(f"错误码：{e.code}")
                    print(f"错误信息：{e.message}")
                    print("请参考文档：https://help.aliyun.com/zh/model-studio/developer-reference/error-code")
                ```

                ```java Java expandable
                import java.util.Arrays;
                import java.util.Collections;
                import java.util.List;
                import com.alibaba.dashscope.DashScopeClient;
                import com.alibaba.dashscope.types.multimodal.ContentPart;
                import com.alibaba.dashscope.types.multimodal.MultimodalChatCompletion;
                import com.alibaba.dashscope.types.multimodal.MultimodalChatCreateParams;
                import com.alibaba.dashscope.types.multimodal.MultimodalMessage;

                public class Main {
                    public static void main(String[] args) {
                        // 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
                        try (DashScopeClient client = DashScopeClient.builder()
                                // 若没有配置环境变量，请用百炼API Key将下行替换为：.apiKey("sk-xxx")
                                // 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                                .apiKey(System.getenv("DASHSCOPE_API_KEY"))
                                .workspace("{WorkspaceId}")
                                .region("cn-beijing")
                                .build()) {
                            List<MultimodalMessage> messages = Collections.singletonList(
                                    MultimodalMessage.user(Arrays.asList(
                                            ContentPart.video(Arrays.asList(
                                                    "https://img.alicdn.com/imgextra/i3/O1CN01K3SgGo1eqmlUgeE9b_!!6000000003923-0-tps-3840-2160.jpg",
                                                    "https://img.alicdn.com/imgextra/i4/O1CN01BjZvwg1Y23CF5qIRB_!!6000000003000-0-tps-3840-2160.jpg",
                                                    "https://img.alicdn.com/imgextra/i4/O1CN01Ib0clU27vTgBdbVLQ_!!6000000007859-0-tps-3840-2160.jpg",
                                                    "https://img.alicdn.com/imgextra/i1/O1CN01aygPLW1s3EXCdSN4X_!!6000000005710-0-tps-3840-2160.jpg")),
                                            ContentPart.text("描述这个视频的具体过程"))));
                            // 此处以qwen3-vl-plus为例，可按需更换模型名称。模型列表：https://help.aliyun.com/zh/model-studio/getting-started/models
                            MultimodalChatCompletion response = client.multimodal().chat().create(
                                    MultimodalChatCreateParams.builder()
                                            .model("qwen3-vl-plus")
                                            .messages(messages)
                                            .build());
                            System.out.println(response.outputText());
                        } catch (Exception e) {
                            System.err.println("An exception occurred: " + e.getMessage());
                        }
                    }
                }
                ```

                ```bash curl expandable
                curl -X POST https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1/services/aigc/multimodal-generation/generation \
                -H "Authorization: Bearer $DASHSCOPE_API_KEY" \
                -H 'Content-Type: application/json' \
                -d '{
                  "model": "qwen3-vl-plus",
                  "input": {
                    "messages": [
                      {
                        "role": "user",
                        "content": [
                          {
                            "video": [
                              "https://img.alicdn.com/imgextra/i3/O1CN01K3SgGo1eqmlUgeE9b_!!6000000003923-0-tps-3840-2160.jpg",
                              "https://img.alicdn.com/imgextra/i4/O1CN01BjZvwg1Y23CF5qIRB_!!6000000003000-0-tps-3840-2160.jpg",
                              "https://img.alicdn.com/imgextra/i4/O1CN01Ib0clU27vTgBdbVLQ_!!6000000007859-0-tps-3840-2160.jpg",
                              "https://img.alicdn.com/imgextra/i1/O1CN01aygPLW1s3EXCdSN4X_!!6000000005710-0-tps-3840-2160.jpg"
                            ]
                          },
                          {
                            "text": "描述这个视频的具体过程"
                          }
                        ]
                      }
                    ]
                  }
                }'
                ```
              </CodeGroup>
            </Tab>

            <Tab title="联网搜索">
              <CodeGroup dropdown>
                ```python Python
                import os
                import dashscope

                # 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
                client = dashscope.Client(
                    # 若没有配置环境变量，请用百炼API Key将下行替换为：api_key="sk-xxx"
                    # 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                    api_key=os.getenv('DASHSCOPE_API_KEY'),
                    workspace="{WorkspaceId}",
                    region="cn-beijing",
                )

                messages = [
                    {'role': 'system', 'content': [{'text': 'You are a helpful assistant.'}]},
                    {'role': 'user', 'content': [{'text': '杭州明天天气是什么？'}]}
                    ]
                response = client.multimodal.chat.create(
                    # 此处以qwen4-max为例，可按需更换模型名称。模型列表：https://help.aliyun.com/zh/model-studio/getting-started/models
                    model="qwen4-max",
                    messages=messages,
                    enable_search=True,
                    )
                print(response)
                ```

                ```java Java expandable
                // 建议dashscope SDK的版本 >= 3.0.0
                import java.util.Arrays;
                import java.util.Collections;
                import java.util.List;
                import com.alibaba.dashscope.DashScopeClient;
                import com.alibaba.dashscope.types.multimodal.ContentPart;
                import com.alibaba.dashscope.types.multimodal.MultimodalChatCompletion;
                import com.alibaba.dashscope.types.multimodal.MultimodalChatCreateParams;
                import com.alibaba.dashscope.types.multimodal.MultimodalMessage;

                public class Main {
                    public static void main(String[] args) {
                        // 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
                        try (DashScopeClient client = DashScopeClient.builder()
                                // 若没有配置环境变量，请用百炼API Key将下行替换为：.apiKey("sk-xxx")
                                // 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                                .apiKey(System.getenv("DASHSCOPE_API_KEY"))
                                .workspace("{WorkspaceId}")
                                .region("cn-beijing")
                                .build()) {
                            List<MultimodalMessage> messages = Arrays.asList(
                                    MultimodalMessage.system(Collections.singletonList(ContentPart.text("You are a helpful assistant."))),
                                    MultimodalMessage.user(Collections.singletonList(ContentPart.text("杭州明天天气是什么？"))));
                            // 此处以qwen4-max为例，可按需更换模型名称。模型列表：https://help.aliyun.com/zh/model-studio/getting-started/models
                            MultimodalChatCompletion response = client.multimodal().chat().create(
                                    MultimodalChatCreateParams.builder()
                                            .model("qwen4-max")
                                            .messages(messages)
                                            .enableSearch(true)
                                            .build());
                            System.out.println(response.outputText());
                        } catch (Exception e) {
                            // 使用日志框架记录异常信息
                            System.err.println("An error occurred while calling the generation service: " + e.getMessage());
                        }
                    }
                }
                ```

                ```bash curl
                curl -X POST https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1/services/aigc/multimodal-generation/generation \
                -H "Authorization: Bearer $DASHSCOPE_API_KEY" \
                -H "Content-Type: application/json" \
                -d '{
                    "model": "qwen4-max",
                    "input":{
                        "messages":[
                            {
                                "role": "system",
                                "content": [{"text": "You are a helpful assistant."}]
                            },
                            {
                                "role": "user",
                                "content": [{"text": "杭州明天天气是什么？"}]
                            }
                        ]
                    },
                    "parameters": {
                        "enable_search": true,
                        "result_format": "message"
                    }
                }'
                ```
              </CodeGroup>
            </Tab>

            <Tab title="工具调用">
              > 完整的Function Calling 流程代码请参见[Function Calling](/zh/model-studio/qwen-function-calling)。

              <CodeGroup dropdown>
                ```python Python expandable
                import os
                import dashscope

                # 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
                client = dashscope.Client(
                    # 若没有配置环境变量，请用百炼API Key将下行替换为：api_key="sk-xxx"
                    # 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                    api_key=os.getenv('DASHSCOPE_API_KEY'),
                    workspace="{WorkspaceId}",
                    region="cn-beijing",
                )

                tools = [
                    {
                        "type": "function",
                        "function": {
                            "name": "get_current_time",
                            "description": "当你想知道现在的时间时非常有用。",
                            "parameters": {}
                        }
                    },
                    {
                        "type": "function",
                        "function": {
                            "name": "get_current_weather",
                            "description": "当你想查询指定城市的天气时非常有用。",
                            "parameters": {
                                "type": "object",
                                "properties": {
                                    "location": {
                                        "type": "string",
                                        "description": "城市或县区，比如北京市、杭州市、余杭区等。"
                                    }
                                }
                            },
                            "required": [
                                "location"
                            ]
                        }
                    }
                ]
                messages = [
                    {"role": "system", "content": [{"text": "You are a helpful assistant. When asked a question, use tools wherever possible."}]},
                    {"role": "user", "content": [{"text": "杭州天气怎么样"}]},
                ]
                response = client.multimodal.chat.create(
                    # 此处以qwen4-max为例，可按需更换模型名称。模型列表：https://help.aliyun.com/zh/model-studio/getting-started/models
                    model='qwen4-max',
                    messages=messages,
                    tools=tools,
                )
                print(response)
                ```

                ```java Java expandable
                import java.util.Arrays;
                import java.util.Collections;
                import java.util.List;
                import java.util.Map;
                import com.alibaba.dashscope.DashScopeClient;
                import com.alibaba.dashscope.types.multimodal.ContentPart;
                import com.alibaba.dashscope.types.multimodal.MultimodalChatCompletion;
                import com.alibaba.dashscope.types.multimodal.MultimodalChatCreateParams;
                import com.alibaba.dashscope.types.multimodal.MultimodalMessage;
                import com.fasterxml.jackson.core.type.TypeReference;
                import com.fasterxml.jackson.databind.ObjectMapper;

                public class Main {
                    public static void main(String[] args) throws Exception {
                        // 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
                        try (DashScopeClient client = DashScopeClient.builder()
                                // 若没有配置环境变量，请用百炼API Key将下行替换为：.apiKey("sk-xxx")
                                // 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                                .apiKey(System.getenv("DASHSCOPE_API_KEY"))
                                .workspace("{WorkspaceId}")
                                .region("cn-beijing")
                                .build()) {
                            List<MultimodalMessage> messages = Arrays.asList(
                                    MultimodalMessage.system(Collections.singletonList(
                                            ContentPart.text("You are a helpful assistant. When asked a question, use tools wherever possible."))),
                                    MultimodalMessage.user(Collections.singletonList(ContentPart.text("杭州天气"))));
                            // 工具定义与 curl/Python 示例中的 JSON 一致，此处用 Jackson 解析为 List<Map> 后传入。
                            String toolsJson = "["
                                    + "{\"type\":\"function\",\"function\":{"
                                    + "\"name\":\"get_current_time\","
                                    + "\"description\":\"当你想知道现在的时间时非常有用。\","
                                    + "\"parameters\":{}}},"
                                    + "{\"type\":\"function\",\"function\":{"
                                    + "\"name\":\"get_current_weather\","
                                    + "\"description\":\"当你想查询指定城市的天气时非常有用。\","
                                    + "\"parameters\":{\"type\":\"object\",\"properties\":{"
                                    + "\"location\":{\"type\":\"string\",\"description\":\"城市或县区，比如北京市、杭州市、余杭区等。\"}},"
                                    + "\"required\":[\"location\"]}}}"
                                    + "]";
                            List<Map<String, Object>> tools = new ObjectMapper().readValue(
                                    toolsJson, new TypeReference<List<Map<String, Object>>>() {});
                            // 此处以qwen4-max为例，可按需更换模型名称。模型列表：https://help.aliyun.com/zh/model-studio/getting-started/models
                            MultimodalChatCompletion response = client.multimodal().chat().create(
                                    MultimodalChatCreateParams.builder()
                                            .model("qwen4-max")
                                            .messages(messages)
                                            .tools(tools)
                                            .build());
                            System.out.println(response.outputText());
                        }
                    }
                }
                ```

                ```bash curl expandable
                curl --location "https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1/services/aigc/multimodal-generation/generation" \
                --header "Authorization: Bearer $DASHSCOPE_API_KEY" \
                --header "Content-Type: application/json" \
                --data '{
                    "model": "qwen4-max",
                    "input": {
                        "messages": [{
                            "role": "system",
                            "content": [{"text": "You are a helpful assistant. When asked a question, use tools wherever possible."}]
                        }, {
                            "role": "user",
                            "content": [{"text": "杭州天气怎么样"}]
                        }]
                    },
                    "parameters": {
                        "result_format": "message",
                        "tools": [{
                            "type": "function",
                            "function": {
                                "name": "get_current_time",
                                "description": "当你想知道现在的时间时非常有用。",
                                "parameters": {}
                            }
                        },{
                            "type": "function",
                            "function": {
                                "name": "get_current_weather",
                                "description": "当你想查询指定城市的天气时非常有用。",
                                "parameters": {
                                    "type": "object",
                                    "properties": {
                                        "location": {
                                            "type": "string",
                                            "description": "城市或县区，比如北京市、杭州市、余杭区等。"
                                        }
                                    }
                                },
                                "required": ["location"]
                            }
                        }]
                    }
                }'
                ```
              </CodeGroup>
            </Tab>

            <Tab title="异步调用">
              ```python
              # 需要 dashscope 2.0.1 及以上版本
              import asyncio
              import platform
              import os
              import dashscope

              # 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
              aclient = dashscope.AsyncClient(
                  # 若没有配置环境变量，请用百炼API Key将下行替换为：api_key="sk-xxx"
                  # 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                  api_key=os.getenv('DASHSCOPE_API_KEY'),
                  workspace="{WorkspaceId}",
                  region="cn-beijing",
              )

              async def main():
                  response = await aclient.multimodal.chat.create(
                      # 此处以qwen4-max为例，可按需更换模型名称。模型列表：https://help.aliyun.com/zh/model-studio/getting-started/models
                      model="qwen4-max",
                      messages=[{"role": "user", "content": [{"text": "你是谁"}]}],
                  )
                  print(response)

              if platform.system() == "Windows":
                  asyncio.set_event_loop_policy(asyncio.WindowsSelectorEventLoopPolicy())
              asyncio.run(main())
              ```
            </Tab>

            <Tab title="文档理解">
              <Tabs>
                <Tab title="Python">
                  ```python
                  import os
                  import dashscope

                  # 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
                  client = dashscope.Client(
                      # 若没有配置环境变量，请用百炼API Key将下行替换为：api_key="sk-xxx"
                      # 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                      api_key=os.getenv('DASHSCOPE_API_KEY'),
                      workspace="{WorkspaceId}",
                      region="cn-beijing",
                  )

                  messages = [
                          {'role': 'system', 'content': 'You are a helpful assistant.'},
                          # 请将 '{FILE_ID}'替换为您实际对话场景所使用的 fileid
                          {'role':'system','content':'fileid://{FILE_ID}'},
                          {'role': 'user', 'content': '这篇文章讲了什么'}]
                  response = client.chat.completions.create(
                      model="qwen-long",
                      messages=messages,
                  )
                  print(response)
                  ```
                </Tab>

                <Tab title="Java">
                  ```java expandable
                  import java.util.Arrays;
                  import java.util.List;
                  import com.alibaba.dashscope.DashScopeClient;
                  import com.alibaba.dashscope.types.completions.ChatCompletion;
                  import com.alibaba.dashscope.types.completions.ChatCompletionCreateParams;
                  import com.alibaba.dashscope.types.messages.Message;

                  public class Main {
                      public static void main(String[] args) {
                          // 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
                          try (DashScopeClient client = DashScopeClient.builder()
                                  // 若没有配置环境变量，请用百炼API Key将下行替换为：.apiKey("sk-xxx")
                                  // 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                                  .apiKey(System.getenv("DASHSCOPE_API_KEY"))
                                  .workspace("{WorkspaceId}")
                                  .region("cn-beijing")
                                  .build()) {
                              List<Message> messages = Arrays.asList(
                                      Message.system("You are a helpful assistant."),
                                      // 请将 '{FILE_ID}'替换为您实际对话场景所使用的 fileid
                                      Message.system("fileid://{FILE_ID}"),
                                      Message.user("这篇文章讲了什么"));
                              ChatCompletion response = client.chat().completions().create(
                                      ChatCompletionCreateParams.builder()
                                              .model("qwen-long")
                                              .messages(messages)
                                              .build());
                              System.out.println(response.outputText());
                          } catch (Exception e) {
                              System.err.println("调用 DashScope API 出错: " + e.getMessage());
                          }
                      }
                  }
                  ```
                </Tab>

                <Tab title="curl">
                  > 请将 \{FILE\_ID}替换为您实际对话场景所使用的 file-id

                  ```bash
                  curl --location "https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1/services/aigc/text-generation/generation" \
                  --header "Authorization: Bearer $DASHSCOPE_API_KEY" \
                  --header "Content-Type: application/json" \
                  --data '{
                      "model": "qwen-long",
                      "input":{
                          "messages":[
                              {
                                  "role": "system",
                                  "content": "You are a helpful assistant."
                              },
                              {
                                  "role": "system",
                                  "content": "fileid://{FILE_ID}"
                              },
                              {
                                  "role": "user",
                                  "content": "这篇文章讲了什么？"
                              }
                          ]
                      },
                      "parameters": {
                          "result_format": "message"
                      }
                  }'
                  ```
                </Tab>
              </Tabs>
            </Tab>

            <Tab title="PPT生成">
              > PPT生成功能仅`qwen-doc-turbo`模型支持。详细用法请参见[生成PPT](/zh/model-studio/data-mining-qwen-doc#f6a7b8c9d0pp1)。

              <CodeGroup dropdown>
                ```python Python
                import os
                import dashscope
                from dashscope import DashScopeError

                # 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
                client = dashscope.Client(
                    # 若没有配置环境变量，请用百炼API Key将下行替换为：api_key="sk-xxx"
                    # 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                    api_key=os.getenv('DASHSCOPE_API_KEY'),
                    workspace="{WorkspaceId}",
                    region="cn-beijing",
                )

                try:
                    response = client.chat.completions.create(
                        model='qwen-doc-turbo',
                        messages=[
                            {"role": "system", "content": "you are a helpful assistant."},
                            {"role": "system", "content": "您的文档内容"},
                            {"role": "user", "content": "生成一个10到20页的ppt"}
                        ],
                        parameters={"skill": [{"type": "ppt", "mode": "general", "template_id": "news_01"}]}
                    )
                    print(response.choices[0].message.content)
                except DashScopeError as e:
                    print(f"HTTP返回码：{e.status_code}")
                    print(f"错误码：{e.code}")
                    print(f"错误信息：{e.message}")
                    print("请参考文档：https://help.aliyun.com/zh/model-studio/developer-reference/error-code")
                ```

                ```bash curl expandable
                curl --location 'https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1/services/aigc/text-generation/generation' \
                --header 'Content-Type: application/json' \
                --header 'Authorization: Bearer $DASHSCOPE_API_KEY' \
                --header 'X-DashScope-SSE: enable' \
                --data '{
                    "model": "qwen-doc-turbo",
                    "input": {
                        "messages": [
                            {
                                "role": "system",
                                "content": "you are a helpful assistant."
                            },
                            {
                                "role": "system",
                                "content": "您的文档内容"
                            },
                            {
                                "role": "user",
                                "content": "生成一个10到20页的ppt"
                            }
                        ]
                    },
                    "parameters": {
                        "skill": [
                            {
                                "type": "ppt",
                                "mode": "general",
                                "template_id": "news_01"
                            }
                        ]
                    }
                }'
                ```
              </CodeGroup>
            </Tab>

            <Tab title="深度思考">
              > 相关文档：[深度思考](/zh/model-studio/deep-thinking)。

              <CodeGroup dropdown>
                ```python Python
                import os
                import dashscope

                # 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
                client = dashscope.Client(
                    # 若没有配置环境变量，请用百炼API Key将下行替换为：api_key="sk-xxx"
                    # 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                    api_key=os.getenv('DASHSCOPE_API_KEY'),
                    workspace="{WorkspaceId}",
                    region="cn-beijing",
                )

                messages = [
                    {'role': 'user', 'content': '杭州有哪些好玩的地方？'}
                ]
                response = client.chat.completions.create(
                    # 思考类模型默认开启思考；qwen-plus等非思考类模型可通过enable_thinking开启
                    # 此处以qwen-plus为例，可按需更换为其它模型
                    model="qwen-plus",
                    messages=messages,
                    enable_thinking=True,
                )
                # 思考内容
                print(response.choices[0].message.reasoning_content)
                # 最终回答
                print(response.choices[0].message.content)
                ```

                ```java Java expandable
                import java.util.Collections;
                import com.alibaba.dashscope.DashScopeClient;
                import com.alibaba.dashscope.errors.DashScopeException;
                import com.alibaba.dashscope.types.completions.ChatCompletion;
                import com.alibaba.dashscope.types.completions.ChatCompletionCreateParams;
                import com.alibaba.dashscope.types.messages.Message;

                public class Main {
                    public static void main(String[] args) {
                        // 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
                        try (DashScopeClient client = DashScopeClient.builder()
                                // 若没有配置环境变量，请用百炼API Key将下行替换为：.apiKey("sk-xxx")
                                // 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                                .apiKey(System.getenv("DASHSCOPE_API_KEY"))
                                .workspace("{WorkspaceId}")
                                .region("cn-beijing")
                                .build()) {
                            // 思考类模型默认开启思考；qwen-plus等非思考类模型可通过enableThinking开启
                            ChatCompletion response = client.chat().completions().create(
                                    ChatCompletionCreateParams.builder()
                                            .model("qwen-plus")
                                            .messages(Collections.singletonList(Message.user("杭州有哪些好玩的地方？")))
                                            .enableThinking(true)
                                            .build());
                            // 思考内容
                            System.out.println(response.getChoices().get(0).getMessage().getReasoningContent());
                            // 最终回答
                            System.out.println(response.getChoices().get(0).getMessage().getContent());
                        } catch (DashScopeException e) {
                            // SDK 3.x 调用失败抛出 DashScopeException，自带错误码、HTTP 状态码与请求 ID，便于排障
                            System.err.println("调用失败: code=" + e.getCode()
                                    + ", HTTP状态码=" + e.getStatusCode()
                                    + ", 请求ID=" + e.getRequestId());
                        }
                    }
                }
                ```

                ```bash curl
                curl --location "https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1/services/aigc/text-generation/generation" \
                --header "Authorization: Bearer $DASHSCOPE_API_KEY" \
                --header "Content-Type: application/json" \
                --data '{
                    "model": "qwen-plus",
                    "input":{
                        "messages":[
                            {
                                "role": "user",
                                "content": "杭州有哪些好玩的地方？"
                            }
                        ]
                    },
                    "parameters": {
                        "enable_thinking": true,
                        "result_format": "message"
                    }
                }'
                ```
              </CodeGroup>
            </Tab>

            <Tab title="结构化输出">
              > 相关文档：[结构化输出](/zh/model-studio/qwen-structured-output)。

              <CodeGroup dropdown>
                ```python Python
                import os
                import json
                import dashscope

                # 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
                client = dashscope.Client(
                    # 若没有配置环境变量，请用百炼API Key将下行替换为：api_key="sk-xxx"
                    # 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                    api_key=os.getenv('DASHSCOPE_API_KEY'),
                    workspace="{WorkspaceId}",
                    region="cn-beijing",
                )

                messages = [
                    {'role': 'user', 'content': '请提取这句话中的人物与地点：张三在北京大学读书。输出JSON，包含name与location两个字段。'}
                ]
                response = client.chat.completions.create(
                    # 此处以qwen-plus为例，可按需更换为其它支持结构化输出的模型
                    model="qwen-plus",
                    messages=messages,
                    response_format={"type": "json_object"},
                )
                data = json.loads(response.choices[0].message.content)
                print(data)
                ```

                ```java Java expandable
                import java.util.Collections;
                import com.alibaba.dashscope.DashScopeClient;
                import com.alibaba.dashscope.types.completions.ChatCompletion;
                import com.alibaba.dashscope.types.completions.ChatCompletionCreateParams;
                import com.alibaba.dashscope.types.messages.Message;

                public class Main {
                    public static void main(String[] args) {
                        // 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
                        try (DashScopeClient client = DashScopeClient.builder()
                                // 若没有配置环境变量，请用百炼API Key将下行替换为：.apiKey("sk-xxx")
                                // 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                                .apiKey(System.getenv("DASHSCOPE_API_KEY"))
                                .workspace("{WorkspaceId}")
                                .region("cn-beijing")
                                .build()) {
                            ChatCompletion response = client.chat().completions().create(
                                    ChatCompletionCreateParams.builder()
                                            .model("qwen-plus")
                                            .messages(Collections.singletonList(
                                                    Message.user("请提取这句话中的人物与地点：张三在北京大学读书。输出JSON，包含name与location两个字段。")))
                                            .responseFormat(Collections.singletonMap("type", "json_object"))
                                            .build());
                            System.out.println(response.outputText());
                        } catch (Exception e) {
                            System.err.println("An exception occurred: " + e.getMessage());
                        }
                    }
                }
                ```

                ```bash curl
                curl --location "https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1/services/aigc/text-generation/generation" \
                --header "Authorization: Bearer $DASHSCOPE_API_KEY" \
                --header "Content-Type: application/json" \
                --data '{
                    "model": "qwen-plus",
                    "input":{
                        "messages":[
                            {
                                "role": "user",
                                "content": "请提取这句话中的人物与地点：张三在北京大学读书。输出JSON，包含name与location两个字段。"
                            }
                        ]
                    },
                    "parameters": {
                        "result_format": "message",
                        "response_format": {"type": "json_object"}
                    }
                }'
                ```
              </CodeGroup>
            </Tab>

            <Tab title="显式缓存">
              > 相关文档：[显式缓存](/zh/model-studio/context-cache#825f201c5fy6o)。

              <CodeGroup dropdown>
                ```python Python
                import os
                import dashscope

                # 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
                client = dashscope.Client(
                    # 若没有配置环境变量，请用百炼API Key将下行替换为：api_key="sk-xxx"
                    # 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                    api_key=os.getenv('DASHSCOPE_API_KEY'),
                    workspace="{WorkspaceId}",
                    region="cn-beijing",
                )

                long_text = "这里是一段超过1024 Token的长文本，例如产品说明文档或知识库内容……"
                messages = [
                    {
                        "role": "system",
                        # 在需要缓存的 content 块上加入 cache_control 标记，系统将自动创建并复用缓存
                        "content": [{"type": "text", "text": long_text, "cache_control": {"type": "ephemeral"}}],
                    },
                    {"role": "user", "content": "这段文档的要点是什么？"},
                ]
                response = client.multimodal.chat.create(
                    # 此处以qwen4-max为例，支持的模型列表参见显式缓存文档
                    model="qwen4-max",
                    messages=messages,
                )
                print(response.output_text)
                ```

                ```java Java expandable
                import java.util.Arrays;
                import java.util.Collections;
                import java.util.HashMap;
                import java.util.List;
                import java.util.Map;
                import com.alibaba.dashscope.DashScopeClient;
                import com.alibaba.dashscope.types.multimodal.ContentPart;
                import com.alibaba.dashscope.types.multimodal.MultimodalChatCompletion;
                import com.alibaba.dashscope.types.multimodal.MultimodalChatCreateParams;
                import com.alibaba.dashscope.types.multimodal.MultimodalMessage;

                public class Main {
                    public static void main(String[] args) {
                        // 以下为华北2（北京）地域的配置，调用时请将{WorkspaceId}替换为真实的业务空间ID，各地域的region取值不同。
                        try (DashScopeClient client = DashScopeClient.builder()
                                // 若没有配置环境变量，请用百炼API Key将下行替换为：.apiKey("sk-xxx")
                                // 各地域的API Key不同。获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key
                                .apiKey(System.getenv("DASHSCOPE_API_KEY"))
                                .workspace("{WorkspaceId}")
                                .region("cn-beijing")
                                .build()) {
                            // 在需要缓存的 content 块上加入 cache_control 标记
                            Map<String, Object> cachedPart = new HashMap<>();
                            cachedPart.put("type", "text");
                            cachedPart.put("text", "这里是一段超过1024 Token的长文本，例如产品说明文档或知识库内容……");
                            cachedPart.put("cache_control", Collections.singletonMap("type", "ephemeral"));
                            List<MultimodalMessage> messages = Arrays.asList(
                                    MultimodalMessage.system(Collections.singletonList(ContentPart.fromMap(cachedPart))),
                                    MultimodalMessage.user(Collections.singletonList(
                                            ContentPart.text("这段文档的要点是什么？"))));
                            MultimodalChatCompletion response = client.multimodal().chat().create(
                                    MultimodalChatCreateParams.builder()
                                            .model("qwen4-max")
                                            .messages(messages)
                                            .build());
                            System.out.println(response.outputText());
                        } catch (Exception e) {
                            System.err.println("An exception occurred: " + e.getMessage());
                        }
                    }
                }
                ```

                ```bash curl
                curl --location "https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1/services/aigc/multimodal-generation/generation" \
                --header "Authorization: Bearer $DASHSCOPE_API_KEY" \
                --header "Content-Type: application/json" \
                --data '{
                    "model": "qwen4-max",
                    "input":{
                        "messages":[
                            {
                                "role": "system",
                                "content": [{
                                    "type": "text",
                                    "text": "这里是一段超过1024 Token的长文本，例如产品说明文档或知识库内容……",
                                    "cache_control": {"type": "ephemeral"}
                                }]
                            },
                            {
                                "role": "user",
                                "content": "这段文档的要点是什么？"
                            }
                        ]
                    },
                    "parameters": {
                        "result_format": "message"
                    }
                }'
                ```
              </CodeGroup>
            </Tab>
          </Tabs>
        </div>
      </td>
    </tr>
  </tbody>
</table>

<table className="text-api-table" bordertype="no-border" style={{     display: "table", tableLayout: "fixed", width: "100%", overflowWrap: "anywhere"     }}>
  <colgroup>
    <col style={{ width: "50%" }} />

    <col style={{ width: "50%" }} />
  </colgroup>

  <tbody>
    <tr>
      <td style={{  verticalAlign: "top"  }}>
        ## chat响应对象（流式与非流式输出格式一致） <span id="0e1c44902ea1e" />

        <strong>request\_id</strong>`string`

        本次调用的唯一标识符。

        > Java SDK返回参数为<strong>requestId。</strong>

        <strong>code</strong>`string`

        错误码，调用失败时返回。

        > Python SDK 2.0 调用失败时不返回信封字段，而是抛出 DashScopeError（e.code/e.status\_code/e.message/e.request\_id）。

        <strong>output</strong>`object`

        调用结果信息。

        <Accordion title="属性">
          <strong>text</strong>`string`

          模型生成的回复。当设置输入参数<strong>result\_format</strong>为<strong>text</strong>时将回复内容返回到该字段。

          <strong>finish\_reason</strong>`string`

          当设置输入参数<strong>result\_format</strong>为<strong>text</strong>时该参数不为空。

          有四种情况：

          - 正在生成时为null；
          - 因模型输出自然结束，或触发输入参数中的stop条件而结束时为stop；
          - 因生成长度过长而结束为length；
          - 因发生工具调用为tool\_calls。

          <strong>choices</strong>`array`

          模型的输出信息。当result\_format为message时返回choices参数。

          <Accordion title="属性">
            <strong>finish\_reason</strong>`string`

            有四种情况：

            - 正在生成时为null；
            - 因模型输出自然结束，或触发输入参数中的stop条件而结束时为stop；
            - 因生成长度过长而结束为length；
            - 因发生工具调用为tool\_calls。

            <strong>message</strong>`object`

            模型输出的消息对象。

            <Accordion title="属性">
              <strong>role</strong>`string`

              输出消息的角色，固定为assistant。

              <strong>content</strong>`string或array`

              输出消息的内容。当使用qwen-vl或qwen-audio系列模型时为`array`，其余情况为`string`。

              > 如果发起Function Calling，则该值为空。

              <Accordion title="属性">
                <strong>text</strong>`string`

                当使用qwen-vl或qwen-audio系列模型时，输出消息的内容。

                <strong>image\_hw</strong>`array`

                当Qwen-VL系列模型启用 vl\_enable\_image\_hw\_output 参数时，有两种情况：

                - 图像输入：返回图像的高度和高度（数值单位：像素）
                - 视频输入：返回空数组
              </Accordion>

              <strong>encrypted\_content</strong> `string`

              加密的完整思维链，用于多轮对话中恢复历史思考。

              `qwen4-max` 在 `thinking_display="summarized"` 时返回。 [思维链摘要与加密](/zh/model-studio/cot-summary#multi-turn)

              <strong>reasoning\_content</strong> `string`

              模型的深度思考内容。

              <strong>reasoning\_signature</strong> `string`（可选）

              思考内容的签名，与 `reasoning_content` 配套返回。多轮对话中回传历史思考内容时建议将该签名一并原样回传。

              <strong>tool\_calls</strong>`array`

              若模型需要调用工具，则会生成tool\_calls参数。

              <Accordion title="属性">
                <strong>function</strong>`object`

                调用工具的名称，以及输入参数。

                <Accordion title="属性">
                  <strong>name</strong>`string`

                  调用工具的名称

                  <strong>arguments</strong>`string`

                  需要输入到工具中的参数，为JSON字符串。

                  > 由于大模型响应有一定随机性，输出的JSON字符串并不总满足于您的函数，建议您在将参数输入函数前进行参数的有效性校验。
                </Accordion>

                <strong>index</strong> `integer`

                当前<strong>tool\_calls</strong>对象在tool\_calls数组中的索引。

                <strong>id</strong> `string`

                本次工具响应的ID。

                <strong>type</strong> `string`

                工具类型，固定为`function`。
              </Accordion>
            </Accordion>

            <strong>logprobs</strong>`object`

            当前 choices 对象的概率信息。

            <Accordion title="属性">
              <strong>content</strong> `array`

              包含已返回的 Token 及其对数概率。qwen3.8-flash 在非流式思考模式下可能缺少正文开头的 Token 概率。

              <Accordion title="属性">
                <strong>token</strong> `string`

                当前 Token。

                <strong>bytes</strong> `array`

                当前 Token 的 UTF‑8 原始字节列表，用于精确还原输出内容，在处理表情符号、中文字符时有帮助。

                <strong>logprob</strong> `float`

                当前 Token 的对数概率。返回值为 null 表示概率值极低。

                <strong>top\_logprobs</strong> `array`

                当前 Token 位置最可能的若干个 Token 及其对数概率，元素个数与入参的`top_logprobs`保持一致。

                <Accordion title="属性">
                  <strong>token</strong> `string`

                  当前 Token。

                  <strong>bytes</strong> `array`

                  当前 Token 的 UTF‑8 原始字节列表，用于精确还原输出内容，在处理表情符号、中文字符时有帮助。

                  <strong>logprob</strong> `float`

                  当前 Token 的对数概率。返回值为 null 表示概率值极低。
                </Accordion>
              </Accordion>
            </Accordion>
          </Accordion>

          <strong>search\_info</strong>`object`

          联网搜索到的信息，在设置`search_options`参数后会返回该参数。

          <Accordion title="属性">
            <strong>search\_results</strong>`array`

            联网搜索到的结果。

            <Accordion title="属性">
              <strong>site\_name</strong>`string`

              搜索结果来源的网站名称。

              <strong>icon</strong>`string`

              来源网站的图标URL，如果没有图标则为空字符串。

              <strong>index</strong>`integer`

              搜索结果的序号，表示该搜索结果在`search_results`中的索引。

              <strong>title</strong>`string`

              搜索结果的标题。

              <strong>url</strong>`string`

              搜索结果的链接地址。
            </Accordion>

            <strong>extra\_tool\_info</strong>`array`

            开启`enable_search_extension`参数后返回的领域增强信息。

            <Accordion title="属性">
              <strong>result</strong>`string`

              领域增强工具输出信息。

              <strong>tool</strong>`string`

              领域增强使用的工具。
            </Accordion>
          </Accordion>

          <strong>audio</strong>`object`（可选）

          Qwen-Omni 系列模型输出的音频数据。仅在请求 `modalities` 包含 `audio` 时返回。

          <Accordion title="属性">
            <strong>data</strong>`string`

            音频数据，Base64 编码。

            <strong>id</strong>`string`（可选）

            音频数据的标识。

            <strong>url</strong>`string`（可选）

            音频数据的下载地址。

            <strong>expires\_at</strong>`integer`（可选）

            音频数据的有效期（Unix 时间戳，秒）。
          </Accordion>
        </Accordion>

        <strong>usage</strong>`map`

        本次chat请求使用的Token信息。

        <Accordion title="属性">
          <strong>input\_tokens</strong> `integer`

          用户输入内容转换成Token后的长度。[补充说明](/zh/model-studio/text-generation#e710782c79xqy)

          <strong>output\_tokens</strong> `integer`

          模型输出内容转换成Token后的长度。

          <strong>input\_tokens\_details</strong> `object`（可选）

          输入内容转换成 Token 后的长度详情。

          <Accordion title="属性">
            <strong>text\_tokens</strong> `integer`（可选）

            输入的文本转换为 Token 后的长度。

            <strong>image\_tokens</strong> `integer`（可选）

            输入的图像转换为Token后的长度。

            <strong>video\_tokens</strong> `integer`（可选）

            输入的视频文件或图像列表转换为Token后的长度。
          </Accordion>

          <strong>total\_tokens</strong> `integer`

          当输入为纯文本时返回该字段，为<strong>input\_tokens</strong>与<strong>output\_tokens</strong>之和<strong>。</strong>

          <strong>image\_tokens</strong> `integer`

          输入内容包含`image`时返回该字段。为用户输入图片内容转换成Token后的长度。

          <strong>video\_tokens</strong> `integer`

          输入内容包含`video`时返回该字段。为用户输入视频内容转换成Token后的长度。

          <strong>audio\_tokens</strong> `integer`

          输入内容包含`audio`时返回该字段。为用户输入音频内容转换成Token后的长度。

          <strong>output\_tokens\_details</strong> `object`（可选）

          输出内容转换成 Token 后的长度详情。部分模型返回该字段。

          <Accordion title="属性">
            <strong>text\_tokens</strong> `integer`（可选）

            输出的文本转换为Token后的长度。

            <strong>reasoning\_tokens</strong> `integer`（可选）

            思考过程转换为Token后的长度。仅推理模型返回该字段。

            <strong>audio\_tokens</strong> `integer`（可选）

            输出的音频转换为 Token 后的长度。仅音频输出模型返回该字段。
          </Accordion>

          <strong>plugins</strong> `object`（可选）

          插件调用信息。仅开启联网搜索（`enable_search=true`）时返回。

          <Accordion title="属性">
            <strong>search</strong> `object`

            联网搜索信息。

            <Accordion title="属性">
              <strong>count</strong> `integer`

              本次请求中联网搜索的调用次数。

              <strong>strategy</strong> `string`

              本次请求使用的搜索策略。
            </Accordion>
          </Accordion>

          <strong>image\_count</strong> `integer`（可选）

          多模态请求中处理的图像张数。

          <strong>width</strong> `integer`（可选）

          多模态请求中图像缩放处理后的宽度。

          <strong>height</strong> `integer`（可选）

          多模态请求中图像缩放处理后的高度。

          <strong>seconds</strong> `number`（可选）

          多模态请求中输入视频的时长（秒）。

          <strong>characters</strong> `integer`（可选）

          语音合成相关场景按字符计费的数量。

          <strong>prompt\_tokens\_details</strong> `object`

          输入 Token 的细粒度分类。

          <Accordion title="属性">
            <strong>cached\_tokens</strong> `integer`

            命中 Cache 的 Token 数。Context Cache 详情请参见[上下文缓存](/zh/model-studio/context-cache)。

            <strong>cache\_creation</strong> `object`

            [显式缓存](/zh/model-studio/context-cache#825f201c5fy6o)创建信息。

            <Accordion title="属性">
              <strong>ephemeral\_5m\_input\_tokens</strong> `integer`

              用于创建5分钟有效期显式缓存的 Token 长度。

              <strong>ephemeral\_1h\_input\_tokens</strong> `integer`

              用于创建1小时有效期显式缓存的 Token 长度（对应 `cache_control.ttl` 设为 `1h` 的请求）。
            </Accordion>

            <strong>cache\_creation\_input\_tokens</strong> `integer`

            用于创建显式缓存的 Token 长度。

            <strong>cache\_type</strong> `string`

            使用[显式缓存](/zh/model-studio/context-cache#825f201c5fy6o)时，参数值为`ephemeral`，否则该参数不存在。
          </Accordion>
        </Accordion>
      </td>

      <td style={{  verticalAlign: "top"  }}>
        <div className="text-api-example stick-top">
          ```json
          {
            "request_id": "902fee3b-f7f0-9a8c-96a1-6b4ea25af114",
            "output": {
              "text": null,
              "finish_reason": null,
              "choices": [
                {
                  "finish_reason": "stop",
                  "message": {
                    "role": "assistant",
                    "content": "我是阿里云开发的一款超大规模语言模型，我叫千问。"
                  }
                }
              ]
            },
            "usage": {
              "input_tokens": 22,
              "output_tokens": 17,
              "total_tokens": 39
            }
          }
          ```
        </div>
      </td>
    </tr>
  </tbody>
</table>

## 调用前估算 Token 数 <span id="d94a3c8b7tokes" />

调用模型前，可通过 Token 计数接口估算输入的 Token 数量，用于预估调用成本或校验上下文是否超过模型长度限制。计费相关说明参见[模型调用计费](model-pricing.md)。

<Tabs>
  <Tab title="Python">
    ```python
    token_count = client.tokenization.count(
        # 此处以qwen-plus为例，可按需更换为其它模型
        model="qwen-plus",
        messages=[{"role": "user", "content": "你是谁？"}],
    )
    print(token_count.input_tokens)
    ```
  </Tab>

  <Tab title="Java">
    ```java
    TokenCount tokenCount = client.tokenization().count(
            TokenizationCountParams.builder()
                    .model("qwen-plus")
                    .messages(Collections.singletonList(Message.user("你是谁？")))
                    .build());
    System.out.println(tokenCount.getInputTokens());
    ```
  </Tab>
</Tabs>

> 更多 SDK 配套能力（本地 tokenizer 离线分词、请求级超时与重试控制、错误诊断与本地 mock 调试、多协议切换等）的详细说明，参见 [Python SDK 文档](https://dashscope.github.io/dashscope-sdk-python/) 与 [Java SDK 文档](https://dashscope.github.io/dashscope-sdk-java/zh/)。

## 错误码 <span id="97e145aeabbwf" />

如果模型调用失败并返回报错信息，请参见[错误码](error-code.md)进行解决。Java SDK 3.x 调用失败时抛出 `DashScopeException`，可通过 `e.getCode()`（错误码）、`e.getStatusCode()`（HTTP 状态码）、`e.getRequestId()`（请求 ID）获取排障信息；Python SDK 2.0 抛出 `DashScopeError`，对应字段为 `e.code`、`e.status_code`、`e.request_id`。
