# AsyncIO + ThreadPool + Uvicorn + FastAPI 

本项目演示了如何在 **FastAPI** 异步 Web 框架中，结合 **线程池（ThreadPoolExecutor）** 处理 CPU 密集型或阻塞型任务，同时保持主事件循环（event loop）的非阻塞特性。

## 核心知识点

### 1. FastAPI 异步路由

FastAPI 支持 `async def` 定义的异步路由函数。使用异步路由时，请求处理运行在 **asyncio 事件循环** 上，天然支持高并发。

```python
@app.get('/ver1')
async def ver1(request: Request):
    ...
```

> **要点**：在 `async def` 路由中，**不能直接执行阻塞操作**（如 `time.sleep()`、同步 I/O），否则会阻塞整个事件循环，导致所有请求排队等待。

### 2. ThreadPoolExecutor 线程池

通过 `concurrent.futures.ThreadPoolExecutor` 创建线程池，将阻塞任务提交到线程池中执行，避免阻塞 asyncio 事件循环。

```python
threadpool = ThreadPoolExecutor(max_workers=200)
```

- `max_workers=200`：最多同时运行 200 个线程。
- 适合处理 **I/O 密集型** 或 **需要调用同步阻塞库** 的任务。

### 3. 两种线程池 + 异步协作模式

本项目提供了两种将线程池任务结果传回异步事件循环的方式：

#### 方式一：`asyncio.Event` + `loop.call_soon_threadsafe()`（`/ver1`）

**原理**：手动控制线程与事件循环的同步。

```
请求 → 创建 asyncio.Event → 提交任务到线程池
                                  ↓
                            线程执行阻塞任务
                                  ↓
                    通过 call_soon_threadsafe 通知事件循环
                                  ↓
                          Event.set() 唤醒协程
                                  ↓
                            返回结果给客户端
```

关键代码：

```python
loop = asyncio.get_event_loop()
task = {'msg': msg, 'event': asyncio.Event(), 'result': None}

def handle_task():
    task['result'] = task['msg'].lower()
    time.sleep(2)  # 模拟阻塞
    def async_callback():
        task['event'].set()
    loop.call_soon_threadsafe(async_callback)

threadpool.submit(handle_task)
await task['event'].wait()
```

- `asyncio.Event()`：用于线程与协程之间的同步信号。
- `loop.call_soon_threadsafe(callback)`：**线程安全**地向事件循环投递一个回调，确保跨线程操作不会引发竞态条件。
- `await event.wait()`：协程挂起，让出事件循环，等待线程完成后唤醒。

#### 方式二：`loop.run_in_executor()`（`/ver2`）⭐ 推荐

**原理**：asyncio 内置的线程池集成方案，更简洁。

```python
result = await loop.run_in_executor(threadpool, handle_task)
```

- `run_in_executor` 会将 `handle_task` 提交到指定线程池执行。
- 自动将线程的返回值包装成 `Future`，协程可以直接 `await` 获取结果。
- **无需手动管理 Event 和回调**，代码更简洁、更不容易出错。

### 4. Uvicorn ASGI 服务器

```python
uvicorn.run(app, host='localhost', port=8000)
```

- **Uvicorn** 是一个高性能 ASGI 服务器，基于 `uvloop`（Unix）或 `asyncio`（Windows）。
- 它负责管理事件循环并调度 FastAPI 的异步路由。

### 5. `asyncio.get_event_loop()` 的作用

在异步上下文中调用 `asyncio.get_event_loop()` 获取当前运行的事件循环引用，以便在线程中通过 `call_soon_threadsafe` 安全地向事件循环投递回调。

## 快速使用

### 安装依赖

```bash
pip install fastapi uvicorn
```

### 启动服务

```bash
python main.py
```

### 测试接口

```bash
# 测试 Ver1
curl "http://localhost:8000/ver1?msg=HELLO"

# 测试 Ver2
curl "http://localhost:8000/ver2?msg=HELLO"
```

两个接口都会将传入的 `msg` 参数转为小写并返回，同时模拟 2 秒的阻塞操作。由于使用了线程池，多个并发请求不会互相阻塞。

## 并发测试

可以使用以下命令验证并发性能：

```bash
# 同时发送 5 个请求，观察是否并行处理（总耗时应约为 2 秒而非 10 秒）
for i in $(seq 1 5); do curl "http://localhost:8000/ver2?msg=TEST$i" & done; wait
```

## 适用场景

- Web 服务中需要调用**同步阻塞的第三方库**（如某些数据库驱动、文件操作）
- **CPU 密集型任务**的简单并行化（更推荐 `ProcessPoolExecutor`）
- 需要在异步框架中集成**遗留的同步代码**
