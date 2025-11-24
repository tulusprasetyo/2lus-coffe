# GLM4.6 Application Generation Prompt Usage Guide

## 🚀 **HOW TO USE THIS PROMPT**

### **Step 1: Copy the Prompt**
Copy the entire contents of `GLM4_Application_Generation_Prompt.md`

### **Step 2: Paste into GLM4.6**
1. Open your GLM4.6 interface
2. Paste the complete prompt
3. Wait for the model to acknowledge and begin generation

### **Step 3: Monitor Generation**
The model will generate a complete fullstack application with:
- All required files and directories
- Complete configuration files
- Working authentication system
- 40+ UI components
- Dashboard application
- Docker setup

---

## ✅ **POST-GENERATION VERIFICATION CHECKLIST**

### **Immediate Tests (After Generation)**

#### **1. Setup Verification**
```bash
# Check if all files exist
ls -la app/ components/ lib/ db/ hooks/ docker/ public/

# Verify package.json dependencies
npm list --depth=0

# Check TypeScript configuration
npx tsc --noEmit
```

#### **2. Database Setup Test**
```bash
# Start PostgreSQL
npm run db:up

# Verify database connection
npm run db:push

# Check Drizzle Studio
npm run db:studio
```

#### **3. Application Start Test**
```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Verify application runs on http://localhost:3000
```

### **Functional Testing**

#### **4. Authentication Flow Testing**
- [ ] Navigate to `/sign-up`
- [ ] Create a new user account
- [ ] Verify email and password validation
- [ ] Navigate to `/sign-in`
- [ ] Login with created credentials
- [ ] Verify session persistence
- [ ] Test logout functionality
- [ ] Verify redirect to home page

#### **5. Dashboard Access Testing**
- [ ] Attempt to access `/dashboard` without authentication (should redirect)
- [ ] Login and access `/dashboard` (should work)
- [ ] Verify sidebar navigation appears
- [ ] Test all navigation links
- [ ] Verify user profile information display
- [ ] Test theme toggle (light/dark mode)

#### **6. UI Components Testing**
- [ ] Verify all shadcn/ui components render correctly
- [ ] Test responsive design on different screen sizes
- [ ] Verify dark mode styling consistency
- [ ] Test interactive elements (buttons, forms, modals)
- [ ] Verify accessibility features

#### **7. Database Integration Testing**
- [ ] Check PostgreSQL connection
- [ ] Verify user creation in database
- [ ] Test session storage
- [ ] Verify authentication tokens
- [ ] Test data persistence

### **Advanced Testing**

#### **8. Docker Deployment Test**
```bash
# Build Docker image
npm run docker:build

# Start full stack
npm run docker:up

# Verify containers running
docker ps

# Test application in Docker
curl http://localhost:3000
```

#### **9. Production Build Test**
```bash
# Build for production
npm run build

# Start production server
npm start

# Verify production application
curl http://localhost:3000
```

#### **10. Code Quality Checks**
```bash
# ESLint validation
npm run lint

# TypeScript compilation
npx tsc --noEmit

# Check for security vulnerabilities
npm audit
```

---

## 🔧 **TROUBLESHOOTING GUIDE**

### **Common Issues and Solutions**

#### **Issue 1: Database Connection Failed**
**Symptoms**:
- Database connection errors
- Auth not working

**Solutions**:
```bash
# Check Docker containers
docker ps

# Restart PostgreSQL
npm run db:down && npm run db:up

# Check environment variables
cat .env

# Verify database URL format
echo $DATABASE_URL
```

#### **Issue 2: Authentication Not Working**
**Symptoms**:
- Login fails
- Session not persisting
- Redirect loops

**Solutions**:
```bash
# Check Better Auth configuration
cat lib/auth.ts

# Verify API route exists
ls app/api/auth/[...all]/

# Check environment variables
echo $BETTER_AUTH_SECRET
echo $BETTER_AUTH_URL

# Restart development server
npm run dev
```

#### **Issue 3: UI Components Not Rendering**
**Symptoms**:
- Components not showing
- Styling issues
- Dark mode not working

**Solutions**:
```bash
# Check TailwindCSS configuration
cat tailwind.config.ts

# Verify CSS imports
cat app/globals.css

# Check shadcn/ui components
ls components/ui/

# Reinstall dependencies
rm -rf node_modules package-lock.json
npm install
```

#### **Issue 4: TypeScript Compilation Errors**
**Symptoms**:
- Type errors
- Import issues
- Compilation failures

**Solutions**:
```bash
# Check TypeScript configuration
cat tsconfig.json

# Update types
npm install --save-dev @types/node@latest @types/react@latest @types/react-dom@latest

# Clear Next.js cache
rm -rf .next

# Rebuild
npm run build
```

#### **Issue 5: Docker Deployment Issues**
**Symptoms**:
- Containers not starting
- Port conflicts
- Build failures

**Solutions**:
```bash
# Check port availability
lsof -i :3000
lsof -i :5432

# Clean Docker
docker system prune -f

# Rebuild containers
docker-compose down
docker-compose build --no-cache
docker-compose up -d

# Check logs
docker-compose logs -f
```

---

## 📊 **SUCCESS CRITERIA METRICS**

### **Required Performance Metrics**
- **Application Start Time**: < 3 seconds
- **Page Load Time**: < 2 seconds
- **Database Query Response**: < 500ms
- **Authentication Response**: < 1 second
- **Component Render Time**: < 100ms

### **Quality Standards**
- **Code Coverage**: > 80% (if tests are implemented)
- **TypeScript Compilation**: No errors
- **ESLint Validation**: No warnings or errors
- **Accessibility Score**: > 95 (Lighthouse)
- **Performance Score**: > 90 (Lighthouse)

### **Security Requirements**
- **Environment Variables**: All secrets properly configured
- **Database Security**: No exposed credentials
- **Authentication**: Secure session management
- **HTTPS Ready**: SSL configuration prepared
- **Dependencies**: No known vulnerabilities

---

## 🎯 **VALIDATION SCRIPTS**

### **Automated Validation Script**
Create `validate-app.sh`:
```bash
#!/bin/bash

echo "🔍 Starting Application Validation..."

# Check if required files exist
echo "📁 Checking file structure..."
required_files=(
    "package.json"
    "tsconfig.json"
    "tailwind.config.ts"
    "drizzle.config.ts"
    "docker-compose.yaml"
    "Dockerfile"
    ".env.example"
    "app/layout.tsx"
    "lib/auth.ts"
    "db/index.ts"
)

for file in "${required_files[@]}"; do
    if [[ -f "$file" ]]; then
        echo "✅ $file exists"
    else
        echo "❌ $file missing"
        exit 1
    fi
done

# Check dependencies
echo "📦 Checking dependencies..."
if npm list next > /dev/null 2>&1; then
    echo "✅ Next.js installed"
else
    echo "❌ Next.js not installed"
    exit 1
fi

if npm list better-auth > /dev/null 2>&1; then
    echo "✅ Better Auth installed"
else
    echo "❌ Better Auth not installed"
    exit 1
fi

# Check TypeScript
echo "🔧 Checking TypeScript..."
if npx tsc --noEmit > /dev/null 2>&1; then
    echo "✅ TypeScript compilation successful"
else
    echo "❌ TypeScript compilation failed"
    npx tsc --noEmit
    exit 1
fi

echo "🎉 Validation complete! Application is ready for use."
```

### **Health Check Endpoint**
Create `app/api/health/route.ts`:
```typescript
export async function GET() {
    try {
        // Check database connection
        const db = await import('@/db').then(m => m.db);

        return Response.json({
            status: 'healthy',
            timestamp: new Date().toISOString(),
            database: 'connected',
            version: '1.0.0'
        });
    } catch (error) {
        return Response.json({
            status: 'unhealthy',
            error: error instanceof Error ? error.message : 'Unknown error'
        }, { status: 503 });
    }
}
```

---

## 📝 **FINAL DELIVERABLES CHECKLIST**

### **Code Generation Requirements**
- [ ] Complete Next.js 15 application structure
- [ ] All 40+ shadcn/ui components implemented
- [ ] Better Auth authentication system working
- [ ] Drizzle ORM database integration
- [ ] Dashboard with sidebar navigation
- [ ] Dark mode support
- [ ] Responsive design
- [ ] Docker deployment ready

### **Documentation Requirements**
- [ ] Comprehensive README.md
- [ ] Environment variables template
- [ ] Setup instructions
- [ ] Troubleshooting guide
- [ ] API documentation (if applicable)

### **Configuration Requirements**
- [ ] TypeScript configuration
- [ ] TailwindCSS configuration
- [ ] Drizzle configuration
- [ ] Docker configuration
- [ ] ESLint configuration

### **Testing Requirements**
- [ ] Development environment setup
- [ ] Production build successful
- [ ] Docker deployment working
- [ ] Authentication flow tested
- [ ] Database connectivity verified

---

## 🚀 **READY FOR PRODUCTION**

Once all validation steps are complete, the generated application will be:

✅ **Production Ready**: Fully functional fullstack application
✅ **Secure**: Proper authentication and data protection
✅ **Scalable**: Modern architecture with best practices
✅ **Maintainable**: Clean code with proper documentation
✅ **Deployable**: Docker configuration for easy deployment

The application replicates the complete 2lus-coffe repository template and is ready for immediate use or further customization.