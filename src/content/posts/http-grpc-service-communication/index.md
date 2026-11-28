---
title: 网关、Agent 和计算器如何通过 gRPC 通信
published: 2026-11-21
description: 从一道乘法题认识 gRPC 服务之间如何传递请求、结果和进度，以及什么时候值得拆成独立服务。
tags: ['HTTP', 'HTTP/2', 'gRPC', 'Protobuf', 'SSE', 'AI Agent']
category: 架构
draft: false
---

想算 `178 × 349`，程序可以直接调用自己代码里的乘法函数。把计算器单独启动后，原来的程序就得先找到它，发一条「把 178 和 349 相乘」的**请求**，再等它回一条「结果是 62122」的**响应**。

## 先认识几个词

- **进程**是一份正在运行的程序。一台电脑可以同时运行多个进程。
- **服务和接口**。服务是一组供其他程序使用的功能。接口是双方的约定，说明能做什么、要给什么参数、会收到什么结果。比如计算器提供 `Calculate`，接收运算符和两个数，返回一次计算的结果。
- **客户端和服务端**。谁发出请求，谁就是这次调用的客户端。谁接收请求并执行，谁就是服务端。同一个程序在不同调用里可以扮演不同角色。
- **RPC 和 gRPC**。像调用函数一样，请另一个进程执行某个操作，叫远程过程调用（RPC）。gRPC 是实现这种调用的一套工具，负责通过网络发请求、收响应。两个进程可以都跑在同一台电脑上。

## 三个进程，两段 gRPC

在 Naxixi Agent 的本地示例里，**Gateway（网关）**是浏览器访问的入口。浏览器和网关按 **HTTP** 的规则发请求和回响应。网关收到请求后去调用 **Agent**，也就是负责处理用户请求、报告进度的程序。Agent 接到请求时是服务端，随后又作为客户端去调用计算器。

图里的 **JSON** 是一种文本数据格式，网关用它把任务编号等信息回给浏览器。**SSE（服务端发送事件）**适合持续更新进度。浏览器发一次请求，网关就在同一条 HTTP 响应里陆续发来「开始了」「算完了」这样的通知。

图里的 `8081`、`50051`、`50052` 是**端口号**，用来区分同一台电脑上接收请求的服务。沿实线能看到请求往哪发，沿虚线能看到结果怎么回来。

![浏览器用 HTTP 请求网关并接收 SSE 事件。网关通过 gRPC 调用 Agent，Agent 通过 gRPC 请求独立的计算器。实线表示请求，虚线表示返回。](./images/topology-handdrawn.png)

## Agent 如何请求计算器

1. **找到计算器。** Agent 按启动配置连接 `127.0.0.1:50052`。前半段地址指本机，后半段端口指向计算器进程。客户端为这个地址创建连接通道，后续调用可以复用它。
2. **按约定提出请求。** 两边提前用一份 `.proto` 文件约定接口。计算方法叫 `Calculate`，要提供运算符和两个数，结果会是计算值或计算错误。根据这份文件生成的**客户端代理（stub）**给 Agent 提供一个像本地函数一样的调用入口。
3. **把请求送过去。** Agent 交出「乘法、178、349」后，**Protobuf** 按接口里约定的字段把参数编码成一串字节。gRPC 用 **HTTP/2**（HTTP 的一个版本）发出请求，请求里包含服务名、方法名和这些字节。计算器据此找到要执行的操作，并把字节读回运算参数。
4. **沿同一次调用返回结果。** 计算器算出 `62122`，按同一份接口约定把结果编码回传。Agent 收到并读出结果。这种一条请求对应一条结果消息的方式叫**一元 RPC**。 [gRPC 核心概念](https://grpc.io/docs/what-is-grpc/core-concepts/)

一条 HTTP/2 连接可以同时承载多次调用，每次调用占用一条有自己编号的**流**。如果 Agent 同时发出两道算题，两次计算就可以共用一条连接，各自等到对应的结果。 [gRPC over HTTP/2 协议](https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md) · [RFC 9113](https://www.rfc-editor.org/rfc/rfc9113.html#section-5)

## 网关怎样接收 Agent 的进度

网关到 Agent 用的是另一条连接，传递请求的原理相同。它需要两种返回方式。

- **提交，一问一答。** 网关调用 `SubmitTurn`，Agent 回一条「已受理」，里面有这次任务的编号。网关把编号连同 HTTP `202 Accepted` 一起返回给浏览器。
- **订阅，一问多答。** 浏览器拿任务编号发起订阅。网关调用一次 `SubscribeOperation`，Agent 沿同一条 gRPC 流陆续发出「计算开始」「计算完成」等事件。这种一次请求可以接收多条响应消息的方式叫**服务端流式 RPC**。

Agent 的 gRPC 事件流到网关为止。网关收到一条就把它写成一条 SSE 事件，继续送给浏览器。 [HTML 标准：SSE](https://html.spec.whatwg.org/multipage/server-sent-events.html#server-sent-events)

## 调用失败时看哪一层

收到 HTTP `200` 后，还要看 gRPC 报告的调用状态（`grpc-status`）。比如 Agent 等计算器超过约定的 3 秒，这次调用会以超时结束。计算器收到除零请求时，可以正常回包并说明「除数为零」。前者是 **调用失败**，后者是 **调用成功，响应里报告了计算错误**。

网关还会把服务之间的调用结果转换成 HTTP 响应。比如在回复浏览器前发现 Agent 不可用，网关会回 HTTP `503`。因此排查时先确认错误发生在哪一段，再看是调用出错，还是结果本身有问题。

## 为什么这样拆，什么时候值得用

网关负责接入浏览器，Agent 负责组织任务，计算器负责运算。三部分可以各自修改和部署。比如计算器换一种算法，只要接受同样的参数并按原来的约定返回结果，Agent 的调用方式就能沿用。

- **多个程序要用同一种能力。** 网页后台和定时批处理都要转换文件时，可以共用一个转换服务。转换量增加时，资源可以单独加在这个服务上。
- **独立执行的任务需要持续回报进度。** 例如生成大报表。执行服务可以在一次订阅中依次发出「读取数据」「生成报表」「可以下载」，网关再把进度逐条转给页面。

拆成独立服务会增加网络调用，也会多出需要部署和排查的进程。像这道乘法题，如果只在一个程序里用，直接调用函数就够了。

## 附录 · gRPC 代码和本地配置

<details>
<summary>展开查看接口、Python 调用和配置对照</summary>

下面的片段来自 Naxixi Agent 的本地版本（`bb2a99e`），对应正文里 Agent 调用计算器的那段通信。Python 片段放在异步函数内，省略了导入和进程关闭逻辑。

**1. 约定接口**

```proto
service ToolExecutionService {
  rpc Calculate(CalculateRequest) returns (CalculateResponse);
}

message CalculateRequest {
  string operator = 1;
  string left_operand = 2;
  string right_operand = 3;
}
```

这段 `.proto` 约定一次请求带一个运算符和两个数。完整接口里的 `CalculateResponse` 会带计算值或计算错误。在项目根目录运行 `uv run python scripts/generate_proto.py`，可生成消息类型、客户端代理和服务端注册函数。

**2. 计算器端注册方法并监听端口**

```python
server = grpc.aio.server()
tool_execution_pb2_grpc.add_ToolExecutionServiceServicer_to_server(
    ToolExecutionServicer(delay_seconds=0), server
)
server.add_insecure_port("127.0.0.1:50052")
await server.start()
await server.wait_for_termination()
```

`ToolExecutionServicer` 是项目里实现 `Calculate` 的类。收到请求时，它读取运算参数，调用计算函数，再封装成 `CalculateResponse`。

**3. Agent 端连接并发送请求**

```python
async with grpc.aio.insecure_channel("127.0.0.1:50052") as channel:
    stub = tool_execution_pb2_grpc.ToolExecutionServiceStub(channel)
    reply = await stub.Calculate(
        tool_execution_pb2.CalculateRequest(
            operator="multiply", left_operand="178", right_operand="349"
        ),
        timeout=3,
    )
    print(reply.value)  # 62122
```

计算只等一条回复，直接用 `await`。网关订阅 Agent 的进度时，用 `async for` 逐条读取 `SubscribeOperation` 返回的事件流，再转成 SSE。

**4. 对照三方配置**

| 配在哪个进程 | 环境变量 | 默认值或本例值 |
| --- | --- | --- |
| 网关对浏览器监听 | `NAXIXI_GATEWAY_PORT` | `8081` |
| 网关连接 Agent | `NAXIXI_AGENT_GRPC_TARGET` | `127.0.0.1:50051` |
| Agent 对网关监听 | `NAXIXI_GRPC_PORT` | `50051` |
| Agent 连接计算器 | `NAXIXI_TOOL_EXECUTION_TARGET` | 默认空，本例设为 `127.0.0.1:50052` |
| 计算器对 Agent 监听 | `NAXIXI_TOOL_EXECUTION_PORT` | `50052` |

监听端口与调用方的目标地址要对应。例如，计算器改用 `50053`，Agent 就把目标改为 `127.0.0.1:50053`。网关到 Agent 的单次 RPC 默认最多等 30 秒，由 `NAXIXI_GATEWAY_RPC_TIMEOUT_SECONDS` 设置。Agent 到计算器的单次 RPC 默认最多等 3 秒，由 `NAXIXI_TOOL_TIMEOUT_SECONDS` 设置。

已有源码并准备好网页工作台、数据库、Agent 身份和模型配置时，可以在三个终端依次运行 `uv run naxixi-tools`、`uv run naxixi-grpc` 和 `uv run naxixi-gateway`。运行 Agent 命令前，在同一个 PowerShell 终端执行 `$env:NAXIXI_TOOL_EXECUTION_TARGET = "127.0.0.1:50052"`。

打开 `http://127.0.0.1:8081` 会经过网关。此时让 Agent 调用计算器，走的就是正文中的两段 gRPC 链路。打开 `http://127.0.0.1:8080` 则进入 Agent 自带的工作台。默认访问凭据分别在 `.local/gateway-token` 和 `.local/http-token`。

</details>
