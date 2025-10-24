# Discord Clone

A full-stack Discord clone built with Next.js 13, featuring real-time messaging, voice/video calls, server management, and more.

## 🚀 Features

- **Real-time Messaging**: Socket.io powered chat with instant message delivery
- **Voice & Video Calls**: LiveKit integration for high-quality audio/video communication
- **Server Management**: Create, join, and manage Discord-like servers
- **Channel System**: Text, audio, and video channels
- **Direct Messages**: Private conversations between users
- **File Uploads**: Upload and share files using UploadThing
- **Authentication**: Secure authentication with Clerk
- **Responsive Design**: Mobile-friendly interface with dark/light themes
- **Real-time Status**: Online/offline user status indicators

## 🛠️ Tech Stack

### Frontend
- **Next.js 13** - React framework with App Router
- **TypeScript** - Type-safe development
- **Tailwind CSS** - Utility-first CSS framework
- **Radix UI** - Accessible component primitives
- **Lucide React** - Beautiful icons
- **React Hook Form** - Form handling
- **Zod** - Schema validation
- **Zustand** - State management
- **React Query** - Server state management

### Backend
- **Prisma** - Database ORM
- **MySQL** - Database
- **Socket.io** - Real-time communication
- **LiveKit** - Voice/video calling
- **UploadThing** - File upload service
- **Clerk** - Authentication

### Additional Libraries
- **Emoji Mart** - Emoji picker
- **Date-fns** - Date utilities
- **UUID** - Unique identifier generation
- **Axios** - HTTP client
- **React Dropzone** - File drag & drop

## 📋 Prerequisites

Before running this project, make sure you have:

- Node.js 18+ installed
- MySQL database
- Clerk account for authentication
- UploadThing account for file uploads
- LiveKit account for voice/video calls

## 🔧 Environment Variables

Create a `.env.local` file in the root directory with the following variables:

```env
# Database
DATABASE_URL="mysql://username:password@localhost:3306/discord_clone"

# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/

# UploadThing
UPLOADTHING_SECRET=your_uploadthing_secret
UPLOADTHING_APP_ID=your_uploadthing_app_id

# LiveKit
LIVEKIT_API_KEY=your_livekit_api_key
LIVEKIT_API_SECRET=your_livekit_api_secret
NEXT_PUBLIC_LIVEKIT_URL=your_livekit_url

# Socket.io
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone <repository-url>
cd discord-project-master
```

### 2. Install Dependencies

```bash
npm install
# or
yarn install
# or
pnpm install
```

### 3. Set Up Database

1. Create a MySQL database
2. Update the `DATABASE_URL` in your `.env.local` file
3. Run Prisma migrations:

```bash
npx prisma generate
npx prisma db push
```

### 4. Configure Services

#### Clerk Authentication
1. Create a Clerk account at [clerk.com](https://clerk.com)
2. Create a new application
3. Copy the publishable key and secret key to your `.env.local`

#### UploadThing
1. Create an account at [uploadthing.com](https://uploadthing.com)
2. Create a new app
3. Copy the secret and app ID to your `.env.local`

#### LiveKit
1. Create an account at [livekit.io](https://livekit.io)
2. Create a new project
3. Copy the API key, secret, and URL to your `.env.local`

### 5. Run the Development Server

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## 📁 Project Structure

```
discord-project-master/
├── app/                          # Next.js App Router
│   ├── (auth)/                   # Authentication routes
│   │   ├── (routes)/
│   │   │   ├── sign-in/          # Sign-in page
│   │   │   └── sign-up/          # Sign-up page
│   │   └── layout.tsx
│   ├── (main)/                   # Main application routes
│   │   ├── (routes)/
│   │   │   └── servers/          # Server management
│   │   │       └── [serverId]/   # Dynamic server routes
│   │   └── layout.tsx
│   ├── api/                      # API routes
│   │   ├── channels/             # Channel API
│   │   ├── messages/             # Message API
│   │   ├── servers/              # Server API
│   │   ├── members/              # Member API
│   │   ├── direct-messages/      # DM API
│   │   ├── livekit/              # LiveKit integration
│   │   └── uploadthing/          # File upload API
│   └── globals.css               # Global styles
├── components/                    # Reusable components
│   ├── chat/                     # Chat components
│   ├── modal/                    # Modal components
│   ├── navigation/               # Navigation components
│   ├── server/                   # Server components
│   ├── ui/                       # UI components (shadcn/ui)
│   └── provider/                 # Context providers
├── hooks/                        # Custom React hooks
├── lib/                          # Utility functions
├── pages/api/socket/             # Socket.io API
├── prisma/                       # Database schema
│   └── schema.prisma
└── types.ts                      # TypeScript type definitions
```

## 🗄️ Database Schema

The application uses the following main entities:

- **Profile**: User profiles with authentication data
- **Server**: Discord-like servers
- **Member**: Server membership with roles (ADMIN, MODERATOR, GUEST)
- **Channel**: Text, audio, and video channels within servers
- **Message**: Messages in channels
- **Conversation**: Direct message conversations
- **DirectMessage**: Private messages between users

## 🔐 Authentication

Authentication is handled by Clerk with the following features:

- Social login (Google, GitHub, etc.)
- Email/password authentication
- Protected routes with middleware
- User profile management
- Session management

## 🎨 UI Components

The project uses shadcn/ui components with the following configuration:

- **Base Color**: Stone
- **CSS Variables**: Enabled
- **RSC**: React Server Components support
- **TypeScript**: Full TypeScript support

## 📱 Responsive Design

The application is fully responsive with:

- Mobile-first design approach
- Collapsible navigation on mobile
- Touch-friendly interactions
- Optimized layouts for all screen sizes

## 🚀 Deployment

### Vercel (Recommended)

1. Push your code to GitHub
2. Connect your repository to Vercel
3. Add all environment variables in Vercel dashboard
4. Deploy automatically

### Other Platforms

The application can be deployed to any platform that supports Next.js:

- Netlify
- Railway
- DigitalOcean App Platform
- AWS Amplify

## 🧪 Development

### Available Scripts

```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run start        # Start production server
npm run lint         # Run ESLint
```

### Database Management

```bash
npx prisma studio    # Open Prisma Studio
npx prisma generate  # Generate Prisma client
npx prisma db push   # Push schema changes
npx prisma migrate   # Create and run migrations
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- [Next.js](https://nextjs.org/) - The React framework
- [Clerk](https://clerk.com/) - Authentication
- [Prisma](https://prisma.io/) - Database ORM
- [LiveKit](https://livekit.io/) - Voice/Video infrastructure
- [UploadThing](https://uploadthing.com/) - File upload service
- [shadcn/ui](https://ui.shadcn.com/) - UI components
