# LLM Rules and Prompts

This page documents the Large Language Models (LLMs) used during the development of KiwiFruit, along with the rules and prompts that helped build the project and its documentation.

## LLM Declaration

*Instructions: If you have used any LLMs, list them below and document your prompts. If you have not used any LLMs, replace this section with: "We have not used any LLM to complete this project."*

We have used the following LLM(s) to assist in completing this project:

### Primary LLM(s) Used

1. **[LLM Name]** (e.g., ChatGPT-4, Claude, GitHub Copilot, etc.)
   - **Version/Model**: [e.g., GPT-4, Claude 3 Opus]
   - **Primary Use Cases**: [e.g., Code generation, Debugging, Documentation, Architecture design]
   - **Percentage of Work**: [Estimated percentage of project assisted by this LLM]

2. **[Additional LLM if used]**
   - **Version/Model**: 
   - **Primary Use Cases**: 
   - **Percentage of Work**: 

## Rule File

This section contains the rules and guidelines provided to LLMs to maintain code quality, consistency, and project standards.

### General Coding Rules

```markdown
# KiwiFruit Development Rules

## Swift/SwiftUI Rules
1. Use SwiftUI for all UI components
2. Follow MVVM architecture pattern
3. Use @StateObject and @ObservedObject appropriately
4. Keep views small and composable
5. Use async/await for asynchronous operations
6. Follow Swift naming conventions:
   - Classes, structs, enums: PascalCase
   - Functions, variables: camelCase
   - Constants: camelCase or SCREAMING_SNAKE_CASE for global constants

## Python/Flask Rules
1. Follow PEP 8 style guide
2. Use type hints where appropriate
3. Keep endpoints RESTful
4. Return proper HTTP status codes
5. Handle errors gracefully with try-except blocks
6. Use snake_case for variables and functions

## API Design Rules
1. Use consistent naming for endpoints
2. Return JSON for all API responses
3. Include proper error messages in responses
4. Use Bearer token authentication
5. Version APIs if breaking changes are needed

## Database Rules
1. Use parameterized queries to prevent SQL injection
2. Keep schema normalized
3. Use appropriate indexes for query performance
4. Document schema changes

## General Best Practices
1. Write clear, self-documenting code
2. Add comments for complex logic
3. Keep functions small and focused
4. Use meaningful variable and function names
5. Test edge cases and error conditions
```

## Prompt Library

Below is a well-organized record of prompts used during development. Prompts are categorized by development phase and purpose.

### Architecture & Design Phase

#### Prompt 1: Initial Architecture
```
Design a SwiftUI iOS app architecture for a social reading reflection app with the following features:
- User authentication
- Photo posts with captions
- Social feed with infinite scroll
- Likes and comments
- User profiles

Requirements:
- Follow MVVM pattern
- Support both mock and real API clients
- Use protocol-oriented programming for testability
- Ensure state management is centralized
```

**Output/Result**: Initial design for Store pattern with SessionStore, PostsStore, LikesStore, and CommentsStore.

#### Prompt 2: Backend Architecture
```
Design a Flask REST API backend for an iOS social app. Include:
- User authentication with token-based auth
- CRUD operations for posts
- Like/unlike functionality
- Comment system
- Image upload with multipart/form-data
- SQLite database

Provide API endpoint specifications and database schema.
```

**Output/Result**: API specification documented in ApiSpec.md and initial Flask app structure.

---

### Implementation Phase

#### Prompt 3: SwiftUI Feed View
```
Create a SwiftUI view for an infinite-scrolling social feed that:
- Displays posts in a vertical scroll
- Loads more posts when reaching the bottom
- Shows post image, author info, caption, likes, and comments
- Uses @ObservedObject to react to data changes
- Handles loading and error states

Use AsyncImage for remote images.
```

**Output/Result**: FeedView.swift implementation.

#### Prompt 4: Photo Upload with PhotosPicker
```
Implement photo selection and upload in SwiftUI using:
- PhotosUI's PhotosPicker for iOS 16+
- Convert PhotosPickerItem to Data
- Send multipart/form-data to Flask backend
- Show progress indicator during upload
- Handle errors gracefully
```

**Output/Result**: CreatePostView.swift with photo picker and upload functionality.

#### Prompt 5: Flask Multipart Upload Endpoint
```
Create a Flask endpoint that:
- Accepts multipart/form-data with an image file and optional caption
- Validates file type (jpg, png)
- Saves uploaded image to uploads/ directory with unique filename
- Stores post metadata in SQLite database
- Returns JSON with post object including image URL
- Requires Bearer token authentication
```

**Output/Result**: POST /posts endpoint in app.py.

#### Prompt 6: Optimistic UI for Likes
```
Implement optimistic UI updates for post likes in SwiftUI:
- Immediately update UI when user taps like
- Send API request in background
- If API fails, revert the optimistic update
- Show error message on failure
- Keep track of liked posts in local store

Use LikesStore to manage like state.
```

**Output/Result**: LikesStore.swift and like/unlike functionality in PostRow.swift.

---

### State Management Phase

#### Prompt 7: Centralized Posts Store
```
Design a SwiftUI ObservableObject store for managing posts that:
- Acts as single source of truth for all post data
- Supports pagination for infinite scroll
- Allows adding new posts (prepend to top)
- Supports updating individual post properties (likes, comments)
- Removes duplicates when loading new pages
- Publishes changes to all subscribers

Use @Published properties and async/await.
```

**Output/Result**: PostsStore.swift implementation.

#### Prompt 8: Session Management
```
Create a session management system for iOS that:
- Handles login/logout
- Stores auth token persistently in UserDefaults
- Provides token to APIClient for authenticated requests
- Manages current user state
- Auto-login on app launch if token exists
- Clears session data on logout
```

**Output/Result**: SessionStore.swift.

---

### API & Networking Phase

#### Prompt 9: Protocol-Based API Client
```
Design a protocol-based API client architecture:
- Define APIClientProtocol with all required methods
- Implement MockAPIClient for testing and previews
- Implement RESTAPIClient for production
- Use async/await for all network calls
- Handle JSON encoding/decoding with Codable
- Add debug logging for requests
- Support Bearer token authentication
```

**Output/Result**: APIClient.swift with both Mock and REST implementations.

#### Prompt 10: Comments API
```
Implement comments functionality:

Frontend (Swift):
- Fetch comments for a post
- Create new comment
- Delete own comments
- Real-time update of comment count

Backend (Flask):
- GET /posts/{postId}/comments - fetch all comments
- POST /comments with operation=create - add comment
- POST /comments with operation=delete - remove comment
- Require authentication for create/delete
```

**Output/Result**: CommentsStore.swift, CommentsView.swift, and /comments endpoint.

---

### UI/UX Phase

#### Prompt 11: Post Row Component
```
Design a reusable SwiftUI component for displaying a single post:
- Profile image and username at top
- Full-width post image
- Caption below image
- Like button with count (heart icon)
- Comment count and button
- Timestamp
- Tap post to see details
- Support both light and dark mode
```

**Output/Result**: PostRow.swift.

#### Prompt 12: Login Screen
```
Create a SwiftUI login screen with:
- Username text field
- Password secure field
- Login button
- Link to sign up screen
- Loading indicator during authentication
- Error message display
- Keyboard dismissal on background tap
- Auto-focus on username field
```

**Output/Result**: LoginView.swift and SignUpView.swift.

---

### Testing & Debugging Phase

#### Prompt 13: Mock Data Generation
```
Create mock data generators for testing:
- Generate sample users with avatars
- Generate sample posts with images, captions, likes
- Generate sample comments
- Use lorem ipsum for text
- Use placeholder images (picsum.photos)
- Include variety in data (different like counts, dates, etc.)
```

**Output/Result**: MockData.swift.

#### Prompt 14: Error Handling
```
Improve error handling across the app:
- Catch and display network errors
- Handle invalid JSON responses
- Show user-friendly error messages
- Retry failed requests
- Log errors for debugging
- Handle authentication failures (401)
```

**Output/Result**: Enhanced error handling in APIClient and Views.

---

### Documentation Phase

#### Prompt 15: API Documentation
```
Document all API endpoints with:
- HTTP method
- Endpoint path
- Request parameters and body
- Request headers (authentication)
- Response format with example JSON
- Error responses and status codes
- Usage notes for frontend developers
```

**Output/Result**: ApiSpec.md.

#### Prompt 16: README Documentation
```
Write a comprehensive README that includes:
- Project overview and features
- Installation instructions
- How to run locally (both iOS and backend)
- Project structure
- Developer notes on architecture
- API integration notes
- Next steps and future improvements
```

**Output/Result**: README.md.

#### Prompt 17: Code Comments
```
Add inline documentation to Swift code:
- Document public methods with /// comments
- Explain complex logic
- Add MARK: comments to organize code sections
- Document function parameters and return values
- Include usage examples for key functions
```

**Output/Result**: Enhanced code documentation throughout Swift files.

---

### Optimization Phase

#### Prompt 18: Image Loading Performance
```
Optimize image loading in the feed:
- Use AsyncImage with placeholder
- Cache loaded images
- Load images asynchronously
- Handle failed image loads gracefully
- Consider lazy loading for off-screen images
```

**Output/Result**: Improved AsyncImage usage in PostRow.swift.

#### Prompt 19: Database Query Optimization
```
Optimize Flask/SQLite queries:
- Add indexes on frequently queried columns (user_id, post_id, created_at)
- Use LIMIT and OFFSET for pagination
- Select only needed columns
- Use JOIN efficiently for related data
- Add query logging for debugging
```

**Output/Result**: Enhanced schema.sql and optimized queries in app.py.

---

## Reflection on LLM Usage

### Benefits
- **Rapid Prototyping**: LLMs helped quickly scaffold the initial project structure and boilerplate code
- **Best Practices**: Received suggestions for SwiftUI patterns and Flask conventions
- **Debugging Assistance**: Helped identify and fix issues in async code and state management
- **Documentation**: Generated comprehensive documentation templates

### Challenges
- **Context Understanding**: Sometimes LLMs suggested solutions that didn't fit our specific architecture
- **API Inconsistencies**: Had to manually fix some API endpoint implementations
- **State Management**: Required manual refinement of store implementations for proper data flow

### Manual Work Required
Despite LLM assistance, significant manual work included:
- Integrating all components together
- Testing on real devices
- Debugging race conditions in state updates
- Fine-tuning UI/UX based on user testing
- Optimizing performance bottlenecks
- Ensuring data consistency across stores

### Learning Outcomes
Using LLMs taught us:
- How to write effective prompts for code generation
- When to trust LLM suggestions vs. verify manually
- How to iterate on LLM outputs to match project needs
- The importance of understanding generated code, not just using it

---

## Honor Code Statement

We affirm that the information provided in this document accurately represents our use of LLM tools. We understand that claiming not to have used LLMs when we actually did would be an Honor Code violation.

---

*Last Updated: [Date]*
*Team: Team Kiwifruit*
