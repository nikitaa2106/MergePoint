# Backend Implementation - Express.js + MongoDB (Detailed Guide)

---

## 📍 Part 1: Express.js Server Architecture

### **Server Entry Point (server/index.js)**

```javascript
import express from 'express';
import dotenv from 'dotenv';
import cors from 'cors';
import morgan from 'morgan';
import helmet from 'helmet';
import connectDB from './config/db.js';

// Route imports
import authRoutes from './routes/authRoutes.js';
import transactionRoutes from './routes/transactionRoutes.js';
import analysisRoutes from './routes/analysisRoutes.js';
import adminRoutes from './routes/adminRoutes.js';
import chatRoutes from './routes/chatRoutes.js';

// Load environment variables from .env file
dotenv.config({ path: '../.env' });

// Connect to MongoDB
connectDB();

const app = express();

// ===== MIDDLEWARE STACK =====
// 1. Security headers (Helmet)
app.use(helmet());

// 2. CORS - Allow frontend to communicate
app.use(cors());

// 3. HTTP Request Logger (Morgan)
app.use(morgan('dev'));  // Logs: GET /api/auth 200 5.234 ms

// 4. JSON body parser
app.use(express.json());

// ===== API ROUTES =====
app.use('/api/auth', authRoutes);           // Authentication
app.use('/api/transactions', transactionRoutes);  // Upload, fetch, correct
app.use('/api/analysis', analysisRoutes);   // Dashboard, scores
app.use('/api/admin', adminRoutes);         // Admin utilities
app.use('/api/chat', chatRoutes);           // Chatbot

// Health check route
app.get('/', (req, res) => {
    res.send('FinIQ API is running...');
});

// Error handling middleware
app.use((err, req, res, next) => {
    console.error('Error:', err.message);
    res.status(500).json({ message: err.message });
});

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => {
    console.log(`Server running in ${process.env.NODE_ENV} mode on port ${PORT}`);
});
```

**Middleware Explanation:**
- **Helmet**: Adds 15 security headers (prevents clickjacking, XSS, etc.)
- **CORS**: Allows `http://localhost:5173` (React frontend) to make requests
- **Morgan**: Logs every HTTP request (useful for debugging)
- **express.json()**: Parses incoming JSON request bodies

---

### **MongoDB Connection (server/config/db.js)**

```javascript
import mongoose from 'mongoose';
import dotenv from 'dotenv';

dotenv.config();

const connectDB = async () => {
    try {
        // Connect to MongoDB using URI from .env
        // MONGODB_URI=mongodb://localhost:27017/insightful-wallet
        const conn = await mongoose.connect(process.env.MONGODB_URI);
        
        console.log(`✅ MongoDB Connected: ${conn.connection.host}`);
        console.log(`Database: ${conn.connection.name}`);
    } catch (error) {
        console.error(`❌ MongoDB Connection Error: ${error.message}`);
        process.exit(1);  // Exit process if DB connection fails
    }
};

export default connectDB;
```

**Connection Flow:**
```
.env: MONGODB_URI=mongodb://localhost:27017/insightful-wallet
    ↓
connectDB() called in server/index.js
    ↓
Mongoose connects to MongoDB
    ↓
Collections auto-created when first document inserted
```

---

## 📍 Part 2: 5 API Route Groups

### **1️⃣ AUTH ROUTES (/api/auth)**

#### **File: server/routes/authRoutes.js**
```javascript
import express from 'express';
import { 
    registerUser, 
    loginUser, 
    getUserProfile, 
    updateUserProfile 
} from '../controllers/authController.js';
import { protect } from '../middleware/authMiddleware.js';

const router = express.Router();

// Public routes (no authentication required)
router.post('/register', registerUser);     // POST /api/auth/register
router.post('/login', loginUser);           // POST /api/auth/login

// Protected routes (require valid JWT token)
router.get('/profile', protect, getUserProfile);      // GET /api/auth/profile
router.put('/profile', protect, updateUserProfile);   // PUT /api/auth/profile

export default router;
```

#### **File: server/controllers/authController.js**

**Register Endpoint:**
```javascript
export const registerUser = async (req, res) => {
    try {
        const { name, email, password } = req.body;

        // Step 1: Check if user already exists
        const userExists = await User.findOne({ email });
        if (userExists) {
            return res.status(400).json({ message: 'User already exists' });
        }

        // Step 2: Create new user (password hashed by pre-save hook)
        const user = await User.create({
            name,
            email,
            password_hash: password,  // Pre-save middleware will hash this
        });

        // Step 3: Return user data + JWT token
        if (user) {
            res.status(201).json({
                _id: user._id,
                name: user.name,
                email: user.email,
                role: user.role,
                token: generateToken(user._id),  // JWT token valid for 30 days
            });
        }
    } catch (error) {
        res.status(500).json({ message: error.message });
    }
};

// Helper function to generate JWT
const generateToken = (id) => {
    return jwt.sign(
        { id },                                    // Payload
        process.env.JWT_SECRET,                    // Secret from .env
        { expiresIn: '30d' }                       // Expires in 30 days
    );
};
```

**Login Endpoint:**
```javascript
export const loginUser = async (req, res) => {
    try {
        const { email, password } = req.body;

        // Step 1: Find user by email
        const user = await User.findOne({ email });

        // Step 2: Verify password using bcrypt comparison
        if (user && (await user.matchPassword(password))) {
            // Password is correct
            res.json({
                _id: user._id,
                name: user.name,
                email: user.email,
                role: user.role,
                token: generateToken(user._id),
            });
        } else {
            // Invalid email or password
            res.status(401).json({ message: 'Invalid email or password' });
        }
    } catch (error) {
        res.status(500).json({ message: 'Server error during login' });
    }
};
```

**Password Hashing Flow (User.js model):**
```javascript
userSchema.pre('save', async function (next) {
    // Skip if password not modified
    if (!this.isModified('password_hash')) {
        return next();
    }

    // Hash password before saving
    const salt = await bcrypt.genSalt(10);  // 10 salt rounds (slower = more secure)
    this.password_hash = await bcrypt.hash(this.password_hash, salt);
    next();
});

userSchema.methods.matchPassword = async function (enteredPassword) {
    return await bcrypt.compare(enteredPassword, this.password_hash);
};
```

**Example Flow:**
```
Frontend: POST /api/auth/register
Body: { name: "John", email: "john@example.com", password: "password123" }
    ↓
authController.registerUser():
  1. Check if email exists
  2. Create user with password_hash
  3. Pre-save hook:
     - Generate salt (bcryptjs)
     - Hash password: bcrypt.hash("password123", salt)
     - Store hashed value in DB
  4. Generate JWT: jwt.sign({ id: user._id }, JWT_SECRET)
  5. Return: { token: "eyJhbGc...", user: {...} }
    ↓
Frontend: localStorage.setItem('token', token)
    ↓
All future requests include: Authorization: Bearer eyJhbGc...
```

---

### **Authentication Middleware (server/middleware/authMiddleware.js)**

```javascript
import jwt from 'jsonwebtoken';
import User from '../models/User.js';

const protect = async (req, res, next) => {
    let token;

    // Step 1: Extract token from Authorization header
    if (req.headers.authorization && req.headers.authorization.startsWith('Bearer')) {
        token = req.headers.authorization.split(' ')[1];
        // "Authorization: Bearer eyJhbGc..." → Extract "eyJhbGc..."
    }

    try {
        // Step 2: Verify JWT signature
        const decoded = jwt.verify(token, process.env.JWT_SECRET);
        // If invalid or expired → throws error

        // Step 3: Fetch user from DB using decoded ID
        req.user = await User.findById(decoded.id).select('-password_hash');
        // Select all fields EXCEPT password_hash

        next();  // Proceed to route handler
    } catch (error) {
        res.status(401).json({ message: 'Not authorized, token failed' });
    }

    if (!token) {
        res.status(401).json({ message: 'Not authorized, no token' });
    }
};

const admin = (req, res, next) => {
    // Check if user has Admin role
    if (req.user && req.user.role === 'Admin') {
        next();
    } else {
        res.status(403).json({ message: 'Not authorized as an admin' });
    }
};

export { protect, admin };
```

**Middleware Usage:**
```javascript
// Public route (no middleware)
router.post('/register', registerUser);

// Protected route (requires valid JWT)
router.get('/profile', protect, getUserProfile);
//        ↑ This middleware checks JWT

// Admin-only route
router.get('/stats', protect, admin, getStats);
//                    ↑ Auth check  ↑ Admin check
```

---

### **2️⃣ TRANSACTION ROUTES (/api/transactions)**

#### **File: server/routes/transactionRoutes.js**

```javascript
import express from 'express';
import multer from 'multer';
import { protect } from '../middleware/authMiddleware.js';
import { Transaction, UploadedFile } from '../models/Transaction.js';
import { processCSV, processPDF } from '../services/fileProcessor.js';
import { categorizeBatch } from '../services/aiEngine.js';
import { detectRecurringAI, calculateScores, generateSummary } from '../services/analyticsService.js';
import fs from 'fs';

const router = express.Router();

// ===== MULTER CONFIGURATION (FILE UPLOAD) =====
const upload = multer({ 
    dest: 'uploads/',                                    // Temp storage location
    limits: { fileSize: 10 * 1024 * 1024 },              // 10MB max
    fileFilter: (req, file, cb) => {
        // Only allow PDF and CSV
        const allowed = ['application/pdf', 'text/csv'];
        if (allowed.includes(file.mimetype)) {
            cb(null, true);
        } else {
            cb(new Error('Only PDF/CSV files allowed'));
        }
    }
});

// ===== TRANSACTION ROUTES =====

// 1. UPLOAD FILES (PDF/CSV)
router.post('/upload', protect, upload.array('files'), async (req, res) => {
    // protect middleware ensures user is authenticated
    // upload.array('files') processes multiple files
    
    const files = req.files;  // Files processed by Multer
    try {
        if (!files || files.length === 0) {
            return res.status(400).json({ message: 'No files uploaded' });
        }

        console.log(`📁 Received ${files.length} files for processing`);

        let totalCount = 0;
        const allTransactions = [];

        // ===== PROCESS EACH FILE =====
        for (const file of files) {
            console.log(`⚙️ Processing: ${file.originalname}, size: ${file.size} bytes`);

            // Create UploadedFile record to track upload
            const uploadedFile = await UploadedFile.create({
                user_id: req.user._id,
                file_name: file.originalname,
                file_type: file.mimetype,
                processing_status: 'Processing',
            });

            let transactionsData = [];
            try {
                // Determine file type and process accordingly
                if (file.mimetype === 'text/csv' || file.originalname.endsWith('.csv')) {
                    // CSV Processing
                    transactionsData = await processCSV(
                        file.path,           // File path in uploads/
                        req.user._id,        // Associate with user
                        uploadedFile._id     // Associate with upload record
                    );
                } else if (file.mimetype === 'application/pdf') {
                    // PDF Processing
                    transactionsData = await processPDF(
                        file.path,
                        req.user._id,
                        uploadedFile._id
                    );
                } else {
                    // Unsupported format
                    uploadedFile.processing_status = 'Failed';
                    await uploadedFile.save();
                    if (fs.existsSync(file.path)) fs.unlinkSync(file.path);
                    continue;
                }

                // Extracted transactions
                allTransactions.push(...transactionsData);
                uploadedFile.processing_status = 'Completed';
                await uploadedFile.save();
                
            } catch (err) {
                console.error(`❌ Error processing ${file.originalname}:`, err);
                uploadedFile.processing_status = 'Failed';
                await uploadedFile.save();
            }

            // Delete file from disk after processing (privacy)
            if (fs.existsSync(file.path)) {
                fs.unlinkSync(file.path);
            }
        }

        // ===== CATEGORIZE & SAVE TRANSACTIONS =====
        if (allTransactions.length > 0) {
            console.log(`🤖 AI Categorizing ${allTransactions.length} transactions...`);
            
            // Call AI to categorize all transactions
            const categorizedTransactions = await categorizeBatch(allTransactions);
            
            // Bulk insert into DB
            await Transaction.insertMany(categorizedTransactions);
            totalCount = categorizedTransactions.length;
            console.log(`✅ Saved ${totalCount} transactions to DB`);
        }

        // ===== POST-PROCESSING (Parallel) =====
        await Promise.all([
            detectRecurringAI(req.user._id),       // Find subscriptions
            calculateScores(req.user._id),         // Compute health score
            generateSummary(req.user._id)          // Generate AI summary
        ]);

        // Return success response
        res.status(200).json({
            message: `${files.length} files processed successfully`,
            count: totalCount
        });

    } catch (error) {
        // Cleanup files on error
        if (req.files) {
            req.files.forEach(f => {
                if (fs.existsSync(f.path)) fs.unlinkSync(f.path);
            });
        }
        res.status(500).json({ message: error.message });
    }
});

// 2. GET ALL TRANSACTIONS
router.get('/', protect, async (req, res) => {
    const transactions = await Transaction.find({ user_id: req.user._id })
        .sort({ date: -1 });  // Latest first
    res.json(transactions);
});

// 3. CORRECT TRANSACTION CATEGORY
router.post('/:id/correct', protect, async (req, res) => {
    const { corrected_category } = req.body;
    
    // Find transaction
    const transaction = await Transaction.findById(req.params.id);

    // Security check: Ensure user owns this transaction
    if (!transaction || transaction.user_id.toString() !== req.user._id.toString()) {
        return res.status(404).json({ message: 'Transaction not found' });
    }

    const original_category = transaction.category;
    transaction.category = corrected_category;
    await transaction.save();

    // Log the correction for ML training
    await UserCorrection.create({
        transaction_id: transaction._id,
        user_id: req.user._id,
        original_category,
        corrected_category,
    });

    res.json({ message: 'Category updated', transaction });
});

// 4. RE-CATEGORIZE ALL TRANSACTIONS
router.post('/re-categorize-all', protect, async (req, res) => {
    try {
        const transactions = await Transaction.find({ user_id: req.user._id });
        if (transactions.length === 0) {
            return res.json({ message: 'No transactions to categorize' });
        }

        console.log(`🤖 Re-categorizing ${transactions.length} transactions...`);
        
        // Pass to AI engine
        const categorized = await categorizeBatch(transactions);

        // Bulk update
        for (const catTx of categorized) {
            await Transaction.findByIdAndUpdate(catTx._id, {
                category: catTx.category,
                bank_source: catTx.bank_source,
                ai_confidence_score: catTx.ai_confidence_score
            });
        }

        // Re-calculate scores after categorization changes
        await calculateScores(req.user._id);
        await generateSummary(req.user._id);

        res.json({ message: 'All transactions re-categorized successfully' });
    } catch (error) {
        res.status(500).json({ message: 'Failed to re-categorize transactions' });
    }
});

// 5. SMS TRANSACTION IMPORT
router.post('/sms', protect, async (req, res) => {
    try {
        const { smsText } = req.body;
        if (!smsText) return res.status(400).json({ message: 'No SMS text provided' });

        console.log(`📱 Processing SMS text for user: ${req.user._id}`);

        // Extract data from SMS using AI
        const extractedData = await processSMSText(smsText, req.user._id);
        
        // Categorize transactions
        const categorizedTransactions = await categorizeBatch(extractedData);

        if (categorizedTransactions.length > 0) {
            await Transaction.insertMany(categorizedTransactions);
            console.log(`✅ Saved ${categorizedTransactions.length} SMS transactions`);
        }

        // Trigger analysis
        await detectRecurringAI(req.user._id);
        await calculateScores(req.user._id);
        await generateSummary(req.user._id);

        res.status(200).json({
            message: 'SMS processed successfully',
            count: categorizedTransactions.length
        });
    } catch (error) {
        res.status(500).json({ message: error.message });
    }
});

export default router;
```

---

### **3️⃣ ANALYSIS ROUTES (/api/analysis)**

```javascript
router.get('/dashboard', protect, getDashboardData);
router.get('/summary', protect, getFinancialSummary);
router.get('/scores', protect, getFinancialScores);
router.get('/recurring', protect, getRecurringExpenses);
router.get('/notifications', protect, getNotifications);
router.get('/export', protect, getReportData);
router.delete('/data', protect, deleteUserData);      // GDPR: Delete all data
```

---

### **4️⃣ CHAT ROUTES (/api/chat)**

```javascript
router.post('/', protect, async (req, res) => {
    const { query } = req.body;
    const response = await chatWithWallet(req.user._id, query);
    res.json({ response });
});
```

---

### **5️⃣ ADMIN ROUTES (/api/admin)**

```javascript
router.get('/stats', protect, admin, getSystemStats);
router.get('/logs', protect, admin, getSystemLogs);
```

---

## 📍 Part 3: MongoDB Collections (8 Collections)

### **Collection 1: User**
```javascript
{
  _id: ObjectId("507f1f77bcf86cd799439011"),
  name: "John Doe",
  email: "john@example.com",
  password_hash: "$2a$10$hashed_password_here",  // bcrypt hashed
  role: "User",  // or "Admin"
  created_at: ISODate("2024-01-15T10:00:00.000Z"),
  updated_at: ISODate("2024-01-15T10:00:00.000Z")
}
```

**Mongoose Schema:**
```javascript
userSchema.pre('save', async function (next) {
    if (!this.isModified('password_hash')) return next();
    const salt = await bcrypt.genSalt(10);
    this.password_hash = await bcrypt.hash(this.password_hash, salt);
});
```

---

### **Collection 2: Transaction**
```javascript
{
  _id: ObjectId("507f1f77bcf86cd799439012"),
  user_id: ObjectId("507f1f77bcf86cd799439011"),  // Reference to User
  file_id: ObjectId("507f1f77bcf86cd799439013"),  // Reference to UploadedFile
  date: ISODate("2024-01-10T00:00:00.000Z"),
  description: "SWIGGY*ORDER123456",
  amount: 520,
  transaction_type: "debit",  // or "credit"
  balance: 10000,
  category: "Food & Dining",               // AI-assigned
  bank_source: "Primary Account",          // Detected bank
  ai_confidence_score: 0.95,               // 0-1 confidence
  created_at: ISODate("2024-01-15T10:00:00.000Z"),
  updated_at: ISODate("2024-01-15T10:00:00.000Z")
}
```

---

### **Collection 3: UploadedFile**
```javascript
{
  _id: ObjectId("507f1f77bcf86cd799439013"),
  user_id: ObjectId("507f1f77bcf86cd799439011"),
  file_name: "bank_statement_jan.pdf",
  file_type: "application/pdf",
  processing_status: "Completed",  // Pending, Processing, Completed, Failed
  upload_date: ISODate("2024-01-15T10:00:00.000Z"),
  created_at: ISODate("2024-01-15T10:00:00.000Z"),
  updated_at: ISODate("2024-01-15T10:00:00.000Z")
}
```

---

### **Collection 4: FinancialScore**
```javascript
{
  _id: ObjectId("507f1f77bcf86cd799439014"),
  user_id: ObjectId("507f1f77bcf86cd799439011"),
  score_value: 78,                  // 0-100 health score
  savings_ratio: 0.35,              // (Income - Expenses) / Income
  expense_stability: 0.8,           // Category consistency
  subscription_burden: 0.12,        // Recurring / Income
  calculation_date: ISODate("2024-01-15T10:00:00.000Z")
}
```

---

### **Collection 5: AISummary**
```javascript
{
  _id: ObjectId("507f1f77bcf86cd799439015"),
  user_id: ObjectId("507f1f77bcf86cd799439011"),
  summary_text: "Your financial health score is 78/100. Your 35% savings rate 
                 indicates disciplined spending. However, 5 active subscriptions 
                 are costing ₹4,000/month...",
  generated_at: ISODate("2024-01-15T10:00:00.000Z")
}
```

---

### **Collection 6: RecurringExpense**
```javascript
{
  _id: ObjectId("507f1f77bcf86cd799439016"),
  user_id: ObjectId("507f1f77bcf86cd799439011"),
  merchant_name: "NETFLIX SUBSCRIPTION",
  average_amount: 499,
  frequency: "Monthly",
  first_detected: ISODate("2023-11-15T00:00:00.000Z"),
  last_detected: ISODate("2024-01-15T00:00:00.000Z")
}
```

---

### **Collection 7: UserCorrection**
```javascript
{
  _id: ObjectId("507f1f77bcf86cd799439017"),
  transaction_id: ObjectId("507f1f77bcf86cd799439012"),
  user_id: ObjectId("507f1f77bcf86cd799439011"),
  original_category: "Others",
  corrected_category: "Food & Dining",
  timestamp: ISODate("2024-01-15T10:30:00.000Z")
}
```

---

### **Collection 8: Notification**
```javascript
{
  _id: ObjectId("507f1f77bcf86cd799439018"),
  user_id: ObjectId("507f1f77bcf86cd799439011"),
  notification_type: "alert",     // alert, info, success
  message: "Your spending exceeds budget for Food & Dining",
  is_read: false,
  created_at: ISODate("2024-01-15T10:00:00.000Z")
}
```

---

## 📍 Part 4: File Upload with Multer (Detailed)

### **What is Multer?**

**Multer** is a Node.js middleware for handling file uploads from HTML forms (multipart/form-data).

### **Multer Configuration in transactionRoutes.js**

```javascript
import multer from 'multer';

// Configuration
const upload = multer({
    // Where to store uploaded files temporarily
    dest: 'uploads/',

    // Maximum file size (10MB)
    limits: { 
        fileSize: 10 * 1024 * 1024   // 10MB = 10,485,760 bytes
    },

    // Validate file type
    fileFilter: (req, file, cb) => {
        // Only allow PDF and CSV
        const allowed = ['application/pdf', 'text/csv'];
        
        if (allowed.includes(file.mimetype)) {
            // Accept file
            cb(null, true);
        } else {
            // Reject file
            cb(new Error('Only PDF/CSV files allowed'));
        }
    }
});
```

### **Using Multer in Routes**

```javascript
// Single file upload
router.post('/single', upload.single('file'), (req, res) => {
    // req.file contains: { filename, path, mimetype, size, ... }
});

// Multiple files upload
router.post('/upload', protect, upload.array('files'), async (req, res) => {
    // req.files is an array of file objects
    // Each file has: { fieldname, originalname, encoding, mimetype, path, size }
});
```

### **Complete Upload Flow with Multer**

```
┌─────────────────────────────────────────────────────────┐
│ 1. USER SELECTS FILES IN FRONTEND                       │
├─────────────────────────────────────────────────────────┤
Frontend: <input type="file" accept=".pdf,.csv" multiple />
User selects: [statement1.pdf, statement2.csv]
    ↓
Frontend creates FormData:
const formData = new FormData();
formData.append('files', statement1.pdf);
formData.append('files', statement2.csv);

POST /api/transactions/upload with FormData
    ├─ Header: Content-Type: multipart/form-data
    └─ Header: Authorization: Bearer <JWT token>
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│ 2. MULTER PROCESSES THE REQUEST                         │
├─────────────────────────────────────────────────────────┤
Multer intercepts multipart request
    ↓
For each file:
  1. Validate mimetype:
     - "application/pdf" ✅
     - "text/csv" ✅
     - "image/jpeg" ❌ → Reject
  2. Check file size:
     - 5MB ✅
     - 15MB ❌ (exceeds 10MB limit)
  3. Save to disk:
     - uploads/a1b2c3d4e5f6g7h8   (random name)
     - uploads/i9j8k7l6m5n4o3p2   (random name)
  4. Create file object:
     {
       fieldname: 'files',
       originalname: 'statement1.pdf',
       encoding: '7bit',
       mimetype: 'application/pdf',
       path: 'uploads/a1b2c3d4e5f6g7h8',
       size: 245000
     }
    ↓
req.files = [file1, file2]
req.user = { _id: userId } (from protect middleware)
    ↓
Next handler executes
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│ 3. ROUTE HANDLER PROCESSES FILES                        │
├─────────────────────────────────────────────────────────┤
async (req, res) => {
    const files = req.files;  // Array of 2 files
    
    for (const file of files) {
        console.log(file.originalname);  // "statement1.pdf"
        console.log(file.path);          // "uploads/a1b2c3d4e5f6g7h8"
        
        // Determine file type
        if (file.mimetype === 'text/csv') {
            // Process CSV
            const data = await processCSV(file.path, req.user._id);
        } else if (file.mimetype === 'application/pdf') {
            // Process PDF
            const data = await processPDF(file.path, req.user._id);
        }
        
        // Delete file from disk after processing
        fs.unlinkSync(file.path);  // Remove temporary file
    }
}
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│ 4. RESPONSE SENT TO FRONTEND                            │
├─────────────────────────────────────────────────────────┤
res.json({
    message: "2 files processed successfully",
    count: 150  // Total transactions extracted
});

Frontend:
{
    "message": "2 files processed successfully",
    "count": 150
}
└─────────────────────────────────────────────────────────┘
```

### **File Object Structure After Multer Processing**

```javascript
req.file = {
    fieldname: 'file',                          // Form field name
    originalname: 'bank_statement.pdf',         // Original filename from user
    encoding: '7bit',                           // Encoding type
    mimetype: 'application/pdf',                // MIME type
    path: 'uploads/a1b2c3d4e5f6g7h8',          // Temp file path on disk
    size: 245000,                               // File size in bytes
    destination: 'uploads/',                    // Upload destination
    filename: 'a1b2c3d4e5f6g7h8'                // Generated filename
};
```

### **Error Handling in Multer**

```javascript
// Catch multer errors
router.post('/upload', (req, res, next) => {
    upload.array('files')(req, res, (err) => {
        if (err instanceof multer.MulterError) {
            if (err.code === 'LIMIT_FILE_SIZE') {
                return res.status(400).json({ message: 'File too large (max 10MB)' });
            }
            if (err.code === 'LIMIT_FILE_COUNT') {
                return res.status(400).json({ message: 'Too many files' });
            }
        } else if (err) {
            return res.status(400).json({ message: err.message });
        }
        next();
    });
}, async (req, res) => {
    // Handle request
});
```

---

## 📍 Part 5: Data Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    COMPLETE REQUEST FLOW                         │
└─────────────────────────────────────────────────────────────────┘

CLIENT SIDE (React Frontend)
┌──────────────────────────┐
│ 1. User logs in          │
│ 2. Gets JWT token        │
│ 3. localStorage.token=JWT│
└──────────────────────────┘
         ↓
    Fetch request with:
    - Header: Authorization: Bearer JWT
    - Body: FormData with files
         ↓

SERVER SIDE (Express Backend)
┌──────────────────────────────────────────────────────────────┐
│ 1. Multer Middleware                                         │
│    - Receive multipart/form-data                             │
│    - Validate file type (PDF/CSV)                            │
│    - Check file size (< 10MB)                                │
│    - Save to /uploads/ folder                                │
│    - Attach req.files = [file1, file2]                       │
└──────────────────────────────────────────────────────────────┘
         ↓
┌──────────────────────────────────────────────────────────────┐
│ 2. Auth Middleware (protect)                                 │
│    - Extract JWT from header                                 │
│    - Verify signature                                        │
│    - Fetch user from DB                                      │
│    - Attach req.user = { _id, name, email }                  │
└──────────────────────────────────────────────────────────────┘
         ↓
┌──────────────────────────────────────────────────────────────┐
│ 3. Route Handler                                             │
│    router.post('/upload', protect, upload.array(), handler)  │
│    - Now has req.files and req.user                          │
└──────────────────────────────────────────────────────────────┘
         ↓
┌──────────────────────────────────────────────────────────────┐
│ 4. Loop Through Files                                        │
│    for (const file of req.files) {                           │
│                                                              │
│    a) Create UploadedFile record in DB                       │
│       status = "Processing"                                  │
│                                                              │
│    b) Process file (CSV or PDF)                              │
│       - Read file from uploads/                              │
│       - Extract transactions                                 │
│       - Return [{ date, description, amount }, ...]          │
│                                                              │
│    c) Save UploadedFile status = "Completed"                 │
│                                                              │
│    d) Delete temp file from disk                             │
│       fs.unlinkSync(file.path)                               │
│    }                                                         │
└──────────────────────────────────────────────────────────────┘
         ↓
┌──────────────────────────────────────────────────────────────┐
│ 5. AI Categorization                                         │
│    - Batch all extracted transactions                        │
│    - Call Gemini API                                         │
│    - Get categories back                                     │
│    - Return categorized transactions                         │
└──────────────────────────────────────────────────────────────┘
         ↓
┌──────────────────────────────────────────────────────────────┐
│ 6. Database Save                                             │
│    - Transaction.insertMany(categorizedTx)                   │
│    - Bulk insert 100s of documents                           │
│    - Each linked to user_id and file_id                      │
└──────────────────────────────────────────────────────────────┘
         ↓
┌──────────────────────────────────────────────────────────────┐
│ 7. Post-Processing (Parallel)                                │
│    ├─ detectRecurringAI(userId)     → RecurringExpense       │
│    ├─ calculateScores(userId)       → FinancialScore         │
│    └─ generateSummary(userId)       → AISummary             │
└──────────────────────────────────────────────────────────────┘
         ↓
┌──────────────────────────────────────────────────────────────┐
│ 8. Response Sent                                             │
│    res.json({                                                │
│      message: "2 files processed successfully",              │
│      count: 150                                              │
│    })                                                        │
└──────────────────────────────────────────────────────────────┘
         ↓

FRONTEND (React)
┌──────────────────────────────────────────────────────────────┐
│ 1. Receive response                                          │
│ 2. Show toast: "150 transactions processed!"                 │
│ 3. React Query invalidates caches                            │
│ 4. Dashboard re-fetches data                                 │
│ 5. Charts update in real-time                                │
└──────────────────────────────────────────────────────────────┘
```

---

## 📍 Part 6: Database Relationships

### **Relationship Diagram**

```
┌──────────────┐
│     User     │
│ _id (PK)     │
│ name         │
│ email        │
│ password     │
└──────────────┘
      ↑ (One-to-Many)
      │
      ├─→ ┌──────────────────┐
      │   │   Transaction    │
      │   │ _id (PK)         │
      │   │ user_id (FK)     │←─┐
      │   │ file_id (FK)     │  │
      │   │ date             │  │
      │   │ description      │  │
      │   │ category         │  │
      │   └──────────────────┘  │
      │                         │
      ├─→ ┌──────────────────┐  │
      │   │  UploadedFile    │←─┘
      │   │ _id (PK)         │
      │   │ user_id (FK)     │
      │   │ file_name        │
      │   │ file_type        │
      │   │ status           │
      │   └──────────────────┘
      │
      ├─→ ┌──────────────────┐
      │   │ FinancialScore   │
      │   │ _id (PK)         │
      │   │ user_id (FK)     │
      │   │ score_value      │
      │   │ calculation_date │
      │   └──────────────────┘
      │
      ├─→ ┌──────────────────┐
      │   │   AISummary      │
      │   │ _id (PK)         │
      │   │ user_id (FK)     │
      │   │ summary_text     │
      │   │ generated_at     │
      │   └──────────────────┘
      │
      ├─→ ┌──────────────────┐
      │   │ RecurringExpense │
      │   │ _id (PK)         │
      │   │ user_id (FK)     │
      │   │ merchant_name    │
      │   │ frequency        │
      │   └──────────────────┘
      │
      └─→ ┌──────────────────┐
          │ Notification     │
          │ _id (PK)         │
          │ user_id (FK)     │
          │ message          │
          │ is_read          │
          └──────────────────┘

PK = Primary Key
FK = Foreign Key
```

### **Query Examples**

```javascript
// Get all transactions for a user
Transaction.find({ user_id: userId }).sort({ date: -1 });

// Get user with all transactions (populate)
User.findById(userId).populate('transactions');

// Count transactions by category
Transaction.countDocuments({ user_id: userId, category: 'Food & Dining' });

// Get latest financial score
FinancialScore.findOne({ user_id: userId }).sort({ calculation_date: -1 });

// Delete all user data (GDPR)
await Transaction.deleteMany({ user_id: userId });
await UploadedFile.deleteMany({ user_id: userId });
await FinancialScore.deleteMany({ user_id: userId });
await RecurringExpense.deleteMany({ user_id: userId });
```

---

## Summary

| Component | Purpose | Tech |
|-----------|---------|------|
| **Express Server** | Handle HTTP requests | Express.js |
| **Multer** | Process file uploads | multer |
| **Auth Middleware** | Protect routes with JWT | jsonwebtoken |
| **Auth Routes** | Register, login, profile | bcryptjs |
| **Transaction Routes** | Upload, fetch, correct | CSV/PDF processing |
| **Analysis Routes** | Dashboard, scores, summary | AI/LLM |
| **Chat Routes** | Chatbot queries | Gemini API |
| **Admin Routes** | System stats | MongoDB aggregation |
| **MongoDB** | Store all data | Mongoose ODM |
| **8 Collections** | Organize data | Relational model |

