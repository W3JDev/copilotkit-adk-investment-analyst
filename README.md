# CopilotKit ADK Investment Analyst

A powerful AI-powered investment analysis application built with CopilotKit, Google's ADK (Agent Development Kit), and Next.js.

## 🚀 Features

- **AI Investment Analyst** - Powered by Google's ADK and Gemini AI
- **Real-time Analysis** - Live market data and investment insights  
- **CopilotKit Integration** - Premium AI assistant capabilities
- **Modern UI** - Beautiful Next.js interface with Tailwind CSS
- **Auto-deployment** - Continuous deployment via Vercel

## 📋 Prerequisites

- Node.js 18+
- Python 3.9+
- Google Makersuite API Key
- CopilotKit Premium License Key

## 🛠️ Local Development

1. **Clone the repository**

   ```bash
   git clone https://github.com/W3JDev/copilotkit-adk-investment-analyst.git
   cd copilotkit-adk-investment-analyst
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your API keys
   ```

4. **Start development server**
   ```bash
   npm run dev
   ```

The application will be available at:
- UI: http://localhost:3000
- Agent API: http://localhost:8000

## 🚀 Deployment

This project is configured for automatic deployment to Vercel:

1. **Push to GitHub** - Automatic deployment triggers
2. **Environment Variables** - Set in Vercel dashboard:
   - `GOOGLE_API_KEY`
   - `NEXT_PUBLIC_COPILOT_LICENSE_KEY`

## 🔧 Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `GOOGLE_API_KEY` | Google Makersuite API key for ADK agent | Yes |
| `NEXT_PUBLIC_COPILOT_LICENSE_KEY` | CopilotKit premium license key | Yes |
| `LOG_LEVEL` | Logging level (info, debug, error) | No |

## � Documentation

- [CopilotKit Docs](https://docs.copilotkit.ai)
- [Google ADK Docs](https://google.github.io/adk-docs/)
- [Next.js Docs](https://nextjs.org/docs)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License.