# Insightful Wallet - Comprehensive Technical Analysis

## 📋 Table of Contents
1. Project Overview
2. Technical Stack
3. Frontend Architecture
4. Backend Architecture
5. Database Design
6. File Processing Pipeline
7. AI Analysis & Summarization
8. Chatbot Implementation
9. API Structure
10. Security & Authentication
11. LLM & RAG Details
12. API Key Management

---

## 1. Project Overview

**Insightful Wallet** is an **AI-powered personal finance analyzer** that:
- Allows users to upload bank statements (PDF/CSV)
- Automatically extracts and categorizes transactions using AI
- Generates real-time financial health scores
- Detects recurring expenses (subscriptions, EMIs, rent)
- Provides AI-generated financial summaries & insights
- Includes a conversational chatbot (Wallet Buddy) for financial queries
- Supports SMS-based transaction import
- Offers expense predictions and budget tracking

**No RAG (Retrieval-Augmented Generation) is used** — this is a **standalone analytics platform** with direct LLM inference for categorization and insights, not a document-retrieval system.

---

## 2. Technical Stack

### **Frontend (Client)**
- **React 18** + TypeScript
- **Vite** (build tool - ultra-fast dev server)
- **TailwindCSS** (utility-first CSS framework)
- **shadcn/ui** (Radix-UI based component library)
- **TanStack React Query** (data fetching, caching, sync)
- **React Router v6** (client-side routing)
- **Recharts** (data visualization - pie, bar, line charts)
- **Sonner** (toast notifications)
- **Lucide Icons** (SVG icon library)
- **Form handling**: React Hook Form + Zod validation

### **Backend (Server)**
- **Node.js** (runtime)
- **Express.js** (web framework)
- **MongoDB** (NoSQL database)
- **Mongoose** (MongoDB ODM)
- **Google Generative AI SDK** (`@google/generative-ai`) — for Gemini API
- **Multer** (file upload handling)
- **JWT** (authentication tokens)
- **bcryptjs** (password hashing)
- **Helmet** (security headers)
- **CORS** (cross-origin requests)
- **Morgan** (HTTP request logging)
- **Dotenv** (environment variables)

### **File Processing**
- **pdf-parse** (PDF text extraction)
- **csv-parser** (CSV parsing)
- **pdfkit** (PDF generation for reports)
- **jsPDF** + **jspdf-autotable** (PDF export with tables)

---

## 3. Frontend Architecture

### **File Structure**
```
src/
├── pages/              # Route pages
│   ├── Landing.tsx     # Public landing
│   ├── Login.tsx       # Authentication
│   ├── Register.tsx    # User registration
│   ├── Dashboard.tsx   # Main financial dashboard
│   ├── UploadPage.tsx  # PDF/CSV upload interface
│   ├── Transactions.tsx# Transaction list & corrections
│   ├── Insights.tsx    # AI insights & predictions
│   ├── ChatWithWallet.tsx # Wallet Buddy chatbot
│   ├── BudgetGoals.tsx # Budget management
│   └── Settings.tsx    # User settings
├── components/         # Reusable UI components
│   ├── AppLayout.tsx   # Main layout wrapper
│   ├── Navbar.tsx      # Navigation
│   ├── HealthScore.tsx # Score visualization
│   ├── StatCard.tsx    # KPI cards
│   ├── ExpensePrediction.tsx
│   ├── InsightCard.tsx
│   └── ui/             # shadcn/ui components (button, card, dialog, etc.)
├── lib/
│   ├── api.ts          # API fetch wrapper
│   └── utils.ts        # Utility functions
├── hooks/
│   ├── useNotify.ts
│   └── use-toast.ts
└── App.tsx             # Main router component
```

### **Key Frontend Features**

#### **Dashboard (Dashboard.tsx)**
```
Dashboard displays:
- 4 Stat Cards: Total Income, Total Expenses, Net Savings, Health Score
- Pie Chart: Spending breakdown by category
- Bar Chart: Monthly income vs. expenses comparison
- Line Chart: Savings trend over time
- Health Score Card: AI-computed financial health (0-100)
- Recurring Expenses: List of detected subscriptions

Data Flow:
User logs in → Dashboard fetches `/api/analysis/dashboard` → 
Backend aggregates transactions → Frontend renders charts via Recharts
```

#### **Upload Page (UploadPage.tsx)**
```
Two upload modes:

1. File Upload (PDF/CSV):
   - Drag & drop interface
   - Multiple file selection
   - Accepts .pdf and .csv files (max 10MB)
   - Shows upload progress (0-100%)
   - On success: Invalidates React Query caches (dashboard, transactions, summary)

2. SMS Parser:
   - Textarea for pasting SMS messages
   - Parses: "HDFC Bank: Rs 500.00 spent at ZOMATO on 2024-05-12"
   - AI extracts: amount, merchant, date, transaction type

Implementation:
- uploadFiles(files) → POST /api/transactions/upload → 
  Backend processes each file → Returns { count: X }
- uploadSMS(text) → POST /api/transactions/sms → 
  Backend parses with AI → Returns { count: X }
```

#### **Chat with Wallet (ChatWithWallet.tsx)**
```
Wallet Buddy - An AI Financial Assistant with:

1. Predefined FAQ Database (20+ questions)
   - Keyword matching: "save money", "afford", "health score"
   - Question similarity detection
   - Instant responses without API calls

2. Live AI Chat (Fallback):
   - If predefined QA doesn't match, calls /api/chat
   - Sends user query to backend
   - Backend uses Gemini AI with transaction context
   - Returns personalized financial advice

Suggested Questions:
- "How does FinIQ analyze my statement?"
- "Is my data safe?"
- "What is my Financial Health Score?"
- "How much did I spend on food?"
- "Can I afford to buy X?"
```

#### **React Query Integration**
```javascript
// Automatic caching & sync
const { data: dashboard } = useQuery({
  queryKey: ['dashboard'],
  queryFn: () => apiFetch('/analysis/dashboard'),
  // Auto-refetch on focus, stale time = 5min
});

// On file upload, invalidate caches:
queryClient.invalidateQueries({ queryKey: ['dashboard'] });
queryClient.invalidateQueries({ queryKey: ['transactions'] });
```

---

## 4. Backend Architecture

### **Server Entry Point (server/index.js)**
```javascript
Express app setup:
├── Middleware:
│   ├── helmet() - Security headers
│   ├── cors() - Cross-origin requests
│   ├── morgan() - HTTP logging
│   └── express.json() - JSON parsing
├── Routes:
│   ├── /api/auth - Authentication (login, register)
│   ├── /api/transactions - Upload, fetch, correct transactions
│   ├── /api/analysis - Dashboard, scores, summaries
│   ├── /api/chat - Chatbot queries
│   └── /api/admin - Admin utilities
└── MongoDB Connection (Mongoose)
```

### **Folder Structure**
```
server/
├── index.js                    # Express app entry
├── config/
│   └── db.js                   # MongoDB connection
├── middleware/
│   └── authMiddleware.js       # JWT verification
├── models/                     # Mongoose schemas
│   ├── User.js
│   ├── Transaction.js
│   └── Analysis.js
├── routes/                     # API route handlers
│   ├── authRoutes.js
│   ├── transactionRoutes.js
│   ├── analysisRoutes.js
│   ├── chatRoutes.js
│   └── adminRoutes.js
├── controllers/                # Business logic
│   ├── authController.js
│   ├── analysisController.js
│   └── (more...)
├── services/                   # Core functionality
│   ├── aiEngine.js            # AI categorization & recurring detection
│   ├── fileProcessor.js       # PDF/CSV extraction
│   ├── smsProcessor.js        # SMS text parsing
│   ├── chatService.js         # Chatbot logic
│   └── analyticsService.js    # Score & summary generation
├── utils/
│   └── securityProvider.js    # Data masking utilities
└── uploads/                    # Temp file storage for multer
```

---

## 5. Database Design (MongoDB + Mongoose)

### **Collections & Schemas**

#### **User Collection**
```javascript
{
  _id: ObjectId,
  name: String,
  email: String (unique),
  password_hash: String (bcrypt),
  role: "User" | "Admin",
  created_at: Date,
  updated_at: Date
}
```

#### **Transaction Collection**
```javascript
{
  _id: ObjectId,
  user_id: ObjectId (ref: User),
  file_id: ObjectId (ref: UploadedFile),
  date: Date,
  description: String,       // e.g., "SWIGGY*ORDER123"
  amount: Number,            // Always positive
  transaction_type: "debit" | "credit",
  balance: Number,           // Current account balance
  category: String,          // AI-assigned category
  bank_source: String,       // Detected bank (HDFC, ICICI, etc.)
  ai_confidence_score: Number, // 0-1 (confidence of AI categorization)
  created_at: Date,
  updated_at: Date
}
```

#### **UploadedFile Collection**
```javascript
{
  _id: ObjectId,
  user_id: ObjectId,
  file_name: String,         // Original filename
  file_type: String,         // Mime type (application/pdf, text/csv)
  processing_status: String, // "Pending" | "Processing" | "Completed" | "Failed"
  upload_date: Date,
  timestamps: { created_at, updated_at }
}
```

#### **RecurringExpense Collection**
```javascript
{
  _id: ObjectId,
  user_id: ObjectId,
  merchant_name: String,     // e.g., "NETFLIX SUBSCRIPTION"
  average_amount: Number,    // ₹499 for Netflix
  frequency: String,         // "Monthly", "Weekly", "Quarterly"
  first_detected: Date,
  last_detected: Date
}
```

#### **FinancialScore Collection**
```javascript
{
  _id: ObjectId,
  user_id: ObjectId,
  score_value: Number,           // 0-100 (AI health score)
  savings_ratio: Number,         // (Income - Expenses) / Income
  expense_stability: Number,     // Category consistency
  subscription_burden: Number,   // Recurring / Income
  calculation_date: Date
}
```

#### **AISummary Collection**
```javascript
{
  _id: ObjectId,
  user_id: ObjectId,
  summary_text: String,      // AI-generated insight paragraph
  generated_at: Date
}
```

#### **UserCorrection Collection**
```javascript
{
  _id: ObjectId,
  transaction_id: ObjectId,
  user_id: ObjectId,
  original_category: String,
  corrected_category: String,
  timestamp: Date
}
```

#### **BudgetGoal Collection**
```javascript
{
  _id: ObjectId,
  user_id: ObjectId,
  category: String,          // e.g., "Food & Dining"
  limit_amount: Number,      // e.g., ₹5000
  current_spending: Number,  // Tracked monthly
  month: String              // "2024-06"
}
```

---

## 6. File Processing Pipeline

### **Upload Flow Diagram**
```
User uploads PDF/CSV
        ↓
Multer saves to /server/uploads/
        ↓
POST /api/transactions/upload (protected by authMiddleware)
        ↓
transactionRoutes.js → fileProcessor.js
        ↓
Determine file type:
├── .csv → processCSV()
└── .pdf → processPDF()
        ↓
Extract transactions:
├── Parse rows/lines
├── Identify columns (amount, date, description, etc.)
└── Return { date, description, amount, transaction_type, balance }
        ↓
Call categorizeBatch() from aiEngine.js
├── Query Gemini AI: "Categorize these transactions"
├── Parse JSON response
└── Attach { category, bank_source, ai_confidence_score }
        ↓
Save to Transaction collection
        ↓
Trigger post-processing:
├── detectRecurringAI() - Find subscriptions
├── calculateScores() - Compute health score
└── generateSummary() - Create AI summary
        ↓
Delete uploaded file from disk
        ↓
Return { count: X } to frontend
```

### **CSV Parser (server/services/fileProcessor.js)**
```javascript
processCSV(filePath, userId, fileId) {
  Read CSV as stream
  For each row:
    ├── Detect column headers (amount, date, description, balance)
    ├── Parse amount: Look for "amount", "debit", "credit" columns
    ├── Parse date: "DD/MM/YYYY", "DD-MMM-YYYY" formats
    └── Create transaction object
  Return Promise<Transaction[]>
}
```

**Example CSV:**
```
Date,Description,Debit,Credit,Balance
01/01/2024,SWIGGY*ORDER,500.00,,10000.00
02/01/2024,SALARY DEPOSIT,,50000.00,59500.00
```

### **PDF Parser (server/services/fileProcessor.js)**

Two strategies:

#### **Strategy 1: AI-Powered (Gemini Vision)**
```javascript
processPDFAI(filePath, userId, fileId, apiKey) {
  1. Read PDF file → Binary buffer
  2. Base64 encode
  3. Send to Gemini 2.0-Flash model:
     - Input: base64 PDF + prompt
     - Prompt: "Extract transactions to JSON"
     - Output: JSON array of transactions
  4. Parse response JSON
  5. Return Transaction[]

Models tried (fallback order):
  - gemini-2.0-flash (fastest)
  - gemini-pro (fallback)
}
```

#### **Strategy 2: Regex Fallback**
```javascript
processPDFRegex(filePath, userId, fileId) {
  If Gemini fails:
  1. Use pdf-parse library to extract text
  2. Split by newlines
  3. Regex pattern: /^\d{1,2}[\/\-\s]+([a-zA-Z]{3}|\d{1,2})[\/\-\s]+\d{2,4}/
  4. Extract date, amount, description
  5. Handle formats: "Date Description Credit/Debit Amount"
  
  Example regex match:
    "01/Jan/2024 PAYMENT TO ZOMATO Credit 2500.00"
    → { date: "01/Jan/2024", description: "PAYMENT TO ZOMATO", amount: 2500 }
}
```

---

## 7. AI Analysis & Summarization Engine

### **LLM Provider: Google Gemini API**

**Why Gemini?**
- Free tier available
- Fast inference (100+ req/min)
- Vision capabilities (can read PDFs directly)
- Supports structured JSON output
- No subscription required for testing

**Model Selection:**
```javascript
Priority order:
1. gemini-2.0-flash (Latest, fastest, cheapest)
2. gemini-1.5-flash (Older but reliable)
3. gemini-pro (Fallback, slower)
```

### **AI Categorization (server/services/aiEngine.js)**

#### **categorizeBatch() - Automatic Transaction Classification**
```javascript
Input: [
  { description: "SWIGGY*ORDER123", amount: 500 },
  { description: "HDFC EMI", amount: 10000 }
]

Prompt sent to Gemini:
"Analyze these bank transactions:
1. Categorize into: Food & Dining, Transport, Rent, Utilities, Shopping, 
   Investment, Subscription, EMI/Loan, Income, Others
2. Identify bank source (HDFC, ICICI, SBI, UPI, PAYTM, etc.)

Return ONLY JSON array with fields:
- description
- category
- source (bank name)
- confidence (0-1)"

Response:
[
  { description: "SWIGGY*ORDER123", category: "Food & Dining", source: "Primary Account", confidence: 0.95 },
  { description: "HDFC EMI", category: "EMI/Loan", source: "HDFC", confidence: 0.92 }
]

Post-processing:
├── Attach confidence score
├── Attach bank source
└── Save to Transaction collection
```

**Fallback (if API fails):**
```javascript
ruleBasedCategorize(description) {
  Rule-based keyword matching (no API call):
  - "RESTAURANT", "SWIGGY", "ZOMATO", "CAFE" → "Food & Dining"
  - "UBER", "OLA", "PETROL", "FUEL" → "Transport"
  - "NETFLIX", "SPOTIFY", "PRIME" → "Subscription"
  - etc.
  
  Always detects bank: "HDFC", "ICICI", "SBI", "UPI", "PAYTM"
  Confidence: 0.8 (rule-based) or 0.3 (fallback)
}
```

### **Recurring Expense Detection (detectRecurringAI)**

```javascript
Input: Last 100 transactions of user

Prompt to Gemini:
"Identify recurring expenses (subscriptions, rents, EMIs) from these transactions.
Return JSON with:
- merchant_name
- average_amount
- frequency (Weekly/Monthly/Quarterly)
- confidence (0-1)"

Response:
[
  { merchant_name: "NETFLIX SUBSCRIPTION", average_amount: 499, frequency: "Monthly", confidence: 0.95 },
  { merchant_name: "GYM MEMBERSHIP", average_amount: 1500, frequency: "Monthly", confidence: 0.85 }
]

Filtering:
├── Keep only confidence > 0.7
├── Save to RecurringExpense collection
└── Update dashboard
```

**Fallback approach:**
```javascript
detectRecurringFallback() {
  1. Group transactions by merchant (first 15 chars)
  2. For each group with 2+ transactions:
     - Calculate average amount
     - Check if amounts are similar (variance < 10%)
     - If similar → Flag as recurring
}
```

### **Financial Score Calculation (server/services/analyticsService.js)**

```javascript
calculateScores(userId) {
  1. Fetch all transactions
  2. Calculate metrics:
     - income = sum of credits
     - expenses = sum of debits
     - savings_ratio = (income - expenses) / income
     - expense_stability = 0.8 (category variance)
     - subscription_burden = recurring_total / income
  
  3. Score formula:
     score = 
       (savings_ratio × 50) +          // Savings rate (50%)
       (expense_stability × 30) +      // Consistency (30%)
       ((1 - subscription_burden) × 20) // Low subscriptions (20%)
     
     Result: 0-100 (capped)

  4. Save to FinancialScore collection
}
```

**Score Ranges:**
- **90-100**: Excellent (income >> expenses, low recurring)
- **70-89**: Good (healthy savings rate)
- **50-69**: Fair (minimal savings, high commitments)
- **0-49**: Poor (spending > income, high recurring)

### **AI Summary Generation (generateSummary)**

```javascript
Input: FinancialScore + RecurringExpenses

Prompt to Gemini:
"Act as a professional financial advisor.
Score: 75/100
Savings Ratio: 35%
Recurring Expenses: 5 subscriptions
Forecast: Expenses increasing 10% next month

Provide 100-word personalized feedback."

Response:
"Your financial health is strong with a 75/100 score. Your 35% savings rate 
indicates disciplined spending. However, 5 active subscriptions (Netflix, Spotify, 
Gym, etc.) are costing ₹4,000/month. Consider consolidating unused services. 
Your forecast shows a 10% spending increase next month — prioritize essential 
expenses and defer non-urgent purchases. Keep up the good savings momentum!"

Stored in:
├── AISummary collection
├── Sent to frontend via /api/analysis/summary
└── Displayed on Dashboard
```

---

## 8. Chatbot Implementation (Wallet Buddy)

### **Architecture: Hybrid Approach**

#### **Layer 1: Local FAQ Database**
```javascript
// 20+ predefined Q&A pairs with keyword matching
const PREDEFINED_QA = [
  {
    question: "How does FinIQ analyze my bank statement?",
    keywords: ["analyze", "statement", "how"],
    answer: "FinIQ uses advanced AI (Google Gemini)..."
  },
  {
    question: "Is my financial data safe?",
    keywords: ["safe", "secure", "privacy"],
    answer: "Your bank statement is deleted immediately..."
  },
  // ... 18 more Q&A pairs
]

Chat flow:
1. User types question
2. Check keywords: (lowerQ.includes("save")) → Return predefined answer
3. If no match → Call AI (Layer 2)
```

#### **Layer 2: Live AI Chat (Fallback)**
```javascript
If predefined QA doesn't match:

POST /api/chat
{
  query: "How can I reduce my food expenses?"
}

Backend chatService.js:
1. Fetch user's recent 200 transactions
2. Create system instruction:
   "You are Wallet Buddy, a financial advisor with INR currency knowledge"
3. Build transaction history context:
   "[2024-06-01] ZOMATO: ₹520 (debit)
    [2024-06-02] SWIGGY: ₹450 (debit)"
4. Send to Gemini:
   systemInstruction + transaction history + user query
5. Return AI response

Response:
"Based on your spending, you spent ₹8,500 on food delivery this month.
Top merchants: Swigyo (45%), Zomato (35%), Blinkit (20%). 
Quick wins: Reduce Swiggy orders by 30% = ₹2,550 savings!"
```

#### **Predefined QA Coverage**
```
Categories:
1. How-to questions (statement analysis, SMS import, export)
2. Security & Privacy (data safety, no bank linking)
3. Feature explanations (health score, recurring expenses, AI categorization)
4. Supported formats (banks, CSV/PDF, SMS)
5. Financial advice (savings rate, affordability, expense reduction)
6. Technical (API, budget tracking)

Examples:
- "How does FinIQ analyze my statement?" ✓ Instant answer
- "Can I afford to buy a phone?" → AI (uses transaction context)
- "What are recurring expenses?" ✓ Instant answer
- "How much did I spend on food?" → AI (with transaction data)
```

#### **React Component (src/pages/ChatWithWallet.tsx)**
```
UI:
├── Message history (alternating user/bot)
├── Input field + Send button
├── Suggested questions (click to populate input)
├── Loading spinner while AI responds
└── Markdown rendering for bold/italic responses

State management:
├── messages[] - Chat history
├── input - User input field
├── isThinking - Loading state
└── scrollRef - Auto-scroll to latest message
```

---

## 9. API Structure

### **Authentication Routes (/api/auth)**

```javascript
POST /api/auth/register
├── Body: { name, email, password }
├── Password hashing: bcryptjs (10 salt rounds)
├── Return: { token, user }
└── Status: 201 (created)

POST /api/auth/login
├── Body: { email, password }
├── Verify password: bcrypt.compare()
├── Return: { token, user }
├── Status: 200
└── Error: 401 (invalid credentials)

Middleware: authMiddleware.js
├── Extract token from header: "Authorization: Bearer <token>"
├── Verify JWT signature
├── Attach req.user._id for protected routes
└── Error: 401 (no token or invalid)
```

### **Transaction Routes (/api/transactions)**

```javascript
POST /api/transactions/upload (protected)
├── Input: FormData with files[] (PDF/CSV)
├── Process: fileProcessor.js
├── Categorize: aiEngine.js
├── Save: Transaction collection
├── Post-process: Recurring detection, scores, summary
├── Return: { count: X, message: "..." }
└── Status: 200

POST /api/transactions/sms (protected)
├── Input: { smsText: "SMS messages..." }
├── Process: smsProcessor.js
├── Parse: Gemini AI extracts amount, date, merchant
├── Categorize: aiEngine.js
├── Save: Transaction collection
├── Return: { count: X }
└── Status: 200

GET /api/transactions (protected)
├── Query: ?category=Food&sort=-date
├── Return: [{ transaction }, ...]
└── Status: 200

POST /api/transactions/{id}/correct (protected)
├── Body: { corrected_category: "Transport" }
├── Update: Transaction + UserCorrection
├── Return: Updated transaction
└── Status: 200

POST /api/transactions/re-categorize-all (protected)
├── Re-run aiEngine.categorizeBatch() on all user transactions
├── Update categories
└── Return: Success message
```

### **Analysis Routes (/api/analysis)**

```javascript
GET /api/analysis/dashboard (protected)
├── Aggregates: Income, expenses, savings, health score
├── Builds: Pie data (categories), bar data (monthly), line data (trend)
├── Return: { stats, pieData, barData, lineData }
└── Status: 200

GET /api/analysis/summary (protected)
├── Fetch: Latest AISummary for user
├── Return: { summary_text, generated_at }
└── Status: 200

GET /api/analysis/scores (protected)
├── Fetch: Last 10 FinancialScore records
├── Return: [{ score_value, calculation_date }, ...]
└── Status: 200

GET /api/analysis/recurring (protected)
├── Fetch: RecurringExpense records
├── Return: [{ merchant_name, average_amount, frequency }, ...]
└── Status: 200

GET /api/analysis/notifications (protected)
├── Fetch: User's notifications (limit 50)
├── Return: [{ message, type, is_read }, ...]
└── Status: 200

GET /api/analysis/export (protected)
├── Generate PDF report with charts + summary
├── Return: PDF file (download)
└── Status: 200

DELETE /api/analysis/data (protected)
├── Delete all user transactions (GDPR compliance)
├── Return: { success: true }
└── Status: 200
```

### **Chat Routes (/api/chat)**

```javascript
POST /api/chat (protected)
├── Body: { query: "How much did I spend on food?" }
├── Service: chatService.chatWithWallet()
├── Return: { response: "AI-generated answer" }
└── Status: 200

Fallback:
├── If predefined FAQ matches → Instant response
├── If AI quota exceeded → Fallback response from smart search
└── If no transactions → "Upload a statement first"
```

---

## 10. Security & Authentication

### **Password Security**
```javascript
// User.js
userSchema.pre('save', async (req, res, next) => {
  if (!this.isModified('password_hash')) return next();
  
  const salt = await bcrypt.genSalt(10);  // 10 rounds
  this.password_hash = await bcrypt.hash(this.password_hash, salt);
});

matchPassword(enteredPassword) {
  return bcrypt.compare(enteredPassword, this.password_hash);
}
```

### **JWT Tokens**
```javascript
// authController.js
const token = jwt.sign(
  { id: user._id },
  process.env.JWT_SECRET,
  { expiresIn: '7d' }
);

// Protected routes use authMiddleware.js
const protect = (req, res, next) => {
  const token = req.headers.authorization?.split(' ')[1];
  if (!token) return res.status(401).json({ message: 'No token' });
  
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = decoded;
    next();
  } catch (error) {
    res.status(401).json({ message: 'Invalid token' });
  }
};
```

### **CORS Policy**
```javascript
// server/index.js
app.use(cors());  // Allow all origins (development)
// In production: cors({ origin: process.env.FRONTEND_URL })
```

### **Helmet Security Headers**
```javascript
app.use(helmet());
// Sets:
// - X-Frame-Options: DENY (clickjacking protection)
// - X-Content-Type-Options: nosniff
// - X-XSS-Protection: 1; mode=block
// - Strict-Transport-Security (HTTPS)
```

### **File Upload Security**
```javascript
const upload = multer({
  dest: 'uploads/',
  limits: { fileSize: 10 * 1024 * 1024 },  // 10MB max
  fileFilter: (req, file, cb) => {
    const allowed = ['application/pdf', 'text/csv'];
    if (allowed.includes(file.mimetype)) {
      cb(null, true);
    } else {
      cb(new Error('Only PDF/CSV allowed'));
    }
  }
});
```

### **Data Privacy**
```javascript
// Files are deleted immediately after processing
if (fs.existsSync(file.path)) {
  fs.unlinkSync(file.path);  // Remove temp file
}

// Only transaction records stored (no raw PDF)
// User can delete all data: DELETE /api/analysis/data
// User can delete account: DELETE /api/analysis/account
```

---

## 11. LLM & RAG Analysis

### **Is RAG Used?**
**NO.** This project does NOT use RAG (Retrieval-Augmented Generation).

**Why not?**
- RAG is for: Retrieving relevant documents from a knowledge base and passing them to LLM
- This project is for: Direct analysis of user financial data
- No external knowledge base or document retrieval needed

### **LLM Usage Pattern: Direct Inference**
```
User data → LLM prompt → Direct response (no retrieval)

Example:
Prompt: "Categorize this transaction: 'SWIGYO*ORDER'"
Response: "Food & Dining"

No retrieval → No RAG
```

### **What IS Used: Structured Prompting**

#### **System Instructions**
```javascript
// For chat service:
const systemInstruction = `
  Identity: Wallet Buddy (FinIQ Personal AI Assistant)
  Tone: Empathetic, data-driven, professional
  Currency: INR (₹)
  
  Guidelines:
  1. Access Context: Recent transactions available
  2. Financial Advice: Check savings before affordability
  3. Merchant Insights: Summarize spending by merchant
  
  Summary: Income ₹50000, Spending ₹35000, Net ₹15000
`;
```

#### **Prompt Engineering**
```javascript
// For categorization:
const prompt = `
  Analyze these transactions:
  1. Categorize into: ${CATEGORIES.join(', ')}
  2. Identify bank source
  
  Return ONLY JSON array:
  [{ description, category, source, confidence }]
  
  Transactions:
  ${transactions.map(t => t.description).join('\n')}
`;

// JSON parsing post-response:
const jsonMatch = text.match(/\[.*\]/s);
const aiCategories = JSON.parse(jsonMatch[0]);
```

### **Models Used**

**Google Gemini API** (all tasks):
```
Priority order:
1. gemini-2.0-flash    (Latest, fastest)
2. gemini-1.5-flash    (Reliable)
3. gemini-pro          (Fallback)

If all fail → Fallback to rule-based categorization
```

**Prompt types:**
1. **JSON output**: "Return ONLY JSON array..."
2. **Structured response**: "Provide 100-word feedback..."
3. **Classification**: "Categorize into: X, Y, Z..."
4. **Extraction**: "Extract merchant, amount, date from SMS..."

---

## 12. API Key Management

### **Environment Configuration (.env)**

```dotenv
# Backend server
PORT=5000
NODE_ENV=development

# MongoDB
MONGODB_URI=mongodb://localhost:27017/insightful-wallet

# JWT
JWT_SECRET=your_super_secret_jwt_key_12345

# Frontend
FRONTEND_URL=http://localhost:5173

# CRITICAL: Google Gemini API Key
GEMINI_API_KEY=AIzaSyXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

### **API Key Usage**

#### **Where Keys Are Consumed**
```
Frontend:
├── No API keys (secrets stay on backend)
└── Only localStorage token (JWT)

Backend:
├── .env → process.env.GEMINI_API_KEY
├── Loaded via dotenv.config() in each service:
│   ├── server/services/aiEngine.js
│   ├── server/services/fileProcessor.js
│   ├── server/services/smsProcessor.js
│   ├── server/services/chatService.js
│   └── server/services/analyticsService.js
└── Initialized: new GoogleGenerativeAI(apiKey)
```

#### **API Key Validation**
```javascript
// In every AI service:
const apiKey = process.env.GEMINI_API_KEY;

if (!apiKey || apiKey === 'YOUR_GEMINI_API_KEY_HERE') {
  // Fallback to local processing
  return fallbackFunction();  // Rule-based categorization
}

// If key is valid:
const genAI = new GoogleGenerativeAI(apiKey);
const model = genAI.getGenerativeModel({ model: 'gemini-2.0-flash' });
```

### **How to Obtain Gemini API Key**

```
1. Go to: https://ai.google.dev/
2. Click "Get API Key" or "API Keys"
3. Create new project (if needed)
4. Generate API Key
5. Copy key to .env file:
   GEMINI_API_KEY=AIzaSy...
6. Test with: node server/check-capabilities.js
```

### **Rate Limiting & Quotas**

**Free Tier Limits** (as of 2024):
```
Requests per minute: 60
Requests per day: 1,500
Max tokens per minute: 1,000,000

Exceeded? 
→ HTTP 429 (Too Many Requests)
→ Fallback triggered automatically
```

### **Error Handling**

```javascript
for (const modelName of tryModels) {
  try {
    const model = genAI.getGenerativeModel({ model: modelName });
    const result = await model.generateContent(prompt);
    return result.response.text();
  } catch (error) {
    console.error(`Model ${modelName} failed:`, error.message);
    // Try next model
  }
}

// If all models fail:
return ruleBasedFallback();  // No API key needed
```

### **Security Best Practices**

```javascript
✅ DO:
- Store API key in .env file
- Load via process.env only on backend
- Never log full API key
- Use different keys for dev/prod
- Rotate keys periodically

❌ DON'T:
- Commit .env to Git
- Pass key to frontend
- Hardcode key in code
- Share key in logs/errors
- Use same key for multiple services
```

### **Key Rotation Strategy**

```bash
# If key is exposed:
1. Go to Google Cloud Console
2. Disable old key immediately
3. Generate new key
4. Update .env file
5. Restart server
6. No downtime (fallback runs in parallel)
```

---

## 13. Data Flow Summary

### **Complete User Journey**

```
┌─────────────────────────────────────────────────────────────┐
│ 1. USER REGISTRATION                                        │
├─────────────────────────────────────────────────────────────┤
User inputs (name, email, password)
       ↓
POST /api/auth/register (frontend)
       ↓
authController.register()
├─ Hash password: bcryptjs
├─ Save User to MongoDB
└─ Return JWT token
       ↓
Frontend: localStorage.setItem('token', jwt)
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ 2. PDF/CSV UPLOAD                                           │
├─────────────────────────────────────────────────────────────┤
User selects file (PDF or CSV)
       ↓
Frontend: uploadFiles(file) → FormData
       ↓
POST /api/transactions/upload (with Bearer token)
       ↓
Multer saves file to /server/uploads/
       ↓
fileProcessor.js:
├─ Detect file type (PDF vs CSV)
├─ Extract transactions using pdf-parse or csv-parser
└─ Return [{ date, description, amount, ... }]
       ↓
aiEngine.js categorizeBatch():
├─ Call Gemini API: "Categorize these 50 transactions"
├─ Parse JSON response
└─ Return [{ category, bank_source, confidence }]
       ↓
Save to Transaction collection (50 docs)
       ↓
Post-processing (parallel):
├─ detectRecurringAI() → Find subscriptions
├─ calculateScores() → Compute health score
└─ generateSummary() → Create AI summary
       ↓
Delete uploaded file: fs.unlinkSync()
       ↓
Frontend: React Query invalidates caches
└─ Dashboard re-fetches data automatically
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ 3. VIEW DASHBOARD                                           │
├─────────────────────────────────────────────────────────────┤
GET /api/analysis/dashboard (protected)
       ↓
analysisController.getDashboardData():
├─ Fetch all transactions for user
├─ Calculate: income, expenses, savings, score
├─ Group by category → Pie chart data
├─ Group by month → Bar chart data
└─ Calculate trend → Line chart data
       ↓
Frontend Dashboard.tsx:
├─ Renders 4 stat cards (income, expenses, savings, score)
├─ Renders 3 charts (pie, bar, line) using Recharts
└─ Shows health score visualization
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ 4. CHAT WITH WALLET BUDDY                                   │
├─────────────────────────────────────────────────────────────┤
User types: "How much did I spend on food?"
       ↓
Frontend ChatWithWallet.tsx:
├─ Check predefined FAQ (20+ Q&A pairs)
├─ Keyword match: "food", "spend" found
└─ Display instant answer (no API call)
       ↓
Alternative: User asks: "Can I afford to buy a laptop?"
       ↓
POST /api/chat with query
       ↓
chatService.chatWithWallet():
├─ Fetch user's 200 recent transactions
├─ Build transaction history context
├─ Call Gemini API with system instruction:
│  "Analyze: User income ₹50k, spending ₹35k, net ₹15k"
├─ Gemini returns: "Yes, with ₹15k savings you can afford it"
└─ Return response to frontend
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ 5. MANUAL CATEGORY CORRECTION                               │
├─────────────────────────────────────────────────────────────┤
User marks "AMAZON PURCHASE" as "Investment" (wrong)
       ↓
Frontend: Calls apiFetch('/transactions/{id}/correct', ...)
       ↓
POST /api/transactions/{id}/correct
├─ Update Transaction: category = "Shopping"
├─ Create UserCorrection record
└─ Return updated transaction
       ↓
System learns: Amazon → Shopping (for future batches)
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ 6. SMS IMPORT                                               │
├─────────────────────────────────────────────────────────────┤
User pastes SMS:
"HDFC Bank: Rs 500 spent at ZOMATO. SBI: Rs 25000 deposit"
       ↓
POST /api/transactions/sms
       ↓
smsProcessor.processSMSText():
├─ Call Gemini API: "Extract transactions from SMS"
├─ Response: [{ date, description, amount, type }]
└─ Return array
       ↓
categorizeBatch() on SMS transactions
       ↓
Save to Transaction collection
       ↓
Dashboard updates automatically
└─────────────────────────────────────────────────────────────┘
```

---

## 14. Performance Optimization

### **Frontend Caching (React Query)**
```javascript
useQuery({
  queryKey: ['dashboard'],
  queryFn: () => apiFetch('/analysis/dashboard'),
  staleTime: 5 * 60 * 1000,    // 5 minutes before refetch
  cacheTime: 10 * 60 * 1000,   // Keep in memory 10 min
});

// Manual invalidation on upload:
queryClient.invalidateQueries({ queryKey: ['dashboard'] });
```

### **Backend Optimizations**
```javascript
// 1. Batch processing (50 transactions per API call)
categorizeBatch(transactions.slice(0, 50));

// 2. Parallel post-processing (async/await)
await Promise.all([
  detectRecurringAI(userId),
  calculateScores(userId),
  generateSummary(userId)
]);

// 3. Database indexing (Mongoose)
transactionSchema.index({ user_id: 1, date: -1 });
transactionSchema.index({ category: 1 });

// 4. Fallback mechanisms (no 500 errors)
Try Gemini → Try fallback → Return local result
```

---

## 15. Deployment Checklist

```
Environment Setup:
├── .env configured with:
│   ├── GEMINI_API_KEY (from Google Cloud)
│   ├── MONGODB_URI (MongoDB Atlas or local)
│   ├── JWT_SECRET (strong random string)
│   └── NODE_ENV=production
├── MongoDB Atlas cluster created
├── Google Cloud Project with Gemini API enabled
└── Frontend CORS configured for production domain

Build:
├── npm run build (frontend bundle)
├── npm run build --prefix server (if needed)
└── Verify build output in dist/

Server:
├── node server/index.js (or PM2)
├── PORT=5000
├── HTTPS enabled (Let's Encrypt)
└── Reverse proxy (Nginx/Apache)

Monitoring:
├── Error logging (Sentry)
├── API rate limiting (express-rate-limit)
├── Database backups (MongoDB Atlas)
└── Error alerts on API failures
```

---

## Summary Table

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Frontend** | React 18 + TypeScript | UI/UX |
| **Build Tool** | Vite | Fast dev + production builds |
| **UI Library** | shadcn/ui + TailwindCSS | Components & styling |
| **Data Fetch** | TanStack Query | Caching & sync |
| **Routing** | React Router v6 | Client-side navigation |
| **Backend** | Express.js | REST API server |
| **Database** | MongoDB + Mongoose | Data persistence |
| **AI/LLM** | Google Gemini API | Categorization, summaries, chat |
| **Auth** | JWT + bcryptjs | User authentication |
| **File Upload** | Multer | Handle PDF/CSV uploads |
| **PDF Parse** | pdf-parse + pdfkit | Extract text from PDFs |
| **CSV Parse** | csv-parser | Parse CSV files |
| **Charts** | Recharts | Data visualization |
| **Security** | Helmet + CORS | HTTP security |

---

## Conclusion

**Insightful Wallet** is a **full-stack fintech application** that combines:
- ✅ Modern React frontend with real-time charts
- ✅ Express.js backend with AI-powered analysis
- ✅ MongoDB for flexible data storage
- ✅ Google Gemini API for LLM inference (NO RAG)
- ✅ Smart fallback mechanisms for reliability
- ✅ Privacy-first approach (no bank linking)
- ✅ Multi-format file support (PDF, CSV, SMS)

All components work together to provide users with **instant financial insights** without exposing their sensitive data to third-party bank APIs.
