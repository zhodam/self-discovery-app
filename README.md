# self-discovery-app
personal development platform for self-discovery and personality exploration using AI-powered prompts"
git clone https://github.com/zhodam/self-discovery-app.git
cd self-discovery-app
cd self-discovery-app
npm init -y
npm install next@14 react@18 react-dom@18 next-auth@4 openai bcryptjs prisma @prisma/client typescript @types/react @types/node @types/react-dom
npm install --save-dev eslint eslint-config-next
mkdir -p src/app/{api/auth,auth/{login,register},dashboard,prompts}
mkdir -p src/components
mkdir -p src/lib
mkdir -p src/styles
mkdir -p prisma
{
  "name": "self-discovery-app",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "type-check": "tsc --noEmit"
  },
  "dependencies": {
    "next": "^14.0.0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "next-auth": "^4.24.0",
    "openai": "^4.24.0",
    "bcryptjs": "^2.4.3",
    "prisma": "^5.7.0",
    "@prisma/client": "^5.7.0"
  },
  "devDependencies": {
    "typescript": "^5.3.0",
    "@types/node": "^20.10.0",
    "@types/react": "^18.2.0",
    "@types/react-dom": "^18.2.0",
    "@types/bcryptjs": "^2.4.6",
    "eslint": "^8.54.0",
    "eslint-config-next": "^14.0.0"
  }
}{
  "compilerOptions": {
    "target": "es2020",
    "lib": ["es2020", "dom", "dom.iterable"],
    "jsx": "preserve",
    "module": "esnext",
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx"],
  "exclude": ["node_modules"]
}/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
  swcMinify: true,
}

module.exports = nextConfig
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your-secret-key-here-change-in-production
OPENAI_API_KEY=your-openai-api-key-here
DATABASE_URL=postgresql://user:password@localhost:5432/self_discovery_db
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
node_modules/
.next/
.env
.env.local
.env.development.local
.env.test.local
.env.production.local
*.pem
.DS_Store
*.log
.vscode/
.idea/
prisma/migrations/
coverage/
export interface Prompt {
  id: string
  text: string
  category: string
  description?: string
  difficulty?: 'beginner' | 'intermediate' | 'advanced'
}

export interface UserResponse {
  id: string
  userId: string
  promptId: string
  response: string
  aiAnalysis?: string
  createdAt: Date
}

export interface PersonalityInsight {
  id: string
  userId: string
  category: string
  insights: string
  relatedResponses: string[]
  createdAt: Date
}

export interface User {
  id: string
  email: string
  name: string
  password?: string
  createdAt: Date
  updatedAt: Date
}import { Prompt } from './types'

export const personalityPrompts: Prompt[] = [
  {
    id: '1',
    category: 'values',
    text: 'What are your core values? Describe 3-5 values that are most important to you and why.',
    description: 'Explore Your Core Values',
    difficulty: 'beginner'
  },
  {
    id: '2',
    category: 'values',
    text: 'How do your values influence the decisions you make in daily life?',
    description: 'Values in Action',
    difficulty: 'intermediate'
  },
  {
    id: '3',
    category: 'strengths',
    text: 'What are your greatest strengths? Provide specific examples of when you\'ve used them.',
    description: 'Identify Your Strengths',
    difficulty: 'beginner'
  },
  {
    id: '4',
    category: 'strengths',
    text: 'How can you leverage your strengths more effectively in your career and personal life?',
    description: 'Leveraging Strengths',
    difficulty: 'intermediate'
  },
  {
    id: '5',
    category: 'motivations',
    text: 'What truly motivates you? What makes you feel energized and engaged?',
    description: 'Discover Your Motivations',
    difficulty: 'beginner'
  },
  {
    id: '6',
    category: 'motivations',
    text: 'Reflect on a time when you felt completely in flow. What were you doing and why?',
    description: 'Flow State Reflection',
    difficulty: 'intermediate'
  },
  {
    id: '7',
    category: 'fears',
    text: 'What fears hold you back? What would you attempt if you weren\'t afraid?',
    description: 'Confront Your Fears',
    difficulty: 'intermediate'
  },
  {
    id: '8',
    category: 'fears',
    text: 'How have you overcome challenges or fears in the past? What did you learn?',
    description: 'Resilience and Growth',
    difficulty: 'advanced'
  },
  {
    id: '9',
    category: 'dreams',
    text: 'What are your biggest dreams and aspirations? Where do you see yourself in 5-10 years?',
    description: 'Your Future Vision',
    difficulty: 'intermediate'
  },
  {
    id: '10',
    category: 'dreams',
    text: 'What impact do you want to have on the world? How can you make that happen?',
    description: 'Your Legacy',
    difficulty: 'advanced'
  },
  {
    id: '11',
    category: 'relationships',
    text: 'How do you typically interact with others? What kind of relationships matter most to you?',
    description: 'Relationships and Connection',
    difficulty: 'beginner'
  },
  {
    id: '12',
    category: 'relationships',
    text: 'Describe a meaningful relationship in your life. What makes it special?',
    description: 'Meaningful Connections',
    difficulty: 'intermediate'
  }
]

export function getPromptsByCategory(category: string): Prompt[] {
  return personalityPrompts.filter(p => p.category === category)
}

export function getPromptById(id: string): Prompt | undefined {
  return personalityPrompts.find(p => p.id === id)
}import bcrypt from 'bcryptjs'

export async function hashPassword(password: string): Promise<string> {
  const salt = await bcrypt.genSalt(10)
  return bcrypt.hash(password, salt)
}

export async function verifyPassword(
  password: string,
  hashedPassword: string
): Promise<boolean> {
  return bcrypt.compare(password, hashedPassword)
}'use client'

import Link from 'next/link'
import { useSession, signOut } from 'next-auth/react'

export default function Navigation() {
  const { data: session } = useSession()

  return (
    <nav className="navbar">
      <div className="container nav-container">
        <Link href="/" className="logo">
          🌟 Self-Discovery
        </Link>
        <div className="nav-links">
          {session?.user ? (
            <>
              <Link href="/dashboard">Dashboard</Link>
              <Link href="/prompts">Explore</Link>
              <span className="user-info">{session.user.email}</span>
              <button 
                onClick={() => signOut()} 
                className="btn btn-secondary"
              >
                Sign Out
              </button>
            </>
          ) : (
            <>
              <Link href="/auth/login">Sign In</Link>
              <Link href="/auth/register">Register</Link>
            </>
          )}
        </div>
      </div>
    </nav>
  )
}'use client'

import { FormEvent, useState } from 'react'
import { signIn } from 'next-auth/react'
import { useRouter } from 'next/navigation'

interface AuthFormProps {
  type: 'login' | 'register'
}

export default function AuthForm({ type }: AuthFormProps) {
  const router = useRouter()
  const [email, setEmail] = useState('')
  const [password, setPassword] = useState('')
  const [name, setName] = useState('')
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState('')

  const handleSubmit = async (e: FormEvent) => {
    e.preventDefault()
    setLoading(true)
    setError('')

    try {
      if (type === 'register') {
        const response = await fetch('/api/auth/register', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ email, password, name }),
        })

        if (!response.ok) throw new Error('Registration failed')
        router.push('/auth/login')
      } else {
        const result = await signIn('credentials', {
          email,
          password,
          redirect: false,
        })
        if (result?.error) {
          setError('Invalid email or password')
        } else if (result?.ok) {
          router.push('/dashboard')
        }
      }
    } catch (err) {
      setError(err instanceof Error ? err.message : 'An error occurred')
    } finally {
      setLoading(false)
    }
  }

  return (
    <form onSubmit={handleSubmit} className="form-container">
      <h2>{type === 'login' ? 'Sign In' : 'Create Account'}</h2>
      {error && <div className="error-message">{error}</div>}
      {type === 'register' && (
        <div className="form-group">
          <label htmlFor="name">Full Name</label>
          <input
            id="name"
            type="text"
            value={name}
            onChange={(e) => setName(e.target.value)}
            required
          />
        </div>
      )}
      <div className="form-group">
        <label htmlFor="email">Email</label>
        <input
          id="email"
          type="email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
          required
        />
      </div>
      <div className="form-group">
        <label htmlFor="password">Password</label>
        <input
          id="password"
          type="password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          required
        />
      </div>
      <button 
        type="submit" 
        className="btn btn-primary"
        disabled={loading}
        style={{ width: '100%' }}
      >
        {loading ? 'Loading...' : type === 'login' ? 'Sign In' : 'Create Account'}
      </button>
      <p className="auth-link">
        {type === 'login' ? (
          <>Don't have an account? <a href="/auth/register">Register</a></>
        ) : (
          <>Already have an account? <a href="/auth/login">Sign In</a></>
        )}
      </p>
    </form>
  )
}'use client'

import { Prompt } from '@/lib/types'
import { useState } from 'react'

interface PromptCardProps {
  prompt: Prompt
  onSubmit: (response: string, aiAnalysis?: string) => Promise<void>
}

export default function PromptCard({ prompt, onSubmit }: PromptCardProps) {
  const [response, setResponse] = useState('')
  const [loading, setLoading] = useState(false)
  const [analysis, setAnalysis] = useState<string | null>(null)
  const [showAnalysis, setShowAnalysis] = useState(false)

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault()
    setLoading(true)

    try {
      const aiResponse = await fetch('/api/ai/analyze', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ 
          response, 
          prompt: prompt.text, 
          category: prompt.category 
        }),
      })

      if (aiResponse.ok) {
        const aiData = await aiResponse.json()
        setAnalysis(JSON.stringify(aiData, null, 2))
        setShowAnalysis(true)
      }

      await onSubmit(response, analysis)
      setResponse('')
    } catch (error) {
      console.error('Error submitting response:', error)
    } finally {
      setLoading(false)
    }
  }

  return (
    <div className="prompt-card card">
      <div className="prompt-header">
        <span className="category-badge">{prompt.category}</span>
        <h2>{prompt.description || 'Personal Reflection'}</h2>
      </div>
      <p className="prompt-text">{prompt.text}</p>
      <form onSubmit={handleSubmit}>
        <div className="form-group">
          <textarea
            value={response}
            onChange={(e) => setResponse(e.target.value)}
            placeholder="Share your thoughts here..."
            rows={6}
            required
          />
        </div>
        <button
          type="submit"
          className="btn btn-primary"
          disabled={loading || !response.trim()}
        >
          {loading ? 'Analyzing...' : 'Submit & Get Analysis'}
        </button>
      </form>
      {showAnalysis && analysis && (
        <div className="analysis-result">
          <h3>AI Analysis</h3>
          <pre>{analysis}</pre>
        </div>
      )}
    </div>
  )
}'use client'

import { useSession } from 'next-auth/react'
import { useRouter } from 'next/navigation'
import { useEffect, ReactNode } from 'react'

interface ProtectedRouteProps {
  children: ReactNode
}

export default function ProtectedRoute({ children }: ProtectedRouteProps) {
  const { data: session, status } = useSession()
  const router = useRouter()

  useEffect(() => {
    if (status === 'unauthenticated') {
      router.push('/auth/login')
    }
  }, [status, router])

  if (status === 'loading') {
    return <div className="loading">Loading...</div>
  }

  if (status === 'unauthenticated') {
    return null
  }

  return <>{children}</>
}import type { Metadata } from 'next'
import Navigation from '@/components/Navigation'
import { SessionProvider } from 'next-auth/react'
import '@/styles/globals.css'

export const metadata: Metadata = {
  title: 'Self-Discovery App',
  description: 'Explore your personality and identity through AI-powered prompts',
}

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en">
      <body>
        <SessionProvider>
          <Navigation />
          <main>{children}</main>
        </SessionProvider>
      </body>
    </html>
  )
}import Link from 'next/link'

export default function HomePage() {
  return (
    <div>
      <section className="hero">
        <div className="container">
          <h1>🌟 Welcome to Self-Discovery</h1>
          <p>Explore your personality, values, and dreams through AI-powered prompts</p>
          <div className="cta-buttons">
            <Link href="/auth/register" className="btn btn-primary">
              Get Started
            </Link>
            <Link href="/auth/login" className="btn btn-secondary">
              Sign In
            </Link>
          </div>
        </div>
      </section>
      <section className="features">
        <div className="container">
          <h2>Why Self-Discovery?</h2>
          <div className="features-grid">
            <div className="feature-card">
              <h3>🤖 AI-Powered Insights</h3>
              <p>Get personalized analysis of your responses using advanced AI</p>
            </div>
            <div className="feature-card">
              <h3>📝 Guided Prompts</h3>
              <p>Thoughtfully crafted questions to help you explore yourself deeply</p>
            </div>
            <div className="feature-card">
              <h3>💾 Track Progress</h3>
              <p>Save your responses and see patterns emerge over time</p>
            </div>
            <div className="feature-card">
              <h3>🎯 Personal Growth</h3>
              <p>Develop greater self-awareness and clarity about your life</p>
            </div>
          </div>
        </div>
      </section>
    </div>
  )
}import AuthForm from '@/components/AuthForm'

export default function LoginPage() {
  return (
    <div className="auth-page">
      <h1>Sign Into Self-Discovery</h1>
      <AuthForm type="login" />
    </div>
  )
}import AuthForm from '@/components/AuthForm'

export default function RegisterPage() {
  return (
    <div className="auth-page">
      <h1>Create Your Account</h1>
      <AuthForm type="register" />
    </div>
  )
}'use client'

import ProtectedRoute from '@/components/ProtectedRoute'
import PromptCard from '@/components/PromptCard'
import { personalityPrompts, getPromptsByCategory } from '@/lib/prompts'
import { useState } from 'react'

export default function PromptsPage() {
  const [selectedCategory, setSelectedCategory] = useState<string | null>(null)
  const categories = ['values', 'strengths', 'motivations', 'fears', 'dreams', 'relationships']
  const displayedPrompts = selectedCategory
    ? getPromptsByCategory(selectedCategory)
    : personalityPrompts

  const handleSubmit = async (response: string, aiAnalysis?: string) => {
    console.log('Response saved:', { response, aiAnalysis })
  }

  return (
    <ProtectedRoute>
      <div className="container" style={{ paddingTop: '40px' }}>
        <h1>Personality Exploration Prompts</h1>
        <div className="category-filter" style={{ marginBottom: '40px' }}>
          <button
            onClick={() => setSelectedCategory(null)}
            className={selectedCategory === null ? 'active' : ''}
          >
            All
          </button>
          {categories.map((cat) => (
            <button
              key={cat}
              onClick={() => setSelectedCategory(cat)}
              className={selectedCategory === cat ? 'active' : ''}
            >
              {cat.charAt(0).toUpperCase() + cat.slice(1)}
            </button>
          ))}
        </div>
        <div className="prompts-grid">
          {displayedPrompts.map((prompt) => (
            <PromptCard
              key={prompt.id}
              prompt={prompt}
              onSubmit={handleSubmit}
            />
          ))}
        </div>
      </div>
    </ProtectedRoute>
  )
}import NextAuth from 'next-auth'
import CredentialsProvider from 'next-auth/providers/credentials'

const handler = NextAuth({
  providers: [
    CredentialsProvider({
      name: 'Credentials',
      credentials: {
        email: { label: 'Email', type: 'email' },
        password: { label: 'Password', type: 'password' }
      },
      async authorize(credentials) {
        if (!credentials?.email || !credentials?.password) {
          throw new Error('Missing email or password')
        }
        
        // TODO: Replace with actual database query
        const user = {
          id: '1',
          email: credentials.email,
          name: 'User'
        }
        
        return user
      }
    })
  ],
  pages: {
    signIn: '/auth/login',
    error: '/auth/login'
  },
  secret: process.env.NEXTAUTH_SECRET,
  session: {
    strategy: 'jwt',
  },
})

export { handler as GET, handler as POST }
import { hashPassword } from '@/lib/auth'
import { NextRequest, NextResponse } from 'next/server'

export async function POST(request: NextRequest) {
  try {
    const { email, password, name } = await request.json()

    if (!email || !password || !name) {
      return NextResponse.json(
        { error: 'Missing required fields' },
        { status: 400 }
      )
    }

    // TODO: Replace with actual database operation
    const hashedPassword = await hashPassword(password)
    
    return NextResponse.json(
      { message: 'User registered successfully' },
      { status: 201 }
    )
  } catch (error) {
    return NextResponse.json(
      { error: 'Registration failed' },
      { status: 500 }
    )
  }
}import { NextRequest, NextResponse } from 'next/server'
import { getServerSession } from 'next-auth'

export async function POST(request: NextRequest) {
  try {
    const session = await getServerSession()
    
    if (!session?.user) {
      return NextResponse.json(
        { error: 'Unauthorized' },
        { status: 401 }
      )
    }

    const { response, prompt, category } = await request.json()

    if (!response || !prompt) {
      return NextResponse.json(
        { error: 'Missing required fields' },
        { status: 400 }
      )
    }

    // TODO: Integrate OpenAI API
    const analysis = {
      category,
      sentiment: 'positive',
      themes: ['growth', 'reflection'],
      insights: 'Your response shows deep self-awareness and thoughtfulness.',
      recommendations: ['Continue exploring these themes', 'Consider related prompts']
    }

    return NextResponse.json(analysis, { status: 200 })
  } catch (error) {
    return NextResponse.json(
      { error: 'Analysis failed' },
      { status: 500 }
    )
  }
}import { withAuth } from 'next-auth/middleware'

export const middleware = withAuth({
  callbacks: {
    authorized: ({ token }) => !!token,
  },
})

export const config = {
  matcher: [
    '/dashboard/:path*',
    '/prompts/:path*',
    '/api/protected/:path*',
  ],
}generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id        String     @id @default(cuid())
  email     String     @unique
  name      String?
  password  String
  responses UserResponse[]
  insights  PersonalityInsight[]
  createdAt DateTime   @default(now())
  updatedAt DateTime   @updatedAt
}

model UserResponse {
  id        String     @id @default(cuid())
  userId    String
  user      User       @relation(fields: [userId], references: [id], onDelete: Cascade)
  promptId  String
  response  String     @db.Text
  aiAnalysis String?   @db.Text
  category  String
  createdAt DateTime   @default(now())
  updatedAt DateTime   @updatedAt

  @@index([userId])
  @@index([category])
}

model PersonalityInsight {
  id        String     @id @default(cuid())
  userId    String
  user      User       @relation(fields: [userId], references: [id], onDelete: Cascade)
  category  String
  insights  String     @db.Text
  themes    String[]
  createdAt DateTime   @default(now())
  updatedAt DateTime   @updatedAt

  @@index([userId])
  @@index([category])
}npm install
npx prisma migrate dev --name init
npm run dev
git add .
git commit -m "Initial commit: Full Next.js + TypeScript scaffold with authentication and AI integration"
git push origin main
