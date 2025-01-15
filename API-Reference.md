# API Reference

## Endpoints
### 1. Item Endpoints
- **GET /api/items**
  - Fetch all available items.
- **POST /api/items**
  - Create a new item listing.

### 2. Community Endpoints
- **GET /api/communities**
  - Fetch all communities.
- **POST /api/communities/:id/join**
  - Join a community.

### 3. Chat Endpoints
- **POST /api/chat/send**
  - Send a message to a community chat.
- **GET /api/chat/:communityId**
  - Fetch messages for a community.
