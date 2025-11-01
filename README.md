# Windsurf Blog

A modern blogging platform built with Next.js, TypeScript, and Tailwind CSS.

## Features

- 📝 Rich text editor with image support
- 👤 User authentication and profiles
- 💬 Comments and likes on blog posts
- 🔍 Search functionality
- 📱 Responsive design
- 🎨 Customizable themes

## Prerequisites

- Node.js 16.8 or later
- npm or yarn
- MongoDB database (local or Atlas)

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/windsurf-blog.git
   cd windsurf-blog
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn
   ```

3. **Set up environment variables**
   Create a `.env.local` file in the root directory and add the following:
   ```env
   MONGODB_URI=your_mongodb_connection_string
   NEXTAUTH_SECRET=your_nextauth_secret
   NEXTAUTH_URL=http://localhost:3000
   ```

4. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

5. **Open [http://localhost:3000](http://localhost:3000)** in your browser to see the result.

## Project Structure

```
windsurf-blog/
├── src/
│   ├── app/                  # App router
│   ├── components/           # Reusable components
│   ├── lib/                  # Utility functions
│   ├── models/               # Database models
│   ├── styles/               # Global styles
│   └── types/                # TypeScript types
├── public/                   # Static files
└── tests/                    # Test files
```

## Tech Stack

- **Frontend**: Next.js 14, React 18, TypeScript, Tailwind CSS
- **Backend**: Next.js API Routes
- **Database**: MongoDB with Mongoose
- **Authentication**: NextAuth.js
- **Rich Text Editor**: Tiptap
- **Form Handling**: React Hook Form with Zod
- **UI Components**: Headless UI, Heroicons
- **Styling**: Tailwind CSS with custom theming

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
