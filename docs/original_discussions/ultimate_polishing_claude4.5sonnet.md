## Python 3.11-3.13 Masterclass: Elevating the Framework

A deep architectural refinement using modern Python's most powerful features, sophisticated patterns, and the kind of tasteful abstractions that make code both beautiful and maintainable.

***

## Part 1: Type System Artistry (Python 3.12+)

### 1.1 Generic Type Parameters with PEP 695 syntax

Replace verbose `TypeVar` with elegant inline generics:

```python
# agentic/core/protocols.py
from typing import Protocol, Self
from collections.abc import Awaitable, Callable

# Old way (pre-3.12)
# T = TypeVar('T')
# class Backend(Generic[T]): ...

# New way: PEP 695 generic syntax
class Backend[StateT]:
    """Generic backend parameterized by state type."""
    
    async def read(self, path: str) -> StateT | None: ...
    async def write(self, path: str, data: StateT) -> None: ...
    
    def with_guard(self, guard: "Guard[StateT]") -> Self:
        """Fluent API for composing guards."""
        return GuardedBackend(self, guard)

class Guard[T]:
    """Type-safe guard with covariant checks."""
    
    def check(self, path: str, data: T) -> bool: ...
    
    def __and__(self, other: "Guard[T]") -> "Guard[T]":
        """Compose guards with logical AND."""
        return CompositeGuard(self, other, op="and")
    
    def __or__(self, other: "Guard[T]") -> "Guard[T]":
        return CompositeGuard(self, other, op="or")

# Usage
read_only_guard: Guard[dict] = ReadOnlyGuard()
path_guard: Guard[dict] = PathProtectionGuard(["secrets/", ".env"])

backend = FilesystemBackend[dict]().with_guard(
    read_only_guard & path_guard  # Elegant composition
)
```

### 1.2 Structural Pattern Matching for Config Dispatch

Use Python 3.10+ match statements with guards for elegant config routing:

```python
# agentic/core/factory.py
from typing import Never

class AgentFactory[AgentT]:
    """Type-safe agent factory with exhaustive pattern matching."""
    
    async def create(self, cfg: AgentConfig) -> AgentT:
        match cfg:
            # Pattern match with guard conditions
            case AgentConfig(role="research", tools=tools) if "tavily" in tools:
                return await self._create_research_with_web(cfg)
            
            case AgentConfig(role="research"):
                return await self._create_research_local(cfg)
            
            case AgentConfig(role="refactor", backend="filesystem", read_only=True):
                return await self._create_readonly_refactor(cfg)
            
            case AgentConfig(role="refactor", backend=backend) if backend in ("filesystem", "composite"):
                return await self._create_refactor(cfg)
            
            case AgentConfig(role="policy_analysis", subagents=[*subs]) if len(subs) > 0:
                return await self._create_policy_with_delegation(cfg)
            
            case AgentConfig(role="policy_analysis"):
                return await self._create_policy_simple(cfg)
            
            # Catch-all with type narrowing
            case AgentConfig(role=role):
                self._log_unknown_role(role)
                return await self._create_generic(cfg)
            
            case _:
                # Exhaustiveness check via Never
                assert_never(cfg)

def assert_never(value: Never) -> Never:
    """Ensure exhaustive pattern matching at type-check time."""
    raise AssertionError(f"Unhandled case: {value}")
```

### 1.3 Self Type and Fluent Builders

Leverage `Self` for type-safe builder chains:

```python
# agentic/core/builders.py
from typing import Self, TypeAlias
from dataclasses import dataclass, field

@dataclass(slots=True, frozen=True)  # Python 3.10+ slots in dataclasses
class AgentSpec:
    """Immutable specification using the Specification pattern."""
    name: str
    role: str
    constraints: frozenset[str] = field(default_factory=frozenset)
    
    def with_constraint(self, constraint: str) -> Self:
        """Return new spec with added constraint."""
        return type(self)(
            name=self.name,
            role=self.role,
            constraints=self.constraints | {constraint}
        )
    
    def satisfies(self, requirement: "Requirement") -> bool:
        """Specification pattern for validation."""
        return requirement.is_satisfied_by(self)

class AgentBuilder[AgentT]:
    """Fluent builder with Self-typed chaining."""
    
    def __init__(self) -> None:
        self._spec = AgentSpec(name="", role="")
        self._tools: list[Callable] = []
        self._guards: list[Guard] = []
    
    def with_name(self, name: str) -> Self:
        self._spec = self._spec.with_constraint(f"name={name}")
        return self
    
    def with_role(self, role: str) -> Self:
        self._spec = self._spec.with_constraint(f"role={role}")
        return self
    
    def add_tool(self, tool: Callable) -> Self:
        self._tools.append(tool)
        return self
    
    def add_guard(self, guard: Guard) -> Self:
        self._guards.append(guard)
        return self
    
    async def build(self) -> AgentT:
        """Terminal operation."""
        # Validate via Specification pattern
        if not self._spec.satisfies(ValidAgentSpec()):
            raise ValueError(f"Invalid spec: {self._spec}")
        
        return await self._construct()
```

***

## Part 2: Concurrency Elegance (Python 3.11+)

### 2.1 TaskGroups for Structured Concurrency

Replace raw `asyncio.gather` with exception groups and TaskGroups:

```python
# agentic/core/orchestrator.py
import asyncio
from asyncio import TaskGroup
from typing import TypedDict

class GenerationResult(TypedDict):
    file: str
    status: str
    error: str | None

async def sync_all(cfg: SetupConfig, repo_root: Path) -> list[GenerationResult]:
    """Structured concurrent generation with fine-grained error handling."""
    
    results: list[GenerationResult] = []
    
    async with TaskGroup() as tg:
        # All tasks under single supervision
        agents_task = tg.create_task(
            generate_agents_md(cfg, repo_root),
            name="agents_md"
        )
        copilot_task = tg.create_task(
            generate_copilot_agents(cfg, repo_root),
            name="copilot"
        )
        gemini_task = tg.create_task(
            generate_gemini_settings(cfg),
            name="gemini"
        )
    
    # TaskGroup ensures all complete or all cancel on first exception
    # For graceful degradation, catch ExceptionGroup:
    
    try:
        async with TaskGroup() as tg:
            for generator in [gen_agents, gen_copilot, gen_gemini, gen_codex]:
                tg.create_task(generator(cfg, repo_root))
    
    except* FileNotFoundError as eg:
        # Handle specific exception type from any task
        for exc in eg.exceptions:
            logger.warning(f"Missing file: {exc}")
            results.append({"file": "unknown", "status": "skipped", "error": str(exc)})
    
    except* PermissionError as eg:
        for exc in eg.exceptions:
            logger.error(f"Permission denied: {exc}")
            results.append({"file": "unknown", "status": "failed", "error": str(exc)})
    
    except* Exception as eg:
        # Catch-all for unexpected errors
        for exc in eg.exceptions:
            logger.exception("Unexpected error", exc_info=exc)
    
    return results
```

### 2.2 Timeout Context Managers with TaskGroups

```python
async def invoke_agent_with_timeout(
    agent: DeepAgent,
    query: str,
    timeout_seconds: float = 30.0
) -> dict:
    """Invoke with graceful timeout and cancellation."""
    
    try:
        async with asyncio.timeout(timeout_seconds):  # Python 3.11+
            return await agent.ainvoke({"messages": [{"role": "user", "content": query}]})
    
    except TimeoutError:
        logger.warning(f"Agent timed out after {timeout_seconds}s")
        raise AgentTimeoutError(
            f"Agent did not respond within {timeout_seconds}s",
            hint="Consider increasing timeout or simplifying query"
        )
```

### 2.3 Eager Task Factories (Python 3.12+)

```python
# Python 3.12 eager_task_factory for reduced overhead
import asyncio

def configure_event_loop():
    """Configure loop with eager task execution."""
    loop = asyncio.get_event_loop()
    loop.set_task_factory(asyncio.eager_task_factory)  # Python 3.12+
    
    # Tasks that complete synchronously (e.g. cache hits) don't suspend
```

***

## Part 3: Advanced Design Patterns

### 3.1 Chain of Responsibility with Async

```python
# agentic/core/validation.py
from abc import ABC, abstractmethod

class ValidationHandler(ABC):
    """Handler in validation chain."""
    
    def __init__(self, successor: "ValidationHandler | None" = None):
        self._successor = successor
    
    async def handle(self, cfg: SetupConfig) -> list[str]:
        """Process and forward to next handler."""
        errors = await self._check(cfg)
        
        if self._successor:
            errors.extend(await self._successor.handle(cfg))
        
        return errors
    
    @abstractmethod
    async def _check(self, cfg: SetupConfig) -> list[str]:
        """Perform validation."""
        ...

class SchemaValidator(ValidationHandler):
    async def _check(self, cfg: SetupConfig) -> list[str]:
        errors = []
        for agent in cfg.agents:
            if agent.backend == "filesystem" and not agent.backend_root:
                errors.append(f"{agent.name}: filesystem backend requires backend_root")
        return errors

class SafetyValidator(ValidationHandler):
    async def _check(self, cfg: SetupConfig) -> list[str]:
        errors = []
        for agent in cfg.agents:
            if agent.read_only and "shell" in agent.tools:
                errors.append(f"{agent.name}: read_only conflicts with shell tool")
        return errors

class CircularDependencyValidator(ValidationHandler):
    async def _check(self, cfg: SetupConfig) -> list[str]:
        # Build dependency graph and detect cycles
        graph = self._build_subagent_graph(cfg)
        cycles = self._detect_cycles(graph)
        return [f"Circular dependency: {' -> '.join(cycle)}" for cycle in cycles]

# Compose chain
validator = SchemaValidator(
    SafetyValidator(
        CircularDependencyValidator()
    )
)

errors = await validator.handle(cfg)
```

### 3.2 Memento Pattern for Config Versioning

```python
# agentic/core/versioning.py
from dataclasses import dataclass, replace
from datetime import datetime
import hashlib

@dataclass(frozen=True, slots=True)
class ConfigMemento:
    """Immutable snapshot of configuration state."""
    config: SetupConfig
    timestamp: datetime
    hash: str
    message: str
    
    @classmethod
    def create(cls, cfg: SetupConfig, message: str = "") -> "ConfigMemento":
        serialized = cfg.model_dump_json()
        config_hash = hashlib.sha256(serialized.encode()).hexdigest()[:8]
        
        return cls(
            config=cfg,
            timestamp=datetime.now(),
            hash=config_hash,
            message=message
        )

class ConfigHistory:
    """Caretaker managing config mementos."""
    
    def __init__(self, storage_path: Path):
        self.storage = storage_path
        self.storage.mkdir(parents=True, exist_ok=True)
    
    def save(self, memento: ConfigMemento) -> None:
        """Persist memento."""
        file = self.storage / f"{memento.timestamp.isoformat()}_{memento.hash}.yaml"
        file.write_text(yaml.dump({
            "config": memento.config.model_dump(),
            "message": memento.message,
            "timestamp": memento.timestamp.isoformat(),
            "hash": memento.hash,
        }))
    
    def restore(self, hash_prefix: str) -> ConfigMemento:
        """Restore by hash prefix."""
        matches = list(self.storage.glob(f"*_{hash_prefix}*.yaml"))
        if not matches:
            raise ValueError(f"No config found with hash {hash_prefix}")
        
        with open(matches[0]) as f:
            data = yaml.safe_load(f)
        
        return ConfigMemento(
            config=SetupConfig.model_validate(data["config"]),
            timestamp=datetime.fromisoformat(data["timestamp"]),
            hash=data["hash"],
            message=data["message"]
        )
    
    def list_history(self) -> list[ConfigMemento]:
        """List all saved configurations."""
        mementos = []
        for file in sorted(self.storage.glob("*.yaml")):
            with open(file) as f:
                data = yaml.safe_load(f)
            mementos.append(ConfigMemento(
                config=SetupConfig.model_validate(data["config"]),
                timestamp=datetime.fromisoformat(data["timestamp"]),
                hash=data["hash"],
                message=data["message"]
            ))
        return mementos

# CLI integration
@app.command()
def history():
    """Show configuration history."""
    hist = ConfigHistory(Path(".agentic/history"))
    
    table = Table(title="Configuration History")
    table.add_column("Hash", style="cyan")
    table.add_column("Date", style="yellow")
    table.add_column("Message", style="dim")
    
    for mem in hist.list_history():
        table.add_row(mem.hash, mem.timestamp.strftime("%Y-%m-%d %H:%M"), mem.message)
    
    console.print(table)

@app.command()
def rollback(hash_prefix: str):
    """Rollback to previous configuration."""
    hist = ConfigHistory(Path(".agentic/history"))
    memento = hist.restore(hash_prefix)
    
    # Save current before rollback
    current = load_config()
    hist.save(ConfigMemento.create(current, f"Backup before rollback to {hash_prefix}"))
    
    # Restore
    Path("setup.yaml").write_text(yaml.dump(memento.config.model_dump()))
    console.print(f"✓ Rolled back to {memento.hash} from {memento.timestamp}")
```

### 3.3 Interpreter Pattern for Prompt DSL

Create a mini-DSL for agent prompts with variable interpolation and conditionals:

```python
# agentic/core/prompt_dsl.py
from abc import ABC, abstractmethod
from typing import Any

class Expression(ABC):
    """Base expression in prompt DSL."""
    
    @abstractmethod
    def interpret(self, context: dict[str, Any]) -> str:
        ...

class Literal(Expression):
    def __init__(self, text: str):
        self.text = text
    
    def interpret(self, context: dict[str, Any]) -> str:
        return self.text

class Variable(Expression):
    def __init__(self, name: str):
        self.name = name
    
    def interpret(self, context: dict[str, Any]) -> str:
        return str(context.get(self.name, f"{{${self.name}}}"))

class Conditional(Expression):
    def __init__(self, condition: str, then_expr: Expression, else_expr: Expression | None = None):
        self.condition = condition
        self.then_expr = then_expr
        self.else_expr = else_expr or Literal("")
    
    def interpret(self, context: dict[str, Any]) -> str:
        # Simple eval of condition (extend for safety)
        if eval(self.condition, {}, context):
            return self.then_expr.interpret(context)
        return self.else_expr.interpret(context)

class Sequence(Expression):
    def __init__(self, expressions: list[Expression]):
        self.expressions = expressions
    
    def interpret(self, context: dict[str, Any]) -> str:
        return "".join(expr.interpret(context) for expr in self.expressions)

# Parser for prompt templates
def parse_prompt(template: str) -> Expression:
    """Parse template into expression tree."""
    # Simplified parser; extend with full lexer/parser
    expressions: list[Expression] = []
    
    import re
    tokens = re.split(r'(\{\{.*?\}\})', template)
    
    for token in tokens:
        if token.startswith("{{") and token.endswith("}}"):
            inner = token[2:-2].strip()
            if inner.startswith("$"):
                expressions.append(Variable(inner[1:]))
            elif inner.startswith("if "):
                # Parse conditional (simplified)
                expressions.append(Literal(token))  # Placeholder
        else:
            expressions.append(Literal(token))
    
    return Sequence(expressions)

# Usage in agent creation
def render_prompt(cfg: AgentConfig, context: dict[str, Any]) -> str:
    """Render prompt template with context."""
    expr = parse_prompt(cfg.prompt)
    return expr.interpret(context)

# Example template:
# """
# You are {{$agent_name}}.
# {{if read_only}}You can only read files.{{endif}}
# Available tools: {{$tools}}
# """
```

### 3.4 Flyweight Pattern for Shared Tool Instances

```python
# agentic/core/tool_registry.py
from weakref import WeakValueDictionary

class ToolRegistry:
    """Flyweight pool for expensive tool instances."""
    
    _instances: WeakValueDictionary[str, Any] = WeakValueDictionary()
    _lock = asyncio.Lock()
    
    @classmethod
    async def get_tool(cls, tool_name: str, **kwargs) -> Any:
        """Get or create shared tool instance."""
        key = f"{tool_name}:{hash(frozenset(kwargs.items()))}"
        
        if key in cls._instances:
            return cls._instances[key]
        
        async with cls._lock:
            # Double-check after lock
            if key in cls._instances:
                return cls._instances[key]
            
            # Create expensive tool once
            tool = await cls._create_tool(tool_name, **kwargs)
            cls._instances[key] = tool
            return tool
    
    @staticmethod
    async def _create_tool(tool_name: str, **kwargs) -> Any:
        match tool_name:
            case "tavily":
                from tavily import TavilyClient
                return TavilyClient(**kwargs)
            case "deephaven":
                # Expensive connection setup
                from deepagents_mcp.deephaven_client import DeephavenClient
                return await DeephavenClient.connect(**kwargs)
            case _:
                raise ValueError(f"Unknown tool: {tool_name}")

# Usage in agent creation
async def build_tools(tool_names: list[str]) -> list[Callable]:
    tools = []
    for name in tool_names:
        tool_instance = await ToolRegistry.get_tool(name)
        tools.append(tool_instance)
    return tools
```

***

## Part 4: Modern Python Internals

### 4.1 Slots and Memory Optimization

```python
# Use __slots__ everywhere for memory efficiency and speed
@dataclass(slots=True, frozen=True)
class AgentConfig:
    """Slots reduce memory by 40-50% for repeated instances."""
    name: str
    role: str
    # ... fields ...
    
    # Frozen + slots = immutable + fast

@dataclass(slots=True)
class AgentRuntime:
    """Mutable runtime state with slots."""
    agent: Any
    invocation_count: int = 0
    total_tokens: int = 0
    
    def record_invocation(self, tokens: int) -> None:
        self.invocation_count += 1
        self.total_tokens += tokens
```

### 4.2 Cached Properties with functools

```python
from functools import cached_property

class ConfigLoader:
    def __init__(self, path: Path):
        self.path = path
    
    @cached_property
    def config(self) -> SetupConfig:
        """Lazy-load and cache config."""
        with open(self.path) as f:
            return SetupConfig.model_validate(yaml.safe_load(f))
    
    @cached_property
    def schema_hash(self) -> str:
        """Cache expensive hash computation."""
        return hashlib.sha256(
            self.config.model_dump_json().encode()
        ).hexdigest()
```

### 4.3 Descriptor Protocol for Validated Fields

```python
# agentic/core/descriptors.py
from typing import Any, Generic, TypeVar

T = TypeVar('T')

class ValidatedField(Generic[T]):
    """Descriptor with custom validation."""
    
    def __init__(self, validator: Callable[[T], bool], error_msg: str):
        self.validator = validator
        self.error_msg = error_msg
        self.name = ""
    
    def __set_name__(self, owner: type, name: str) -> None:
        self.name = f"_{name}"
    
    def __get__(self, obj: Any, objtype: type | None = None) -> T:
        if obj is None:
            return self  # type: ignore
        return getattr(obj, self.name)
    
    def __set__(self, obj: Any, value: T) -> None:
        if not self.validator(value):
            raise ValueError(f"{self.name}: {self.error_msg}")
        setattr(obj, self.name, value)

# Usage
class AgentSpec:
    model = ValidatedField(
        lambda m: m.startswith(("openai:", "anthropic:", "google:")),
        "Model must start with valid provider prefix"
    )
    
    def __init__(self, model: str):
        self.model = model  # Triggers validation
```

### 4.4 Context Managers for Resource Management

```python
# agentic/core/resources.py
from contextlib import asynccontextmanager, contextmanager
from collections.abc import AsyncIterator, Iterator

@asynccontextmanager
async def agent_session(cfg: AgentConfig) -> AsyncIterator[DeepAgent]:
    """Manage agent lifecycle with proper cleanup."""
    agent = await create_agent(cfg)
    
    try:
        yield agent
    finally:
        # Cleanup: close connections, flush logs, etc.
        await agent.cleanup()

@contextmanager
def config_transaction(path: Path) -> Iterator[SetupConfig]:
    """Atomic config updates with rollback on error."""
    backup = path.with_suffix('.yaml.backup')
    
    if path.exists():
        shutil.copy(path, backup)
    
    cfg = load_config(path)
    
    try:
        yield cfg
        # Success: commit changes
        path.write_text(yaml.dump(cfg.model_dump()))
        if backup.exists():
            backup.unlink()
    except Exception:
        # Rollback on error
        if backup.exists():
            shutil.move(backup, path)
        raise

# Usage
async with agent_session(agent_cfg) as agent:
    result = await agent.ainvoke(...)

with config_transaction(Path("setup.yaml")) as cfg:
    cfg.agents.append(new_agent)
    # Auto-committed on success, rolled back on exception
```

***

## Part 5: Metaprogramming Mastery

### 5.1 Dynamic Agent Registration via Decorators

```python
# agentic/core/registry.py
from typing import Callable, ParamSpec, TypeVar

P = ParamSpec('P')
R = TypeVar('R')

class AgentRegistry:
    """Global registry with decorator-based registration."""
    _creators: dict[str, Callable] = {}
    
    @classmethod
    def register(cls, role: str) -> Callable[[Callable[P, R]], Callable[P, R]]:
        """Decorator to register agent creator functions."""
        def decorator(func: Callable[P, R]) -> Callable[P, R]:
            cls._creators[role] = func
            return func
        return decorator
    
    @classmethod
    def create(cls, role: str, *args, **kwargs) -> Any:
        if role not in cls._creators:
            raise ValueError(f"No creator registered for role: {role}")
        return cls._creators[role](*args, **kwargs)

# Usage in profiles
@AgentRegistry.register("research")
async def create_research_agent(cfg: AgentConfig) -> DeepAgent:
    return await _build_research(cfg)

@AgentRegistry.register("refactor")
async def create_refactor_agent(cfg: AgentConfig) -> DeepAgent:
    return await _build_refactor(cfg)

# Factory becomes trivial
async def get_agent(role: str, cfg: AgentConfig) -> DeepAgent:
    return await AgentRegistry.create(role, cfg)
```

### 5.2 Protocol-Oriented Design

```python
# agentic/core/protocols.py
from typing import Protocol, runtime_checkable

@runtime_checkable
class Invokable(Protocol):
    """Structural typing for anything that can be invoked."""
    async def ainvoke(self, input: dict) -> dict: ...

@runtime_checkable
class Streamable(Protocol):
    """Protocol for streaming responses."""
    async def astream(self, input: dict) -> AsyncIterator[dict]: ...

@runtime_checkable
class Configurable(Protocol):
    """Protocol for runtime reconfiguration."""
    def with_config(self, config: dict) -> Self: ...

# Now accept any compatible type, not just concrete classes
async def invoke_with_retry(
    agent: Invokable,  # Duck-typed
    input: dict,
    max_retries: int = 3
) -> dict:
    for attempt in range(max_retries):
        try:
            return await agent.ainvoke(input)
        except Exception as e:
            if attempt == max_retries - 1:
                raise
            await asyncio.sleep(2 ** attempt)
```

### 5.3 __init_subclass__ Hook for Validation

```python
class ValidatedAgent:
    """Base class with automatic subclass validation."""
    
    required_methods: frozenset[str] = frozenset()
    
    def __init_subclass__(cls, /, role: str, **kwargs):
        super().__init_subclass__(**kwargs)
        
        # Validate required methods exist
        missing = cls.required_methods - set(dir(cls))
        if missing:
            raise TypeError(
                f"{cls.__name__} must implement: {', '.join(missing)}"
            )
        
        # Auto-register by role
        AgentRegistry._creators[role] = cls

# Usage
class ResearchAgent(ValidatedAgent, role="research"):
    required_methods = frozenset(["search", "synthesize"])
    
    async def search(self, query: str) -> list[str]: ...
    async def synthesize(self, results: list[str]) -> str: ...
```

***

## Part 6: Performance & Profiling Instrumentation

### 6.1 Contextvars for Request Tracing

```python
# agentic/core/tracing.py
from contextvars import ContextVar
from uuid import uuid4
import time

request_id: ContextVar[str] = ContextVar('request_id', default="")
start_time: ContextVar[float] = ContextVar('start_time', default=0.0)

@asynccontextmanager
async def traced_operation(operation: str):
    """Context manager for automatic tracing."""
    req_id = request_id.get() or str(uuid4())[:8]
    request_id.set(req_id)
    
    start = time.perf_counter()
    start_time.set(start)
    
    logger.info(f"[{req_id}] Starting {operation}")
    
    try:
        yield
    finally:
        duration = time.perf_counter() - start
        logger.info(f"[{req_id}] Completed {operation} in {duration:.3f}s")

# Usage
async def research_tool(query: str) -> ResearchArtifact:
    async with traced_operation(f"research:{query[:30]}"):
        agent = await factory.get_agent(AgentRole.RESEARCH)
        result = await agent.ainvoke(...)
        return result

# Request ID propagates automatically through async call tree
```

### 6.2 Decorator-Based Metrics

```python
from functools import wraps
from collections import defaultdict
import time

class Metrics:
    """Lightweight metrics collector."""
    _counters: defaultdict[str, int] = defaultdict(int)
    _timings: defaultdict[str, list[float]] = defaultdict(list)
    
    @classmethod
    def counter(cls, name: str):
        def decorator(func):
            @wraps(func)
            async def wrapper(*args, **kwargs):
                cls._counters[name] += 1
                return await func(*args, **kwargs)
            return wrapper
        return decorator
    
    @classmethod
    def timer(cls, name: str):
        def decorator(func):
            @wraps(func)
            async def wrapper(*args, **kwargs):
                start = time.perf_counter()
                try:
                    return await func(*args, **kwargs)
                finally:
                    cls._timings[name].append(time.perf_counter() - start)
            return wrapper
        return decorator
    
    @classmethod
    def report(cls) -> dict:
        return {
            "counters": dict(cls._counters),
            "timings": {
                name: {
                    "count": len(times),
                    "mean": sum(times) / len(times) if times else 0,
                    "p95": sorted(times)[int(len(times) * 0.95)] if times else 0,
                }
                for name, times in cls._timings.items()
            }
        }

# Usage
@Metrics.counter("agent.research.invocations")
@Metrics.timer("agent.research.latency")
async def research_agent_invoke(query: str) -> dict:
    ...

# Expose metrics endpoint
@mcp.resource("deepagents://metrics")
async def metrics() -> str:
    return json.dumps(Metrics.report(), indent=2)
```

This elevated design leverages Python 3.11-3.13's most sophisticated features while applying deep patterns that transform the framework from "functional" to "masterful"—the kind of code that makes other engineers stop and study its elegance.

---

## 2nd Effort:

## Deep Python 3.11-3.13 Mastery: Elevating the Framework

A comprehensive refactoring that leverages Python's latest evolution with sophistication worthy of its creator.

***

## Part 1: Type System Artistry (PEP 695, 673, 675, 692)

### 1.1 Generic Type Parameters with Constraints (Python 3.12+)

```python
# agentic/schema.py - Modern generic syntax
from typing import Protocol, TypeVar, Self, LiteralString, Unpack
from collections.abc import Callable, Awaitable

# PEP 695: Type parameter syntax
type AgentRole = Literal["research", "refactor", "policy_analysis", "spec_writer", "test_planner"]
type ModelIdentifier = LiteralString  # PEP 675: Ensures model strings are compile-time literals
type ToolName = LiteralString

# Generic configuration with constraints
class ConfigNode[T](Protocol):
    """Protocol for any configuration node that can validate and transform itself."""
    def validate(self) -> T: ...
    def to_dict(self) -> dict[str, Any]: ...
    def merge(self, other: Self) -> Self: ...  # PEP 673: Self type

# Phantom type pattern for compile-time safety
class Validated[T]:
    """Wrapper indicating a value has been validated at construction."""
    __match_args__ = ("value",)
    
    def __init__(self, value: T) -> None:
        self._value = value
    
    @property
    def value(self) -> T:
        return self._value
    
    def map[U](self, f: Callable[[T], U]) -> Validated[U]:
        """Functor map - transform while preserving validation."""
        return Validated(f(self._value))
    
    def bind[U](self, f: Callable[[T], Validated[U]]) -> Validated[U]:
        """Monadic bind - chain validated operations."""
        return f(self._value)

# Smart constructor pattern
def validate_agent_config(raw: dict[str, Any]) -> Validated[AgentConfig]:
    """
    Smart constructor: only way to create a Validated[AgentConfig].
    Guarantees type and business rule correctness.
    """
    try:
        config = AgentConfig.model_validate(raw)
        
        # Business rules
        if config.backend == "filesystem" and not config.backend_root:
            raise ValueError("filesystem backend requires backend_root")
        
        if config.read_only and any(t.startswith("write_") for t in config.tools):
            raise ValueError("read_only agent cannot have write tools")
        
        return Validated(config)
    except ValidationError as e:
        # PEP 654: Exception groups for multiple validation errors
        raise ExceptionGroup(
            "Agent configuration validation failed",
            [ValueError(err["msg"]) for err in e.errors()]
        )
```

### 1.2 TypedDict Unpacking and Structural Typing (PEP 692)

```python
# agentic/types.py
from typing import TypedDict, Unpack, Required, NotRequired

class AgentConfigKwargs(TypedDict, total=False):
    """Precise keyword arguments for agent construction."""
    name: Required[str]
    role: Required[AgentRole]
    description: Required[str]
    model: NotRequired[ModelIdentifier]
    prompt: Required[str]
    tools: NotRequired[list[ToolName]]
    backend: NotRequired[Literal["state", "filesystem", "composite"]]
    backend_root: NotRequired[Path]
    read_only: NotRequired[bool]
    subagents: NotRequired[list[SubAgentConfig]]

# Usage with unpacking
def create_agent_from_dict(**kwargs: Unpack[AgentConfigKwargs]) -> AgentConfig:
    """Type-safe agent construction from kwargs."""
    return AgentConfig(**kwargs)

# Protocol-based dispatch (structural subtyping)
class Configurable(Protocol):
    """Any object that can be configured from YAML."""
    @classmethod
    def from_yaml(cls, path: Path) -> Self: ...
    
    def to_yaml(self, path: Path) -> None: ...

class Syncable(Protocol):
    """Any object that can sync state to disk."""
    def sync(self, target: Path, *, dry_run: bool = False) -> list[Path]: ...
    
    def diff(self, target: Path) -> str: ...

# Intersection types via Protocol composition
class ConfigurableAndSyncable(Configurable, Syncable, Protocol):
    """Combines both capabilities."""
    pass
```

***

## Part 2: Pattern Matching & Structural Decomposition (PEP 634-636)

### 2.1 Advanced Pattern Matching for Config Processing

```python
# agentic/processors.py
from typing import Never

def process_agent_config(cfg: AgentConfig) -> ProcessedAgent:
    """
    Use pattern matching for exhaustive, type-safe config processing.
    Pattern matching shines for complex conditional logic.
    """
    match cfg:
        # Specialized research agent with tavily
        case AgentConfig(
            role="research",
            tools=tools,
            backend="state"
        ) if "tavily" in tools:
            return create_tavily_research_agent(cfg)
        
        # Filesystem-backed refactor agent
        case AgentConfig(
            role="refactor",
            backend="filesystem" | "composite",
            backend_root=Path() as root
        ):
            return create_filesystem_refactor_agent(cfg, root)
        
        # Policy agent with custom validators
        case AgentConfig(
            role="policy_analysis",
            tools=tools
        ) if any(t.startswith("custom_") for t in tools):
            return create_custom_policy_agent(cfg)
        
        # Read-only safety wrapper
        case AgentConfig(read_only=True):
            base_agent = create_base_agent(cfg)
            return wrap_read_only(base_agent, cfg.safety)
        
        # Fallback
        case _:
            return create_base_agent(cfg)

# Pattern matching for error handling
def handle_validation_error(error: Exception) -> str:
    """Pattern match on exception structure."""
    match error:
        case ValidationError(errors=[*errs]) if len(errs) > 5:
            return "Too many validation errors. Fix critical issues first."
        
        case ValidationError(errors=[
            {"loc": ["agents", int(idx), "backend"], "type": "value_error"}
        ]):
            return f"Agent {idx}: backend misconfigured. Use 'state', 'filesystem', or 'composite'."
        
        case ExceptionGroup(message=msg, exceptions=[*excs]):
            # PEP 654: Exception groups
            return f"{msg}: {len(excs)} errors occurred"
        
        case _:
            return str(error)
```

### 2.2 Visitor Pattern with Pattern Matching

```python
# agentic/visitors.py
from abc import ABC, abstractmethod

class ConfigVisitor[T](ABC):
    """Visitor for traversing and transforming configuration trees."""
    
    @abstractmethod
    def visit_project(self, project: ProjectConfig) -> T: ...
    
    @abstractmethod
    def visit_agent(self, agent: AgentConfig) -> T: ...
    
    @abstractmethod
    def visit_safety(self, safety: SafetyConfig) -> T: ...

class ValidationVisitor(ConfigVisitor[list[str]]):
    """Collect all validation warnings."""
    
    def __init__(self):
        self.warnings: list[str] = []
    
    def visit_project(self, project: ProjectConfig) -> list[str]:
        if not project.root.exists():
            self.warnings.append(f"Project root {project.root} does not exist")
        return self.warnings
    
    def visit_agent(self, agent: AgentConfig) -> list[str]:
        match agent:
            case AgentConfig(backend="filesystem", backend_root=None):
                self.warnings.append(f"{agent.name}: filesystem backend needs backend_root")
            
            case AgentConfig(read_only=False, tools=tools) if "shell" in tools:
                self.warnings.append(f"{agent.name}: shell tool with read_only=False is dangerous")
        
        return self.warnings
    
    def visit_safety(self, safety: SafetyConfig) -> list[str]:
        if not safety.rules:
            self.warnings.append("No safety rules defined")
        return self.warnings

# Usage
def validate_config_tree(cfg: SetupConfig) -> list[str]:
    visitor = ValidationVisitor()
    visitor.visit_project(cfg.project)
    for agent in cfg.agents:
        visitor.visit_agent(agent)
    visitor.visit_safety(cfg.safety)
    return visitor.warnings
```

***

## Part 3: Async/Await Mastery with TaskGroups (PEP 654)

### 3.1 Structured Concurrency with Exception Groups

```python
# agentic/async_engine.py
import asyncio
from typing import TypedDict

class AgentResult(TypedDict):
    agent_name: str
    duration_ms: float
    success: bool
    output: Any
    error: Exception | None

async def parallel_agent_invocation(
    agents: list[tuple[str, Callable[[], Awaitable[Any]]]],
    *,
    timeout: float = 30.0
) -> list[AgentResult]:
    """
    Invoke multiple agents in parallel with structured concurrency.
    PEP 654 exception groups ensure we see all failures, not just first.
    """
    results: list[AgentResult] = []
    
    async with asyncio.TaskGroup() as tg:  # Python 3.11+
        tasks = {}
        
        for name, agent_fn in agents:
            async def run_one(name=name, fn=agent_fn):
                start = asyncio.get_event_loop().time()
                try:
                    output = await asyncio.wait_for(fn(), timeout=timeout)
                    duration = (asyncio.get_event_loop().time() - start) * 1000
                    return AgentResult(
                        agent_name=name,
                        duration_ms=duration,
                        success=True,
                        output=output,
                        error=None
                    )
                except Exception as e:
                    duration = (asyncio.get_event_loop().time() - start) * 1000
                    return AgentResult(
                        agent_name=name,
                        duration_ms=duration,
                        success=False,
                        output=None,
                        error=e
                    )
            
            task = tg.create_task(run_one())
            tasks[task] = name
    
    # TaskGroup ensures all tasks complete or we get ExceptionGroup
    return results

# Exception group handling with except*
async def robust_multi_agent_call(agents: list[AgentConfig]) -> dict[str, Any]:
    """Handle multiple exception types from parallel execution."""
    try:
        tasks = [
            (agent.name, lambda cfg=agent: invoke_agent(cfg))
            for agent in agents
        ]
        results = await parallel_agent_invocation(tasks)
        return {"results": results, "status": "ok"}
    
    except* asyncio.TimeoutError as eg:
        # Handle all timeout errors together
        timed_out = [str(e) for e in eg.exceptions]
        return {"status": "partial", "timeouts": timed_out}
    
    except* ValidationError as eg:
        # Handle all validation errors
        validation_errs = [str(e) for e in eg.exceptions]
        return {"status": "error", "validation_errors": validation_errs}
    
    except* Exception as eg:
        # Catch-all for other exceptions
        other_errs = [str(e) for e in eg.exceptions]
        return {"status": "error", "errors": other_errs}
```

### 3.2 Async Context Manager Pipeline

```python
# agentic/pipeline.py
from contextlib import asynccontextmanager
from typing import AsyncIterator

@asynccontextmanager
async def agent_execution_context(
    cfg: AgentConfig,
    *,
    telemetry: bool = True,
    audit_log: Path | None = None
) -> AsyncIterator[Agent]:
    """
    Async context manager for agent lifecycle management.
    Handles setup, teardown, telemetry, and auditing.
    """
    # Setup phase
    start = time.time()
    agent = await load_agent(cfg)
    
    if telemetry:
        await emit_telemetry("agent.started", {"name": cfg.name, "role": cfg.role})
    
    try:
        yield agent
    
    except Exception as e:
        # Error tracking
        if audit_log:
            await log_error(audit_log, cfg.name, e)
        raise
    
    finally:
        # Cleanup phase (always runs)
        duration = time.time() - start
        
        if telemetry:
            await emit_telemetry("agent.completed", {
                "name": cfg.name,
                "duration_s": duration
            })
        
        await agent.cleanup()

# Usage
async def execute_agent_workflow(cfg: AgentConfig, query: str) -> Any:
    async with agent_execution_context(cfg, telemetry=True) as agent:
        result = await agent.ainvoke({"messages": [{"role": "user", "content": query}]})
        return result
```

***

## Part 4: Descriptors & Metaclass Magic for Validation

### 4.1 Validated Descriptors with Type Guards

```python
# agentic/descriptors.py
from typing import TypeGuard, Annotated, get_origin, get_args

class ValidatedField[T]:
    """
    Descriptor that enforces validation on attribute access/assignment.
    Uses Python 3.11+ generic syntax.
    """
    def __init__(
        self,
        *,
        validator: Callable[[Any], T],
        doc: str = ""
    ):
        self.validator = validator
        self.doc = doc
        self.name = None
    
    def __set_name__(self, owner: type, name: str):
        self.name = f"_{name}"
    
    def __get__(self, obj: Any, objtype: type = None) -> T:
        if obj is None:
            return self
        return getattr(obj, self.name)
    
    def __set__(self, obj: Any, value: Any) -> None:
        validated = self.validator(value)
        setattr(obj, self.name, validated)

# Type guard for path validation
def is_valid_path(value: Any) -> TypeGuard[Path]:
    """Type guard ensuring value is a valid Path."""
    return isinstance(value, Path) and (value.exists() or value.parent.exists())

# Usage in config classes
class ProjectConfig:
    root = ValidatedField[Path](
        validator=lambda p: Path(p) if is_valid_path(Path(p)) else (_ for _ in ()).throw(ValueError(f"Invalid path: {p}"))
    )
    
    def __init__(self, name: str, root: Path):
        self.name = name
        self.root = root  # Triggers descriptor validation
```

### 4.2 Metaclass for Auto-Registration

```python
# agentic/registry.py
from typing import ClassVar

class AgentRegistry(type):
    """
    Metaclass that auto-registers agent profile classes.
    Allows plugin-style discovery without explicit registration.
    """
    _registry: ClassVar[dict[str, type]] = {}
    
    def __new__(mcs, name: str, bases: tuple, namespace: dict):
        cls = super().__new__(mcs, name, bases, namespace)
        
        # Auto-register if has 'role' attribute
        if "role" in namespace and namespace["role"]:
            mcs._registry[namespace["role"]] = cls
        
        return cls
    
    @classmethod
    def get_agent_class(mcs, role: str) -> type | None:
        return mcs._registry.get(role)
    
    @classmethod
    def list_roles(mcs) -> list[str]:
        return list(mcs._registry.keys())

class BaseAgentProfile(metaclass=AgentRegistry):
    """Base class for all agent profiles."""
    role: ClassVar[str] = ""  # Subclasses override
    
    def create_agent(self, cfg: AgentConfig) -> Agent:
        raise NotImplementedError

# Subclasses auto-register
class ResearchAgentProfile(BaseAgentProfile):
    role = "research"
    
    def create_agent(self, cfg: AgentConfig) -> Agent:
        return create_research_agent(cfg)

class RefactorAgentProfile(BaseAgentProfile):
    role = "refactor"
    
    def create_agent(self, cfg: AgentConfig) -> Agent:
        return create_refactor_agent(cfg)

# Dynamic dispatch
def get_agent_for_role(role: str, cfg: AgentConfig) -> Agent:
    profile_class = AgentRegistry.get_agent_class(role)
    if not profile_class:
        raise ValueError(f"No agent profile registered for role: {role}")
    
    profile = profile_class()
    return profile.create_agent(cfg)
```

***

## Part 5: Effect System for Side Effect Tracking

### 5.1 Effect Tracking with Context Vars (Python 3.7+, perfected in 3.11+)

```python
# agentic/effects.py
from contextvars import ContextVar
from typing import Literal
from dataclasses import dataclass, field

type EffectKind = Literal["fs_read", "fs_write", "network", "llm_call", "mcp_tool"]

@dataclass
class Effect:
    kind: EffectKind
    description: str
    timestamp: float = field(default_factory=lambda: time.time())

# Context-local effect tracking
_effects: ContextVar[list[Effect]] = ContextVar("effects", default=[])

class EffectTracker:
    """Context manager for tracking side effects in agent operations."""
    
    def __enter__(self) -> Self:
        # Create new effect list for this context
        _effects.set([])
        return self
    
    def __exit__(self, *args):
        pass
    
    @staticmethod
    def record(kind: EffectKind, description: str) -> None:
        """Record an effect in current context."""
        effects = _effects.get()
        effects.append(Effect(kind=kind, description=description))
    
    @staticmethod
    def get_effects() -> list[Effect]:
        """Retrieve all effects in current context."""
        return _effects.get().copy()
    
    @staticmethod
    def has_effect(kind: EffectKind) -> bool:
        """Check if a specific effect kind was performed."""
        return any(e.kind == kind for e in _effects.get())

# Decorator for effect-tracked functions
def track_effect(kind: EffectKind):
    """Decorator that automatically records effects."""
    def decorator(func: Callable[..., T]) -> Callable[..., T]:
        @wraps(func)
        def wrapper(*args, **kwargs) -> T:
            EffectTracker.record(kind, f"{func.__name__}({args}, {kwargs})")
            return func(*args, **kwargs)
        return wrapper
    return decorator

# Usage
@track_effect("fs_write")
def write_config_file(path: Path, content: str) -> None:
    path.write_text(content)

@track_effect("llm_call")
async def invoke_agent(agent: Agent, query: str) -> str:
    result = await agent.ainvoke({"messages": [{"role": "user", "content": query}]})
    return result["messages"][-1].content

# In CLI
@app.command()
def sync(..., show_effects: bool = typer.Option(False, "--show-effects")):
    with EffectTracker() as tracker:
        # ... perform sync ...
        generate_agents_md(cfg, repo_root)
        generate_copilot_agents(cfg, repo_root)
        
        if show_effects:
            effects = EffectTracker.get_effects()
            console.print("\n[bold]Side Effects:[/bold]")
            for effect in effects:
                console.print(f"  {effect.kind}: {effect.description}")
```

***

## Part 6: Specification Pattern for Complex Validation

### 6.1 Composable Specifications

```python
# agentic/specifications.py
from abc import ABC, abstractmethod

class Specification[T](ABC):
    """
    Specification pattern: composable business rules.
    Allows building complex validation logic from simple predicates.
    """
    
    @abstractmethod
    def is_satisfied_by(self, candidate: T) -> bool:
        """Check if candidate satisfies this specification."""
        pass
    
    def and_(self, other: Specification[T]) -> Specification[T]:
        """Logical AND of specifications."""
        return AndSpecification(self, other)
    
    def or_(self, other: Specification[T]) -> Specification[T]:
        """Logical OR of specifications."""
        return OrSpecification(self, other)
    
    def not_(self) -> Specification[T]:
        """Logical NOT of specification."""
        return NotSpecification(self)

class AndSpecification[T](Specification[T]):
    def __init__(self, left: Specification[T], right: Specification[T]):
        self.left = left
        self.right = right
    
    def is_satisfied_by(self, candidate: T) -> bool:
        return self.left.is_satisfied_by(candidate) and self.right.is_satisfied_by(candidate)

class OrSpecification[T](Specification[T]):
    def __init__(self, left: Specification[T], right: Specification[T]):
        self.left = left
        self.right = right
    
    def is_satisfied_by(self, candidate: T) -> bool:
        return self.left.is_satisfied_by(candidate) or self.right.is_satisfied_by(candidate)

class NotSpecification[T](Specification[T]):
    def __init__(self, spec: Specification[T]):
        self.spec = spec
    
    def is_satisfied_by(self, candidate: T) -> bool:
        return not self.spec.is_satisfied_by(candidate)

# Domain-specific specifications
class HasReadOnlyBackend(Specification[AgentConfig]):
    def is_satisfied_by(self, agent: AgentConfig) -> bool:
        return agent.read_only

class HasFilesystemBackend(Specification[AgentConfig]):
    def is_satisfied_by(self, agent: AgentConfig) -> bool:
        return agent.backend in ("filesystem", "composite")

class HasDangerousTools(Specification[AgentConfig]):
    DANGEROUS = {"shell", "git_write", "exec"}
    
    def is_satisfied_by(self, agent: AgentConfig) -> bool:
        return bool(set(agent.tools) & self.DANGEROUS)

# Compose specifications
safe_filesystem_agent = (
    HasReadOnlyBackend()
    .and_(HasFilesystemBackend())
    .and_(HasDangerousTools().not_())
)

# Usage
def validate_agent_safety(agent: AgentConfig) -> bool:
    if not safe_filesystem_agent.is_satisfied_by(agent):
        raise ValueError(f"{agent.name} violates safety policy")
    return True
```

***

## Part 7: Null Object Pattern with Protocols

### 7.1 Elegant Null Handling

```python
# agentic/null_objects.py

class AgentProtocol(Protocol):
    """Protocol defining agent interface."""
    def invoke(self, query: str) -> str: ...
    async def ainvoke(self, query: str) -> str: ...
    def cleanup(self) -> None: ...

class NullAgent:
    """
    Null Object: provides safe no-op implementation.
    Eliminates None checks throughout codebase.
    """
    def invoke(self, query: str) -> str:
        return ""
    
    async def ainvoke(self, query: str) -> str:
        return ""
    
    def cleanup(self) -> None:
        pass

# Factory with null object
def get_agent_or_null(role: str, cfg: AgentConfig) -> AgentProtocol:
    """Return agent or null object if role not found."""
    try:
        return get_agent_for_role(role, cfg)
    except ValueError:
        logger.warning(f"Agent for role {role} not found, using null agent")
        return NullAgent()

# No None checks needed
agent = get_agent_or_null("unknown_role", cfg)
result = agent.invoke("test")  # Safe even if agent doesn't exist
```

***

## Part 8: Flyweight for Config Caching (Performance Pattern)

### 8.1 Intrinsic vs Extrinsic State

```python
# agentic/flyweight.py
from weakref import WeakValueDictionary

class AgentConfigFlyweight:
    """
    Flyweight pattern: share immutable config objects.
    Reduces memory when many agents share similar configs.
    """
    _cache: ClassVar[WeakValueDictionary[str, AgentConfig]] = WeakValueDictionary()
    
    @classmethod
    def get_config(
        cls,
        name: str,
        role: str,
        model: str,
        # ... other intrinsic state
    ) -> AgentConfig:
        """
        Get or create config, sharing instances where possible.
        Intrinsic state (shared): model, role, tools
        Extrinsic state (unique): name, backend_root
        """
        # Create cache key from intrinsic state
        key = f"{role}:{model}"
        
        if key not in cls._cache:
            cls._cache[key] = AgentConfig(
                name=name,
                role=role,
                model=model,
                # ... defaults
            )
        
        return cls._cache[key]
```

***

## Part 9: Dataclass Transforms (PEP 681) for Custom Config DSL

### 9.1 Custom Decorator for Config Classes

```python
# agentic/config_dsl.py
from typing import dataclass_transform, Any, Callable

@dataclass_transform(
    kw_only_default=True,
    field_specifiers=(Field,)
)
def agent_config(cls: type[T]) -> type[T]:
    """
    Custom decorator that transforms classes into validated configs.
    PEP 681 ensures type checkers understand the transformation.
    """
    # Add validation hooks
    original_init = cls.__init__
    
    def validated_init(self, **kwargs):
        # Run validation before construction
        for field_name, field_info in cls.__annotations__.items():
            if field_name in kwargs:
                value = kwargs[field_name]
                # Custom validation logic per field
                validated = validate_field(field_info, value)
                kwargs[field_name] = validated
        
        original_init(self, **kwargs)
    
    cls.__init__ = validated_init
    cls.__match_args__ = tuple(cls.__annotations__.keys())
    
    return cls

# Usage - type checker understands this is dataclass-like
@agent_config
class ResearchAgentConfig:
    name: str
    depth: Literal["shallow", "deep"] = "deep"
    max_sources: int = 10
    
    def __post_init__(self):
        if self.max_sources > 20:
            raise ValueError("max_sources cannot exceed 20")
```

***

## Part 10: Generator-Based Pipeline (Elegant Streaming)

### 10.1 Lazy Evaluation with Generators

```python
# agentic/streaming.py
from typing import Generator, Iterator

def stream_config_generation(
    cfg: SetupConfig,
    repo_root: Path
) -> Generator[tuple[Path, str], None, None]:
    """
    Generator-based pipeline for lazy config file generation.
    Yields (path, content) pairs without materializing all at once.
    Memory-efficient for large config sets.
    """
    # AGENTS.md
    yield (
        repo_root / "AGENTS.md",
        render_agents_md(cfg)
    )
    
    # Copilot agents
    for agent in cfg.agents:
        yield (
            repo_root / ".github" / "agents" / f"{agent.name.replace(' ', '_')}.agent.md",
            render_agent_profile(agent)
        )
    
    # MCP config
    yield (
        repo_root / ".github" / "copilot-mcp.json",
        json.dumps(build_mcp_config(cfg), indent=2)
    )
    
    # Gemini settings
    if cfg.gemini.enable:
        yield (
            Path.home() / ".gemini" / "settings.json",
            render_gemini_settings(cfg)
        )

# Consume with pipeline
@app.command()
def sync(...):
    with EffectTracker():
        written = []
        
        for path, content in stream_config_generation(cfg, repo_root):
            if not dry_run:
                path.parent.mkdir(parents=True, exist_ok=True)
                path.write_text(content)
                EffectTracker.record("fs_write", str(path))
            
            written.append(path)
        
        console.print(f"✓ Generated {len(written)} files")
```

***

## Summary: Pythonic Excellence

This refactoring demonstrates:

1. **Type System Mastery**: PEP 695 generics, PEP 673 Self, PEP 675 LiteralString, PEP 692 TypedDict unpacking
2. **Pattern Matching**: Exhaustive, type-safe config processing
3. **Async Excellence**: TaskGroups, exception groups, structured concurrency
4. **Descriptors**: Validated fields with rich behavior
5. **Metaclasses**: Auto-registration without boilerplate
6. **Effect Tracking**: Pure functions with explicit side effects
7. **Specification Pattern**: Composable business rules
8. **Null Object**: Eliminate None checks
9. **Flyweight**: Memory-efficient config sharing
10. **Dataclass Transforms**: Custom DSL with type safety
11. **Generators**: Lazy, memory-efficient pipelines

This represents Python at its most sophisticated—leveraging 3.11-3.13 features with design patterns that most developers never encounter, creating a framework that's both powerful and elegant.