---
name: ai-clean-architecture
description: >
  BỘ QUY CHUẨN BẮT BUỘC cho AI Agent khi thiết kế và triển khai
  AI Feature-based Clean Architecture bằng Python và FastAPI.
  PHẢI kích hoạt skill này khi: khởi tạo project Python/FastAPI mới,
  thêm feature mới vào hệ thống hiện có, refactor code cũ sang Clean Architecture,
  thiết kế Use Cases / Domain Entities / Repository, cài đặt Dependency Injection,
  viết tests cho các layer, cấu hình LLM/RAG/Agent layer, hoặc bất kỳ lúc nào
  user đề cập đến "clean architecture", "feature-based", "use case", "repository pattern",
  hay cấu trúc thư mục cho AI backend Python.
---

# AI Feature-based Clean Architecture

> **CRITICAL SYSTEM INSTRUCTIONS** — Tài liệu này là **BỘ QUY TẮC KIẾN TRÚC ÉP BUỘC**.
> Mọi đề xuất code đi ngược lại cấu trúc dưới đây đều bị coi là **FAILED**.
> Trước khi viết bất kỳ dòng code nào, BẮT BUỘC đối chiếu checklist sau:

## ✅ Pre-flight Checklist (Tự kiểm tra trước khi viết code)

- [ ] File nằm đúng layer không? (`domain/` → không có infra import)
- [ ] UseCase dùng `@dataclass` và không có `_private_method()`?
- [ ] Tất cả external dependency đi qua Interface ở `domain/interfaces/`?
- [ ] Logger dùng `from src.core.logging import logger`?
- [ ] Package manager dùng `uv`?
- [ ] Google Docstring bằng Tiếng Việt đầy đủ?
- [ ] Exception là typed domain exception, không phải `ValueError` thô?

---

## Tổng quan Kiến trúc (Clean Architecture Overview)

**Quy tắc duy nhất: Dependencies phải trỏ vào trong.**
Lớp bên trong tuyệt đối không được import lớp bên ngoài.

```
┌──────────────────────────────────────────────────┐
│  LAYER 4: Presentation  (FastAPI Routers, DI)    │
│  ┌────────────────────────────────────────────┐  │
│  │  LAYER 3: Infrastructure  (MongoDB, Redis) │  │
│  │  ┌──────────────────────────────────────┐  │  │
│  │  │  LAYER 2: Application  (Use Cases)   │  │  │
│  │  │  ┌────────────────────────────────┐  │  │  │
│  │  │  │  LAYER 1: Domain  (Core)       │  │  │  │
│  │  │  │  Entities · Interfaces · VOs   │  │  │  │
│  │  │  └────────────────────────────────┘  │  │  │
│  │  └──────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────┘
                  + LAYER 5: AI  (agents, rag, providers)
```

---

## Layer 1 — Domain (Core)

Lõi của ứng dụng. **Tuyệt đối không import** FastAPI, MongoDB, LangChain, OpenAI. Chỉ Python thuần + `dataclass` + Pydantic nhẹ.

Chứa: **Entities**, **Value Objects**, **Interfaces** (Repositories, Services), **Domain Exceptions**.

```python
# src/features/user/domain/entities/user_entity.py
"""Định nghĩa thực thể người dùng cốt lõi."""
from dataclasses import dataclass
from datetime import datetime


@dataclass
class UserEntity:
    """Thực thể đại diện cho người dùng trong hệ thống.

    Attributes:
        id (str): Định danh duy nhất.
        email (str): Địa chỉ email.
        name (str): Tên hiển thị.
        password_hash (str): Mật khẩu đã mã hoá.
        created_at (datetime): Thời điểm tạo tài khoản.
    """
    id: str
    email: str
    name: str
    password_hash: str
    created_at: datetime

    def verify_password(self, hasher_service, raw_password: str) -> bool:
        """Xác thực mật khẩu người dùng nhập vào.

        Args:
            hasher_service: Service chịu trách nhiệm hashing (injected).
            raw_password (str): Mật khẩu chưa mã hoá.

        Returns:
            bool: True nếu khớp.
        """
        return hasher_service.verify(raw_password, self.password_hash)
```

```python
# src/features/user/domain/exceptions.py
"""Typed domain exceptions — KHÔNG dùng ValueError thô."""


class UserAlreadyExistsError(Exception):
    """Raise khi email đã tồn tại trong hệ thống."""
    def __init__(self, email: str) -> None:
        super().__init__(f"Email '{email}' đã tồn tại.")
        self.email = email


class UserNotFoundError(Exception):
    """Raise khi không tìm thấy người dùng theo điều kiện cho trước."""
```

```python
# src/features/user/domain/interfaces/user_repository.py
"""Interface chuẩn cho Repository người dùng."""
import abc
from typing import Optional
from src.features.user.domain.entities.user_entity import UserEntity


class IUserRepository(abc.ABC):
    """Quy định chuẩn kết nối lưu trữ người dùng."""

    @abc.abstractmethod
    async def find_by_email(self, email: str) -> Optional[UserEntity]:
        """Tìm người dùng theo email."""
        ...

    @abc.abstractmethod
    async def save(self, user: UserEntity) -> None:
        """Lưu mới thông tin người dùng."""
        ...
```

---

## Layer 2 — Application (Use Cases)

Use Case **BẮT BUỘC** chia thành: **Command** (input) + **UseCase Class** (orchestration).

| Quy tắc Thin Orchestrator | Bắt buộc |
|---|---|
| `@dataclass` cho cả Command và UseCase | ✅ |
| `execute()` chỉ gọi method trên injected fields | ✅ |
| Không có `_private_method()` trong UseCase | ✅ |
| Không `json.loads` / dict thô trong UseCase | ✅ |
| Dùng typed domain exceptions, không `raise ValueError` | ✅ |
| `from src.core.logging import logger` | ✅ |

```python
# src/features/user/application/use_cases/register_user.py
"""Use Case điều phối logic đăng ký tài khoản người dùng."""
from dataclasses import dataclass
from datetime import datetime, timezone
from uuid import uuid4

from src.features.user.domain.entities.user_entity import UserEntity
from src.features.user.domain.exceptions import UserAlreadyExistsError
from src.features.user.domain.interfaces.user_repository import IUserRepository
from src.features.user.domain.interfaces.password_hasher import IPasswordHasher
from src.core.logging import logger


@dataclass
class RegisterUserCommand:
    """Input payload cho Use Case đăng ký.

    Attributes:
        email (str): Địa chỉ email bắt buộc.
        name (str): Tên người dùng.
        password (str): Mật khẩu cần được bảo mật.
    """
    email: str
    name: str
    password: str


@dataclass
class RegisterUserUseCase:
    """Điều phối nghiệp vụ tạo mới tài khoản (Thin Orchestrator).

    Attributes:
        user_repo (IUserRepository): Interface kết nối db.
        password_hasher (IPasswordHasher): Interface service băm mật khẩu.
    """
    user_repo: IUserRepository
    password_hasher: IPasswordHasher

    async def execute(self, command: RegisterUserCommand) -> UserEntity:
        """Điều phối luồng tạo người dùng.

        Args:
            command (RegisterUserCommand): Payload từ controller.

        Raises:
            UserAlreadyExistsError: Nếu email đã tồn tại.

        Returns:
            UserEntity: Entity người dùng đã khởi tạo.
        """
        logger.info(f"[RegisterUser] Bắt đầu đăng ký email={command.email}")

        if await self.user_repo.find_by_email(command.email):
            raise UserAlreadyExistsError(command.email)

        new_user = UserEntity(
            id=str(uuid4()),
            email=command.email,
            name=command.name,
            password_hash=self.password_hasher.hash(command.password),
            created_at=datetime.now(timezone.utc),
        )
        await self.user_repo.save(new_user)
        logger.info(f"[RegisterUser] Đăng ký thành công user_id={new_user.id}")
        return new_user
```

---

## Layer 3 — Infrastructure

Hiện thực (Implementation) các Interfaces ở Domain. Chứa: DB adapters, mappers, external API clients.

```python
# src/features/user/infrastructure/repositories/mongo_user_repository.py
"""Hiện thực Repository sử dụng MongoDB Motor."""
from typing import Optional
from src.features.user.domain.entities.user_entity import UserEntity
from src.features.user.domain.interfaces.user_repository import IUserRepository
from src.features.user.infrastructure.mappers.user_mapper import UserMapper


class MongoUserRepository(IUserRepository):
    """Kết nối MongoDB cho dữ liệu người dùng."""

    def __init__(self, db_client) -> None:
        """Khởi tạo với Motor client.

        Args:
            db_client: AsyncIOMotorClient đã cấu hình.
        """
        self.collection = db_client["app_db"]["users"]

    async def find_by_email(self, email: str) -> Optional[UserEntity]:
        """Tìm người dùng theo email từ MongoDB."""
        doc = await self.collection.find_one({"email": email})
        return UserMapper.to_entity(doc) if doc else None

    async def save(self, user: UserEntity) -> None:
        """Lưu entity người dùng vào MongoDB."""
        await self.collection.insert_one(UserMapper.to_document(user))
```

```python
# src/features/user/infrastructure/mappers/user_mapper.py
"""Mapper chuyển đổi giữa UserEntity và MongoDB document."""
from src.features.user.domain.entities.user_entity import UserEntity


class UserMapper:
    """Tách biệt hoàn toàn model DB khỏi Domain Entity."""

    @staticmethod
    def to_entity(doc: dict) -> UserEntity:
        """Chuyển MongoDB document → UserEntity."""
        return UserEntity(
            id=str(doc["_id"]),
            email=doc["email"],
            name=doc["name"],
            password_hash=doc["password_hash"],
            created_at=doc["created_at"],
        )

    @staticmethod
    def to_document(user: UserEntity) -> dict:
        """Chuyển UserEntity → MongoDB document."""
        return {
            "_id": user.id,
            "email": user.email,
            "name": user.name,
            "password_hash": user.password_hash,
            "created_at": user.created_at,
        }
```

---

## Layer 4 — Presentation (Controllers, Presenters, DI)

Tiếp xúc với HTTP. Gồm `controllers/` (routers), `presenters/` (Pydantic schemas), `di_container.py`.

```python
# src/features/user/presentation/presenters/http_user_presenter.py
"""Pydantic schemas cho User API."""
from pydantic import BaseModel, EmailStr


class RegisterUserRequest(BaseModel):
    """Dữ liệu đầu vào từ Client."""
    email: EmailStr
    name: str
    password: str


class UserResponse(BaseModel):
    """Dữ liệu trả về, ẩn các field nhạy cảm."""
    id: str
    email: str
    name: str
```

```python
# src/features/user/presentation/di_container.py
"""Dependency Injection Container — dùng dependency-injector."""
from dependency_injector import containers, providers
from motor.motor_asyncio import AsyncIOMotorClient
from src.core.config import settings
from src.core.security import PasswordHasherService
from src.features.user.application.use_cases.register_user import RegisterUserUseCase
from src.features.user.infrastructure.repositories.mongo_user_repository import MongoUserRepository


class UserContainer(containers.DeclarativeContainer):
    """Container tiêm phụ thuộc cho User feature."""

    db_client = providers.Singleton(AsyncIOMotorClient, settings.MONGO_URI)
    user_repository = providers.Singleton(MongoUserRepository, db_client=db_client)
    password_hasher = providers.Singleton(PasswordHasherService)
    register_use_case = providers.Factory(
        RegisterUserUseCase,
        user_repo=user_repository,
        password_hasher=password_hasher,
    )
```

```python
# src/features/user/presentation/controllers/http_user_controller.py
"""Router FastAPI cho User API."""
from dependency_injector.wiring import inject, Provide
from fastapi import APIRouter, Depends, HTTPException, status
from src.features.user.application.use_cases.register_user import RegisterUserCommand, RegisterUserUseCase
from src.features.user.domain.exceptions import UserAlreadyExistsError
from src.features.user.presentation.di_container import UserContainer
from src.features.user.presentation.presenters.http_user_presenter import RegisterUserRequest, UserResponse

router = APIRouter(prefix="/users", tags=["Users"])


@router.post("/", response_model=UserResponse, status_code=status.HTTP_201_CREATED)
@inject
async def register(
    request: RegisterUserRequest,
    use_case: RegisterUserUseCase = Depends(Provide[UserContainer.register_use_case]),
):
    """Endpoint tạo mới User: parse → command → use case → response."""
    try:
        user = await use_case.execute(
            RegisterUserCommand(email=request.email, name=request.name, password=request.password)
        )
        return UserResponse(id=user.id, email=user.email, name=user.name)
    except UserAlreadyExistsError as e:
        raise HTTPException(status_code=status.HTTP_409_CONFLICT, detail=str(e))
```

---

## Layer 5 — AI (Chuyên biệt cho AI/LLM)

Đặt bên trong feature, tách biệt hoàn toàn khỏi Application và Infrastructure.

```
features/<tên_feature>/ai/
├── agents/
│   ├── langgraph/      # graph.py, nodes.py, state.py  (stateful workflow)
│   └── langchain/      # agent.py, middleware.py
├── rag/
│   ├── vector_stores/  # langchain_qdrant_store.py  (IVectorStore ở domain/interfaces/)
│   ├── embeddings/     # langchain_openai_embeddings.py
│   ├── chunkers/       # langchain_semantic_chunker.py
│   └── retrievers/     # langchain_semantic_retriever.py
├── models/             # loader.py, predictor.py  (scikit-learn, ONNX, PyTorch)
└── providers/          # Khởi tạo LLM client, prompts, schemas — chỉ I/O thuần
```

**Quy tắc Naming:** tất cả file trong `rag/` phải có **tiền tố framework** (VD: `langchain_`, `custom_`).
**Model weights** (`.pkl`, `.onnx`) lưu ở `artifacts/<model_name>/` ngoài root, **không** vào `src/`.
**Interface** cho Vector Store / Embedder định nghĩa ở `domain/interfaces/`, không ở `ai/`.

---

## Cấu Trúc Thư Mục Chuẩn

```text
project_root/
├── src/
│   ├── core/
│   │   ├── config.py          # pydantic-settings — xem bên dưới
│   │   ├── logging.py         # Loguru singleton
│   │   └── security.py        # PasswordHasherService
│   ├── features/
│   │   └── <feature_name>/
│   │       ├── domain/        # Layer 1: entities/, interfaces/, exceptions.py
│   │       ├── application/   # Layer 2: use_cases/
│   │       ├── infrastructure/ # Layer 3: repositories/, mappers/
│   │       ├── presentation/  # Layer 4: controllers/, presenters/, di_container.py
│   │       └── ai/            # Layer 5: agents/, rag/, models/, providers/
│   └── shared/                # Exceptions chung, utils, base classes xài nhiều feature
├── tests/                     # Mirror cấu trúc src/ (xem Testing Strategy bên dưới)
├── artifacts/                 # [.gitignore] model weights
├── pyproject.toml
└── docker-compose.yml
```

### `shared/` — Module Dùng Chung

Chứa code cần tái sử dụng **qua nhiều feature**. Ví dụ:

```
src/shared/
├── exceptions/
│   └── base_exceptions.py   # BaseAppError, NotFoundError, ValidationError
├── value_objects/
│   └── pagination.py        # PaginationParams value object
└── utils/
    └── datetime_utils.py
```

**Quy tắc:** `shared/` chỉ được import bởi các layer. `shared/` **không được** import từ bất kỳ feature cụ thể nào.

---

## Cấu Hình Tập Trung (`core/`)

### `core/config.py` — pydantic-settings

```python
# src/core/config.py
"""Cấu hình ứng dụng — đọc từ .env qua pydantic-settings."""
from pydantic_settings import BaseSettings, SettingsConfigDict


class AppSettings(BaseSettings):
    """Tất cả biến môi trường được validate tự động khi khởi động.

    Attributes:
        MONGO_URI (str): Connection string MongoDB.
        SECRET_KEY (str): Khoá bí mật cho JWT.
        LOG_LEVEL (str): Mức log (INFO, DEBUG...).
    """
    MONGO_URI: str
    SECRET_KEY: str
    LOG_LEVEL: str = "INFO"

    model_config = SettingsConfigDict(env_file=".env", env_file_encoding="utf-8")


settings = AppSettings()  # Singleton — import trực tiếp ở mọi module
```

### `core/logging.py` — Loguru Singleton

```python
# src/core/logging.py
"""Cấu hình Loguru tập trung. Mọi module chỉ import từ đây."""
import sys
from loguru import logger
from src.core.config import settings


def setup_logging() -> None:
    """Khởi tạo sink và format. Chỉ gọi một lần khi import."""
    logger.remove()
    logger.add(
        sys.stderr,
        level=settings.LOG_LEVEL,
        format="<green>{time:YYYY-MM-DD HH:mm:ss}</green> | <level>{level: <8}</level> | <cyan>{name}</cyan>:<cyan>{line}</cyan> - {message}",
        colorize=True,
    )


setup_logging()
# Dùng: from src.core.logging import logger  ← không cần truyền __name__
```

---

## Dependency Injection

**BẮT BUỘC** dùng `dependency-injector`. Không dùng DI thủ công hay `@lru_cache`.

- `providers.Singleton` → DB clients, Repositories, Services (tạo 1 lần)
- `providers.Factory` → Use Cases (tạo mới mỗi request)

Wire container vào FastAPI app khi khởi động:

```python
# src/main.py
from fastapi import FastAPI
from src.features.user.presentation.di_container import UserContainer
from src.features.user.presentation.controllers import http_user_controller

app = FastAPI()
container = UserContainer()
container.wire(modules=[http_user_controller])
app.container = container
app.include_router(http_user_controller.router)
```

---

## Chiến Lược Kiểm Thử (Testing Strategy)

### Cấu trúc — mirror `src/`

```text
tests/
├── features/
│   └── user/
│       ├── domain/
│       │   └── test_user_entity.py         # Không mock, không async
│       └── application/use_cases/
│           └── test_register_user.py       # Mock tất cả interfaces
├── conftest.py
└── __init__.py
```

### Naming Convention

| Element | Pattern | Ví dụ |
|---|---|---|
| File | `test_<ten_file_src>.py` | `test_register_user.py` |
| Function | `test_<what>_when_<condition>_should_<result>` | `test_execute_when_email_exists_should_raise` |
| Fixture | Danh từ rõ nghĩa | `mock_user_repo`, `valid_command` |

### UseCase Test — Pattern Chuẩn (AAA + Mock Interfaces)

```python
# tests/features/user/application/use_cases/test_register_user.py
import pytest
from unittest.mock import AsyncMock, MagicMock
from src.features.user.application.use_cases.register_user import RegisterUserCommand, RegisterUserUseCase
from src.features.user.domain.exceptions import UserAlreadyExistsError


@pytest.fixture
def mock_user_repo() -> AsyncMock:
    return AsyncMock()

@pytest.fixture
def mock_hasher() -> MagicMock:
    m = MagicMock()
    m.hash.return_value = "hashed_pw"
    return m

@pytest.fixture
def use_case(mock_user_repo, mock_hasher) -> RegisterUserUseCase:
    return RegisterUserUseCase(user_repo=mock_user_repo, password_hasher=mock_hasher)

@pytest.fixture
def valid_command() -> RegisterUserCommand:
    return RegisterUserCommand(email="test@ai.com", name="AI User", password="123")


@pytest.mark.asyncio
async def test_execute_when_email_is_new_should_save_and_return_user(use_case, mock_user_repo, valid_command):
    """Happy path: email mới → tạo user thành công."""
    mock_user_repo.find_by_email.return_value = None
    result = await use_case.execute(valid_command)
    assert result.email == valid_command.email
    mock_user_repo.save.assert_called_once()


@pytest.mark.asyncio
async def test_execute_when_email_exists_should_raise_domain_exception(use_case, mock_user_repo, valid_command):
    """Sad path: email đã tồn tại → raise UserAlreadyExistsError."""
    mock_user_repo.find_by_email.return_value = object()
    with pytest.raises(UserAlreadyExistsError):
        await use_case.execute(valid_command)
    mock_user_repo.save.assert_not_called()
```

### Ba Loại Test Bắt Buộc

| Loại | Scope | Mock | Marker |
|---|---|---|---|
| **Domain Test** | Entities, Value Objects | Không | — |
| **UseCase Test** | Application orchestration | Tất cả interfaces | — |
| **Integration Test** | Infrastructure (Repository thật) | Không | `@pytest.mark.integration` |

---

## Anti-Patterns Cần Né Tránh

| ❌ SAI | ✅ ĐÚNG |
|---|---|
| Logic DB/LLM trong `@router.post` | Chuyển vào UseCase hoặc Domain |
| Import `pymongo` trong `user_entity.py` | Entity chỉ Python thuần; DB model ở `infrastructure/mappers/` |
| `UserEntity` không có hành vi nào | Tích hợp validation/state logic vào Entity |
| `_private_method()` trong UseCase | Đẩy logic phức tạp vào Infrastructure service |
| `raise ValueError("email exists")` | `raise UserAlreadyExistsError(email)` |
| `from loguru import logger` trong module | `from src.core.logging import logger` |
| `pip install` hay `poetry add` | `uv add <package>` |

---

## Quản lý Thư Viện với `uv`

```bash
uv init --app          # Tạo pyproject.toml
uv venv                # Tạo .venv
uv add fastapi uvicorn pydantic pydantic-settings dependency-injector motor loguru
uv run fastapi dev     # Chạy dev server
uv run pytest          # Chạy tests
```
