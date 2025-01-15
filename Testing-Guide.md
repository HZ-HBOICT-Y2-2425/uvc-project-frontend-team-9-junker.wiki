# Testing Guide

## Test Environment
- **Development Server**: [http://localhost:5173](http://localhost:5173)
- **Browsers**: Chrome, Firefox, Safari.

## Test Cases
### Item Swiping
- Swipe right to like an item.
- Swipe left to reject an item.
- Check "Liked items" to ensure the list updates.

### Community Features
- Join a community and view its items.
- Leave a community and verify items are no longer visible.

### Chat Functionality
- Send a message in a community chat.
- Verify real-time message synchronization.

## Tools
- Cypress for end-to-end tests.
- Jest for unit testing.
