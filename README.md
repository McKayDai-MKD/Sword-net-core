# Sword (.NET Core 版)

自己写的轻量级 RPC 框架：客户端 `new Sword<接口类型>()` 拿到接口的代理，然后像调用本地方法一样调用远端服务。

A lightweight RPC framework written from scratch: the client creates a proxy for any interface with `new Sword<IService>()` and calls it like a local method. This is the .NET Core version.

## 怎么跑

需要 .NET Core SDK（项目目标框架是 netcoreapp1.1）。

```bash
cd Code
dotnet run --project Server     # 终端 1：启动服务端
dotnet run --project Client     # 终端 2：启动客户端，循环调用测试服务
```

# 客户端默认连接本机的 888 端口，地址和端口在 `Code/Client/Program.cs` 里修改
# 客户端启动后会对三个测试接口各调用 500 次并把结果打印出来，按 `Ctrl+C` 结束。

## 目录结构

| 目录 | 内容 |
|---|---|
| `Code/dotNetCoreSword/` | 框架本体：客户端代理、命令总线、服务端的连接管理、队列和管道处理 |
| `Code/IService/` | 服务接口定义（示例） |
| `Code/ServiceImpl/` | 服务实现（示例），类上标记了 `[SwordService]` |
| `Code/Server/`、`Code/Client/` | 服务端和客户端的启动程序 |
| `Code/Client/run_200.cmd` | Windows 下一次启动 200 个客户端做压力测试 |
| `Design/sword.uml` | 设计模型文件 |

## 在自己的服务里使用

1. 服务端：写好接口和实现类（示例里的实现类标了 `[SwordService]`），启动 `Server` 项目。
2. 客户端：调用 `SwordConfiguration.SetServerInfo(主机, 端口)`，然后 `using (var proxy = new Sword<接口类型>()) { proxy.Proxy.方法(参数); }`。

## 它怎么工作

```
客户端                                        服务端
new Sword<ITest>() 生成接口代理
  → 调用 proxy.Test1("x")
  → 方法名和参数打包成 Command
  → TCP 发送（长度前缀 + 二进制序列化）  →   接收连接 → 放入接收队列 → 管道线程池处理
                                              → 按方法描述找到服务实现并调用
  ←  结果序列化回传                       ←   放入发送队列 → 回写
```

代理是用 `Reflection.Emit` 动态生成的（`CommandBus/CommandBusILEmitAdapter.cs`）。服务端有接收和发送两个队列，由管道处理线程池消费；另外有一个清理线程回收断开的连接。

## 注意

- 传输用的是 `BinaryFormatter` 二进制序列化。这种格式已被 .NET 官方标记为不安全，不要在不可信网络上使用，客户端和服务端类型不一致时也会出错。
- 这是学习性质的实现，没有服务发现、超时重试和 TLS。

> **状态**：个人早期项目，已停止维护，代码原样保留，仅供参考。
> **许可证**：仓库未声明许可证（默认保留所有权利），如需使用请先联系作者。
