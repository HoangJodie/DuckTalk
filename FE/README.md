src/
│── api/                 # API client + service
│   ├── axiosClient.ts    # Base Axios + interceptor
│   ├── authApi.ts        # Auth API
│   ├── chatApi.ts        # Chat API
│   └── userApi.ts        # User/Profile API
│
│── assets/              # Ảnh, icon, fonts
│
│── components/          # UI components dùng lại nhiều nơi
│   ├── ui/              # shadcn/ui wrapped components
│   │   ├── Button.tsx
│   │   ├── Input.tsx
│   │   ├── Modal.tsx
│   │   └── Avatar.tsx
│   ├── layout/          # Navbar, Sidebar (tái sử dụng nhiều feature)
│   └── common/          # Component nhỏ (Spinner, EmptyState)
│
│── features/            # Mỗi feature = 1 domain riêng
│   ├── auth/            # Đăng nhập/Đăng ký
│   │   ├── components/   # LoginForm, RegisterForm
│   │   ├── store/        # authSlice
│   │   ├── hooks/        # useAuth
│   │   ├── api.ts        # gọi authApi
│   │   └── types.ts
│   │
│   ├── chat/            # Nhắn tin
│   │   ├── components/   # ChatBubble, ChatList, ChatInput
│   │   ├── store/        # chatSlice
│   │   ├── hooks/        # useChat, useSocket
│   │   ├── api.ts        # gọi chatApi
│   │   └── types.ts
│   │
│   ├── contacts/        # Danh bạ
│   │   ├── components/   # ContactList, AddContactModal
│   │   ├── store/        # contactsSlice
│   │   ├── api.ts
│   │   └── types.ts
│   │
│   └── notifications/   # Thông báo real-time
│       ├── components/   # NotificationList, Toasts
│       ├── store/        # notificationsSlice
│       ├── api.ts
│       └── types.ts
│
│── hooks/               # Custom hooks dùng chung toàn app
│   ├── useAuth.ts
│   ├── useDebounce.ts
│   ├── useLocalStorage.ts
│   └── useTheme.ts
│
│── layouts/             # Layouts tổng quát
│   ├── MainLayout.tsx    # Chat UI với sidebar
│   └── AuthLayout.tsx    # Layout cho login/register
│
│── pages/               # Entry cho routing
│   ├── LoginPage.tsx
│   ├── RegisterPage.tsx
│   ├── ChatPage.tsx
│   ├── ProfilePage.tsx
│   └── SettingsPage.tsx
│
│── providers/           # Context toàn cục
│   ├── AuthProvider.tsx
│   ├── SocketProvider.tsx
│   └── ThemeProvider.tsx
│
│── routes/              # Cấu hình routing
│   ├── index.tsx
│   └── ProtectedRoute.tsx
│
│── store/               # Redux/Zustand global
│   ├── index.ts          # configureStore
│   └── appSlice.ts       # theme, global state
│
│── styles/              # CSS global
│   ├── global.css
│   └── tailwind.css
│
│── utils/               # Helper + constants
│   ├── formatDate.ts
│   ├── storage.ts
│   ├── validators.ts
│   └── constants.ts
│
│── App.tsx
│── main.tsx


📦 Thư viện ngoài tích hợp

UI / Styling

tailwindcss + shadcn/ui (Button, Input, Modal, Dropdown, Avatar, Toast...)

framer-motion (animation)

lucide-react (icons)

State management

@reduxjs/toolkit + react-redux (state global + slice cho từng feature)

(hoặc zustand nếu thích gọn nhẹ)

Networking

axios (REST API client)

@tanstack/react-query (caching + query state)

socket.io-client (real-time chat)

Form / Validation

react-hook-form + zod (validate form login, register, send message)

Utilities

date-fns (format thời gian tin nhắn)

clsx + tailwind-variants (quản lý class tailwind gọn gàng)

🔄 Ai dùng cái gì?

Features → sử dụng components/ui, api/, hooks/, utils/.

Pages → gọi features và wrap bằng layouts.

Providers → cung cấp context cho toàn app (Auth, Socket, Theme).

Store → gom slice của các feature.

Routes → điều hướng giữa các pages.

👉 Với structure này:

shadcn/ui chỉ cần custom 1 lần trong components/ui/, sau đó mọi feature đều dùng.

SocketProvider quản lý socket connection → features/chat và features/notifications chỉ việc gọi context.

Redux chia slice theo feature → code rõ ràng, dễ scale.