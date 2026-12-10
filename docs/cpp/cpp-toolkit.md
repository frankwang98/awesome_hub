# 现代 C++ 开发兵器库

*Modern C++ Developer's Toolkit*

> 用更少的代码、更低的复杂度，构建可靠、易维护的软件。

以 C++17/20 为基线，兼顾机器人、ROS2 和系统开发。命名采用 Google 风格示例，现有项目规范优先；一致性比个人偏好更重要。

## 编码规范

| 使用场景 | 推荐兵器 |
| --- | --- |
| 类、结构体、函数 | PascalCase：TaskManager、CalculatePath() |
| 普通变量、命名空间、文件 | snake_case：target_speed、path_planning、task_manager.cpp |
| 类成员 | snake_case_：target_speed_ |
| 常量、枚举值 | kPascalCase：kMaxSpeed、kRunning |
| 枚举类型 | PascalCase：TaskStatus |
| 宏 | UPPER_SNAKE_CASE：MAX_BUFFER_SIZE |
| 格式化 | clang-format、.clang-format |

## 语言兵器

| 使用场景 | 推荐兵器 |
| --- | --- |
| 局部临时函数 | Lambda（C++11） |
| 类型推导、别名、空指针 | auto、using、nullptr（11） |
| 强类型枚举、虚函数重写 | enum class、override（11） |
| 默认或禁止函数 | = default、= delete（11） |
| 编译期常量 | constexpr（11） |
| 资源自动释放 | RAII（98） |
| 独占、共享、非拥有型共享引用 | unique_ptr、shared_ptr、weak_ptr（11） |
| 资源转移、容器遍历 | std::move、范围 for（11） |
| 可能不存在的值、多类型之一 | optional、variant（17） |
| 结构化解包、字符串视图 | structured binding、string_view（17） |
| 检查返回值、编译期分支 | [[nodiscard]]、if constexpr（17） |
| 连续内存视图、自动 join 线程 | span、jthread（20） |
| 结果或错误 | expected（23） |

```cpp
const auto is_valid = [](double speed) {
  return speed >= 0.0 && speed <= 5.0;
};
if (is_valid(target_speed)) StartTask();

// RAII
 auto planner = std::make_unique<Planner>();
{
  std::lock_guard<std::mutex> lock(mutex_);
  UpdateTask();
}

// optional
if (auto task = FindTask(1001); task) {
  ExecuteTask(*task);
}
// 结构化绑定：CalculatePosition 返回 Point 等可解包类型
const auto [x, y] = CalculatePosition();
```

局部简单逻辑使用 Lambda；跨模块复用时提取函数。异步引用捕获、string_view 和 span 注意生命周期；std::move 本身只是转换，不保证发生移动。

## 标准库兵器

| 使用场景 | 推荐兵器 |
| --- | --- |
| 动态数组、固定数组 | vector、array |
| FIFO、双端队列、优先队列 | queue、deque、priority_queue |
| 键值查询 | unordered_map、map |
| 集合去重 | set、unordered_set |
| 排序、查找 | sort、find_if |
| 条件判断、转换、累加 | any_of、all_of、transform、accumulate |
| 二分查找、限幅 | lower_bound、clamp |
| 文件路径、时间 | filesystem、chrono |
| 线程同步、锁管理 | mutex、lock_guard、scoped_lock |
| 等待唤醒、原子变量 | condition_variable、atomic |
| 回调封装 | function |

```cpp
target_speed = std::clamp(target_speed, 0.0, kMaxSpeed);
const bool has_invalid_point = std::any_of(
    waypoints.begin(), waypoints.end(), [](const auto& point) {
      return !std::isfinite(point.x) || !std::isfinite(point.y);
    });
```

## 工程兵器

| 使用场景 | 推荐兵器 |
| --- | --- |
| 编译器 | GCC / Clang |
| 构建配置、执行、缓存 | CMake、Ninja、ccache |
| 构建配置复用 | CMake Presets |
| 格式化、静态检查、代码导航 | clang-format、clang-tidy、clangd |
| 调试 | GDB / LLDB |
| 单元测试、Mock、测试执行 | GoogleTest、GoogleMock、CTest |
| 基准测试 | Google Benchmark |
| 内存错误、未定义行为、数据竞争 | ASan、UBSan、TSan |
| CPU 性能、系统调用、内存分析 | perf、strace、Valgrind |
| 日志、格式化 | spdlog、fmt / std::format |
| 依赖管理 | Conan / vcpkg |
| 环境隔离、版本管理、CI | Docker、Git、GitHub Actions / GitLab CI |

```bash
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=RelWithDebInfo \
  -DCMAKE_EXPORT_COMPILE_COMMANDS=ON \
  -DCMAKE_CXX_COMPILER_LAUNCHER=ccache
cmake --build build -j$(nproc)
ctest --test-dir build --output-on-failure
```

需预装 Ninja 和 ccache；内存不足时降低并行度。

## 编程实践

| 使用场景 | 推荐兵器 |
| --- | --- |
| 多层 if | Early Return |
| 复杂条件 | 提取有意义的布尔变量 |
| 魔法数字、不修改的变量 | 命名常量、const |
| 大对象只读、小型基础类型传参 | const T&、按值传递 |
| 多个 bool 参数 | enum class 或配置结构体 |
| 多个输出参数 | 返回结构体 |
| 独占所有权 | unique_ptr |
| 重复逻辑 | 提取公共函数 |
| 仅当前源文件使用的函数 | 匿名命名空间 |
| 无状态操作 | 普通函数，不强行创建类 |
| 多状态业务、复杂任务编排 | FSM、Behavior Tree |
| 模块解耦 | 接口抽象、依赖注入 |
| 修复 Bug | 回归测试 |
| 性能优化 | 先测量，再优化 |
| 架构设计 | KISS / YAGNI / SOLID |
| 注释 | 解释 Why，而非重复 What |

```cpp
void Execute() {
  if (!IsReady()) return;
  if (!HasTask()) return;
  if (!IsSafe()) return;
  Run();
}

// 用明确类型替代 SendTask(4, true, false)
SendTask(TaskType::kNavigation,
         ExecutionMode::kAsync,
         RetryPolicy::kDisabled);
```

以上为示意代码，并非独立可编译程序。

## Linux 系统开发兵器

| 使用场景 | 推荐兵器 |
| --- | --- |
| 搜索代码、文件 | rg、find / fd |
| 进程、端口、文件占用 | ps / htop、ss、lsof |
| 抓包、连通性、端口扫描 | tcpdump / Wireshark、ping / nc / curl、nmap |
| 动态库、符号、ELF | ldd、nm、readelf |
| 系统日志、进程守护 | journalctl、systemd / Supervisor |
| 终端会话、JSON | tmux、jq |
| ROS2、MQTT 调试 | ros2 CLI、MQTTX / mosquitto CLI |

## 常用第三方库

| 使用场景 | 推荐兵器 |
| --- | --- |
| 线性代数 | Eigen |
| JSON、YAML、XML | nlohmann/json、yaml-cpp、TinyXML2 |
| 日志、格式化、命令行 | spdlog、fmt、CLI11 |
| 异步网络、HTTP、MQTT | Boost.Asio、libcurl、Eclipse Paho MQTT C++ |
| 序列化 | Protobuf |
| 视觉、点云 | OpenCV、PCL |
| 数值优化、二次规划 | Ceres Solver、OSQP |
| 行为树、单元测试 | BehaviorTree.CPP、GoogleTest |

## 20 件核心兵器

- 语言：Lambda、RAII、智能指针、const / constexpr、STL 容器与算法。
- 工程：CMake、Ninja、ccache、clang-format、clang-tidy / clangd。
- 调试：GDB、Sanitizers、GoogleTest、perf、tcpdump / Wireshark。
- 设计：Early Return、接口抽象、状态机与行为树、KISS / YAGNI、Git / CI。

## 参考资料

- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
- [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html)
- [cppreference](https://en.cppreference.com/)
- [CMake](https://cmake.org/cmake/help/latest/) · [Ninja](https://ninja-build.org/) · [LLVM](https://llvm.org/docs/) · [GDB](https://sourceware.org/gdb/)
- [GoogleTest](https://google.github.io/googletest/) · [Compiler Explorer](https://godbolt.org/)

工具与库清单结合通用工程经验整理，未逐一核查最新版本或进行性能对比。按项目约束选用，不必全部引入。

## 延伸阅读

- [工程实践与常用库](engineering-practice.md)
- [编译与构建工具](toolchain.md)
- [现代 C++](modern.md)
