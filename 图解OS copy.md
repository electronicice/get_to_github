# 图解OS学习的流程

本质就是把硬件抽象

并且管理好已经有的资源；并且让其平均分配

根据OSTEp的顺序来学习；明确CPU的并法和虚拟化；明确持久化！



进程是程序运行的完整环境，那协作怎么办？

需要实现进程之间的通信；利用输入和输出之间的

消息传送利用邮箱；监听端口

客户端和服务端之间本质还是进程；如何在本地优雅的实现相关操作呢？所以套接字在里面相当于进程之间的传声tong之间的角色！

如何利用线程的机制优化并且改变进程之间的不同效率；
线程序的代码是什么样子



完成rust_服务器的规划代码时间+rust那本书的全部吸收！

 并发机制仅仅是为了解决资源问题吗？为什么我们无法在同一个函数之间切换cpu？程序计数器是干什么的？

其告诉了你下行代码到底在什么位置

进程内部包含了很多很多东西！

**为什么不能切？** 因为标准的函数（同步函数）是一个**连续的指令序列**。它的状态（局部变量）保存在栈上。如果你想暂停这个函数，去执行另一个毫不相关的函数，你需要：

1. 把当前的 CPU 寄存器全部保存下来。
2. 把当前的栈指针切走，换成另一个任务的栈。

这其实就是 **“上下文切换” (Context Switch)**。

- **同一个函数内切换**：普通函数做不到（除非编译器把它重写成状态机，这就是 `async/await` 的原理，但这是后话）。
- **操作系统帮你切换**：这就是 **多线程**。操作系统强行暂停你的 PC，保存现场，把 CPU 交给另一个线程的 PC。





RUST 线程池子

这个版本包含了你尚未深入掌握的 **`Arc`**、**`Mutex`** 和 **`Channel`**。我在代码中加入了详细注释，帮助你利用已有的 `Trait` 和 `Struct` 知识去理解它们。

### 📂 项目结构

请确保你的项目目录结构如下：

text

```text
hello_server/
├── Cargo.toml
├── src/
│   ├── main.rs  (服务器启动与业务逻辑)
│   └── lib.rs   (线程池的核心实现)
├── hello.html   (测试用的 HTML)
└── 404.html     (测试用的 HTML)
```

------

### 1. `src/lib.rs`：线程池引擎 (最硬核的部分)

这里实现了线程池。核心难点在于：**如何让多个线程安全地抢夺同一个任务队列？**

- **Channel**: 用于主线程发任务，Worker 线程接任务。
- **Mutex (互斥锁)**: 保证同一时间只有一个 Worker 能从队列里拿任务，防止争抢冲突。
- **Arc (原子引用计数)**: 因为 `Mutex` 也是有所有权的，为了让多个 Worker 都能持有这个锁，我们需要用 `Arc` 来实现“多所有权”。

rust

```rust
use std::sync::{mpsc, Arc, Mutex};
use std::thread;

// 定义一个类型别名，Job 是一个存放闭包的 Box
// Send: 闭包需要跨线程发送
// 'static: 闭包不知道什么时候执行，所以不能引用栈上的临时变量
type Job = Box<dyn FnOnce() + Send + 'static>;

pub struct ThreadPool {
    workers: Vec<Worker>,
    sender: mpsc::Sender<Job>,
}

impl ThreadPool {
    /// 创建线程池
    ///
    /// size 是线程池中线程的数量
    /// 如果 size 是 0，函数会 panic
    pub fn new(size: usize) -> ThreadPool {
        assert!(size > 0);

        let (sender, receiver) = mpsc::channel();

        // 核心难点：
        // mpsc::Receiver 是“多生产者，单消费者”。
        // 但我们需要多个 Worker 共享同一个 Receiver。
        // 1. Mutex: 保证一次只有一个 Worker 能从通道接收任务（互斥）。
        // 2. Arc:  让多个 Worker 都能拥有 Receiver 的所有权（多所有权）。
        let receiver = Arc::new(Mutex::new(receiver));

        let mut workers = Vec::with_capacity(size);

        for id in 0..size {
            // 每创建一个 Worker，就克隆一份 receiver 的引用给它
            workers.push(Worker::new(id, Arc::clone(&receiver)));
        }

        ThreadPool { workers, sender }
    }

    // execute 方法接收一个闭包 f，把它通过通道发给 Worker
    pub fn execute<F>(&self, f: F)
    where
        F: FnOnce() + Send + 'static,
    {
        let job = Box::new(f);
        self.sender.send(job).unwrap();
    }
}

// Worker 结构体：持有线程并在内部循环等待任务
struct Worker {
    id: usize,
    thread: Option<thread::JoinHandle<()>>,
}

impl Worker {
    fn new(id: usize, receiver: Arc<Mutex<mpsc::Receiver<Job>>>) -> Worker {
        // 启动一个线程
        let thread = thread::spawn(move || loop {
            // 1. 获取锁 (lock)
            // 2. 接收任务 (recv)
            // 3. unwrap(): 如果主线程销毁了 sender，recv 会报错，这里选择直接退出循环
            let message = receiver.lock().unwrap().recv();

            match message {
                Ok(job) => {
                    println!("Worker {} 获得任务，开始执行...", id);
                    job(); // 执行具体的任务（handle_connection）
                }
                Err(_) => {
                    println!("Worker {} 断开连接，即将退出。", id);
                    break;
                }
            }
        });

        Worker {
            id,
            thread: Some(thread),
        }
    }
}

// 为 ThreadPool 实现 Drop trait，确保服务器关闭时回收所有线程
impl Drop for ThreadPool {
    fn drop(&mut self) {
        // 这里虽然没有显式关闭 sender，但 ThreadPool 被 drop 时 sender 也会被 drop
        // 通道关闭会导致 Worker 里的 recv() 返回错误，从而退出循环

        for worker in &mut self.workers {
            println!("Shutting down worker {}", worker.id);
            
            // 取出 thread，替换为 None
            if let Some(thread) = worker.thread.take() {
                thread.join().unwrap();
            }
        }
    }
}
```

------

### 2. `src/main.rs`：服务器逻辑

这里负责监听 TCP，并解析请求。关键在于它不再直接 `spawn` 线程，而是调用 `pool.execute`。

rust

```rust
use std::fs;
use std::io::prelude::*;
use std::net::TcpListener;
use std::net::TcpStream;
use std::thread;
use std::time::Duration;

// 引入我们在 lib.rs 中写的 ThreadPool
use hello_server::ThreadPool; 

fn main() {
    let listener = TcpListener::bind("127.0.0.1:7878").unwrap();
    // 创建一个包含 4 个线程的线程池
    let pool = ThreadPool::new(4);

    println!("Server running on port 7878 with 4 threads...");

    // incoming() 返回连接流
    // .take(2) 只是为了演示优雅停机（处理2个请求后关闭服务器），实际使用可以去掉 .take(2)
    for stream in listener.incoming() {
        let stream = stream.unwrap();

        // 【关键改变】：不再是 thread::spawn，而是扔给线程池
        pool.execute(|| {
            handle_connection(stream);
        });
    }
    
    println!("Shutting down.");
}

fn handle_connection(mut stream: TcpStream) {
    let mut buffer = [0; 1024];
    stream.read(&mut buffer).unwrap();

    let get = b"GET / HTTP/1.1\r\n";
    let sleep = b"GET /sleep HTTP/1.1\r\n";

    let (status_line, filename) = if buffer.starts_with(get) {
        ("HTTP/1.1 200 OK", "hello.html")
    } else if buffer.starts_with(sleep) {
        // 模拟耗时操作：睡 5 秒
        thread::sleep(Duration::from_secs(5));
        ("HTTP/1.1 200 OK", "hello.html")
    } else {
        ("HTTP/1.1 404 NOT FOUND", "404.html")
    };

    // 如果文件读取失败，请确保项目根目录下有 hello.html
    let contents = fs::read_to_string(filename).unwrap_or_else(|_| String::from("File not found"));

    let response = format!(
        "{}\r\nContent-Length: {}\r\n\r\n{}",
        status_line,
        contents.len(),
        contents
    );

    stream.write(response.as_bytes()).unwrap();
    stream.flush().unwrap();
}
```

------

### 3. 辅助文件

请在项目根目录（`src` 同级）创建两个 HTML 文件。

**`hello.html`**

html

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title>Hello!</title>
  </head>
  <body>
    <h1>Hello from Multithreaded Rust!</h1>
    <p>Hi from Rust threads.</p>
  </body>
</html>
```

**`404.html`**

html

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title>Hello!</title>
  </head>
  <body>
    <h1>Oops!</h1>
    <p>Sorry, I don't know what you're asking for.</p>
  </body>
</html>
```

------

### 🧪 如何验证“多线程”真的生效了？

这是这门课的精髓：

1. **启动服务器**：`cargo run`
2. **打开两个浏览器标签页**。
3. **标签页 A** 访问：`http://127.0.0.1:7878/sleep`
   - 这个请求会故意睡眠 5 秒。
   - 此时浏览器 A 会转圈圈。
4. **迅速切换到 标签页 B** 访问：`http://127.0.0.1:7878/`
   - **结果**：标签页 B 应该**立即**显示页面！
   - 如果不使用线程池（单线程版本），标签页 B 会被 A 阻塞，直到 A 加载完 B 才能加载。

### 💡 重点知识点总结（针对你还没学的部分）

为了看懂 `lib.rs`，你只需要理解这三点：

1. **`mpsc::channel`**: 就像一个传送带。主线程站在一头放任务（Sender），Worker 线程站在另一头拿任务（Receiver）。
2. **`Arc<T>`**: 你熟悉的所有权规则说“一个值只能有一个所有者”。但 `Arc` 允许“多所有权”。因为 4 个 Worker 线程都需要拥有那个 `receiver`，所以必须用 `Arc` 包裹它。
3. **`Mutex<T>`**: 4 个 Worker 同时伸手去 `receiver` 里拿任务，如果不加锁，数据就乱套了。`Mutex` 保证同一时刻只有一只手能伸进去。`receiver.lock()` 就是在说：“其他人别动，现在轮到我拿了”。