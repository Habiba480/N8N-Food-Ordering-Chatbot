I'll create a professional repository structure without emojis. Here's the clean version:

## Repository Structure

```
n8n-food-ordering-chatbot/
├── README.md
├── docker-compose.yml
├── .env.example
├── workflow.json
├── docs/
│   ├── setup-guide.md
│   └── api-reference.md
├── scripts/
│   └── setup.sh
└── .github/
    └── workflows/
        └── ci-cd.yml
```

## README.md

```markdown
# N8N Food Ordering Chatbot

A professional Telegram-based food ordering system built with n8n. Features real-time menu management, cart functionality, order processing, and WhatsApp notifications.

## Features

- Telegram Integration - Interactive menu with inline buttons
- Smart Cart System - Persistent cart storage with data store
- Order Management - Pickup & delivery options
- WhatsApp Notifications - Real-time admin alerts
- Data Persistence - Order history and customer data
- Scalable Architecture - Ready for production deployment

## Quick Start

### Prerequisites
- Docker & Docker Compose
- Telegram Bot Token
- WhatsApp Business API credentials (optional)

### Installation

1. Clone the repository
   ```bash
   git clone https://github.com/your-username/n8n-food-ordering-chatbot.git
   cd n8n-food-ordering-chatbot
   ```

2. Configure environment
   ```bash
   cp .env.example .env
   # Edit .env with your credentials
   ```

3. Deploy with Docker
   ```bash
   docker-compose up -d
   ```

4. Import workflow
   - Access n8n at http://localhost:5678
   - Import workflow.json
   - Activate the workflow

## Configuration

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| N8N_BASE_URL | Your n8n instance URL | Yes |
| TELEGRAM_BOT_TOKEN | Telegram Bot API token | Yes |
| WHATSAPP_PHONE_NUMBER_ID | WhatsApp Business Phone Number ID | No |
| ADMIN_PHONE_NUMBER | Admin phone for notifications | No |
| N8N_ENCRYPTION_KEY | Data encryption key | Yes |

### Telegram Bot Setup

1. Create a bot via @BotFather
2. Get your bot token
3. Set webhook to your n8n instance

## Usage

### Customer Flow
1. Start chat with your Telegram bot
2. Browse menu with interactive buttons
3. Add items to cart
4. Choose pickup/delivery
5. Enter contact details
6. Confirm order

### Admin Features
- Real-time order notifications via WhatsApp
- Order history in n8n data store
- Customer management

## Architecture

```
Telegram User -> Telegram Bot -> n8n Workflow -> Data Store
                                      |-> WhatsApp API -> Admin Notifications
                                      |-> Order Processing -> Order History
```

## Workflow Overview

- Telegram Trigger - Handles user interactions
- Menu Management - Dynamic menu with categories
- Cart System - Add/remove/clear items
- Checkout Process - Order type selection
- User Validation - Contact info collection
- Order Confirmation - Finalize and notify

## Development

### Local Development
```bash
# Run with docker-compose
docker-compose up --build

# Or use n8n locally
n8n start
```

### Customization
- Edit workflow.json in n8n editor
- Modify menu items in "Menu Data" node
- Adjust pricing in the code nodes

## Monitoring

Access n8n dashboard at http://localhost:5678 for:
- Workflow execution history
- Error monitoring
- Performance metrics

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

MIT License - see LICENSE file for details

## Support

For issues and questions:
1. Check docs/setup-guide.md
2. Open a GitHub Issue
3. Contact maintainers

---

Built with n8n
```

## docker-compose.yml

```yaml
version: '3.8'

services:
  n8n:
    image: n8nio/n8n:latest
    container_name: n8n-food-bot
    restart: unless-stopped
    ports:
      - "5678:5678"
    environment:
      - N8N_BASE_URL=${N8N_BASE_URL:-http://localhost:5678}
      - N8N_ENCRYPTION_KEY=${N8N_ENCRYPTION_KEY}
      - N8N_DEFAULT_BINARY_DATA_MODE=filesystem
      - DB_TYPE=sqlite
      - N8N_DIAGNOSTICS_ENABLED=false
      - N8N_PERSONALIZATION_ENABLED=false
    volumes:
      - n8n_data:/home/node/.n8n
      - ./workflow.json:/home/node/.n8n/workflows/backups/food-bot.json
    networks:
      - n8n_network

  postgres:
    image: postgres:13
    container_name: n8n_db
    restart: unless-stopped
    environment:
      - POSTGRES_USER=${DB_USER:-n8n}
      - POSTGRES_PASSWORD=${DB_PASSWORD}
      - POSTGRES_DB=${DB_NAME:-n8n}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - n8n_network
    profiles:
      - production

volumes:
  n8n_data:
  postgres_data:

networks:
  n8n_network:
    driver: bridge
```

## .env.example

```env
# N8N Configuration
N8N_BASE_URL=http://localhost:5678
N8N_ENCRYPTION_KEY=your-32-character-encryption-key-here

# Telegram Configuration
TELEGRAM_BOT_TOKEN=your-telegram-bot-token-here

# WhatsApp Configuration (Optional)
WHATSAPP_PHONE_NUMBER_ID=your-whatsapp-phone-number-id
ADMIN_PHONE_NUMBER=+1234567890

# Database Configuration (Optional for production)
DB_USER=n8n
DB_PASSWORD=your-database-password
DB_NAME=n8n

# Security
N8N_SECURE_COOKIE=true
```

## docs/setup-guide.md

```markdown
# Setup Guide

## 1. Prerequisites Installation

### Docker & Docker Compose
```bash
# Ubuntu/Debian
sudo apt update && sudo apt install docker.io docker-compose

# macOS
brew install docker docker-compose

# Windows
Download Docker Desktop from docker.com
```

## 2. Telegram Bot Setup

1. Message @BotFather on Telegram
2. Send /newbot command
3. Choose a name for your bot
4. Choose a username (must end with 'bot')
5. Copy the bot token

## 3. Environment Configuration

1. Copy environment file:
   ```bash
   cp .env.example .env
   ```

2. Edit .env with your credentials:
   ```env
   TELEGRAM_BOT_TOKEN=123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11
   N8N_ENCRYPTION_KEY=super-secret-encryption-key-32-chars
   ```

## 4. Deployment

```bash
# Start services
docker-compose up -d

# Check logs
docker-compose logs -f n8n
```

## 5. Workflow Import

1. Access n8n at http://localhost:5678
2. Go to Settings -> Workflows
3. Click "Import from file"
4. Select workflow.json
5. Activate the workflow

## 6. Testing

1. Find your bot on Telegram
2. Send /start
3. Test the complete flow:
   - View menu
   - Add items to cart
   - Checkout process
   - Order confirmation

## Troubleshooting

### Common Issues

1. Webhook errors: Ensure N8N_BASE_URL is accessible from internet
2. Data persistence: Check volume mounts in docker-compose
3. Telegram errors: Verify bot token and webhook URL
```

## scripts/setup.sh

```bash
#!/bin/bash

set -e

echo "N8N Food Ordering Chatbot Setup"
echo "================================"

# Check if docker is installed
if ! command -v docker &> /dev/null; then
    echo "Error: Docker is not installed. Please install Docker first."
    exit 1
fi

# Check if docker-compose is installed
if ! command -v docker-compose &> /dev/null; then
    echo "Error: Docker Compose is not installed. Please install Docker Compose first."
    exit 1
fi

# Create .env file if it doesn't exist
if [ ! -f .env ]; then
    echo "Creating .env file from template..."
    cp .env.example .env
    echo "Note: Please edit .env file with your credentials before continuing"
fi

# Build and start services
echo "Starting services..."
docker-compose up -d

echo "Setup complete!"
echo "Access n8n at: http://localhost:5678"
echo "Check docs/setup-guide.md for next steps"
```

## .github/workflows/ci-cd.yml

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Validate workflow JSON
      run: |
        python -c "
        import json
        with open('workflow.json') as f:
            data = json.load(f)
        print('Workflow JSON is valid')
        print(f'Workflow name: {data.get(\"name\")}')
        print(f'Nodes count: {len(data.get(\"nodes\", []))}')
        "
    
    - name: Check environment template
      run: |
        if [ -f .env.example ]; then
          echo ".env.example exists"
        else
          echo ".env.example missing"
          exit 1
        fi

  docker:
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Build Docker image
      run: |
        docker build -t n8n-food-bot .
        
    - name: Test Docker Compose
      run: |
        docker-compose config
```

## .gitignore

```
# Environment
.env
.env.local

# Docker
docker-compose.override.yml

# Logs
*.log
logs/

# OS
.DS_Store
Thumbs.db

# IDE
.vscode/
.idea/
*.swp
*.swo

# n8n
n8n_data/
```

## LICENSE (MIT)

```text
MIT License

Copyright (c) 2024 Food Ordering Chatbot

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Deployment Instructions

1. Create the repository structure:
```bash
mkdir n8n-food-ordering-chatbot
cd n8n-food-ordering-chatbot
# Create all the files above
```

2. Make setup script executable:
```bash
chmod +x scripts/setup.sh
```

3. Add your workflow.json (the corrected one from earlier)

4. Initialize git:
```bash
git init
git add .
git commit -m "Initial commit: Food ordering chatbot"
```

This professional repository structure is clean, well-documented, and ready for production use.