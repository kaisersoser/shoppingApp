# ShoppingApp 🛒

A minimalist, mobile-first shopping list application with intelligent features:
- 📸 **Photo-based price scanning** (OCR)
- 🔄 **Real-time collaboration** with family/friends
- 📊 **Smart recommendations** based on shopping history
- 💰 **Budget tracking** with rolling totals
- 📱 **Offline-first** design

---

## 🚀 Project Status

**Current Phase:** Planning & Proof of Concept

We're starting with a 2-week PoC to validate OCR price scanning accuracy before building the full MVP.

---

## 📚 Documentation

### Planning Documents

1. **[SHOPPING_APP_PLAN.md](SHOPPING_APP_PLAN.md)** - Comprehensive plan
   - User personas & use cases
   - Complete UX design with wireframes
   - Tech stack (React Native + Firebase)
   - Required APIs & tools
   - 15+ feature ideas
   - Development timeline
   - Go-to-market strategy

2. **[POC_PLAN.md](POC_PLAN.md)** - 2-week proof of concept
   - Test OCR accuracy with real price tags
   - Build simple test app
   - Collect 50+ test images
   - Analyze results
   - Make go/no-go decision

3. **[POC_README.md](POC_README.md)** - Quick start for PoC
   - Setup instructions
   - Testing protocol
   - Success criteria
   - Decision tree

4. **[SHOPPING_HISTORY_FEATURE.md](SHOPPING_HISTORY_FEATURE.md)** - Smart recommendations
   - Automatic history saving
   - Pattern recognition algorithms
   - Recommendation system
   - Data models & implementation

5. **[CLAUDE.md](CLAUDE.md)** - AI assistant guide
   - Codebase structure
   - Development workflows
   - Coding conventions
   - Security best practices

---

## 🎯 Key Features

### Phase 1: MVP (6 weeks)
- ✅ Create & manage shopping lists
- ✅ Share lists with real-time sync
- ✅ Check off items while shopping
- ✅ **Photo-based price scanning** (OCR)
- ✅ Rolling total calculator
- ✅ **Shopping history & reuse lists** ⭐
- ✅ Budget tracking
- ✅ Offline mode

### Phase 2: Enhancements (4 weeks)
- ✅ **Smart recommendations** (pattern learning) ⭐
- ✅ Voice input
- ✅ Price history & trends
- ✅ Barcode scanner
- ✅ Push notifications
- ✅ Export receipts

### Phase 3: Advanced (Future)
- Recipe integration
- Store layouts & navigation
- Price comparison across stores
- Meal planning
- AI shopping assistant
- Social features

---

## 💻 Tech Stack

### Frontend
- **React Native** with Expo
- React Navigation
- React Native Paper (UI)
- AsyncStorage / MMKV

### Backend
- **Firebase**
  - Firestore (real-time database)
  - Authentication
  - Cloud Storage (images)
  - Cloud Functions (OCR processing)

### APIs & Services
- **Google Cloud Vision API** - OCR for price detection
- Tesseract.js - Offline OCR fallback
- Firebase Cloud Messaging - Push notifications

---

## 🏃‍♂️ Getting Started

### Option 1: Start with PoC (Recommended)

Validate the core technical assumption first:

```bash
# Read the PoC plan
cat POC_PLAN.md

# When ready, create PoC project
npx create-expo-app shopping-poc --template blank
cd shopping-poc
npx expo install expo-camera expo-image-picker
npm install axios react-native-paper

# Run on your phone
npx expo start
```

**Timeline:** 2 weeks
**Goal:** Achieve ≥85% OCR accuracy

### Option 2: Full MVP Development

If PoC is successful, proceed with full app:

```bash
# Create main project
npx create-expo-app shopping-app --template blank
cd shopping-app

# Install dependencies (see SHOPPING_APP_PLAN.md for full list)
npx expo install expo-camera expo-image-picker
npm install firebase react-query zustand

# Set up Firebase (see plan for instructions)

# Run
npx expo start
```

**Timeline:** 6 weeks for MVP
**See:** SHOPPING_APP_PLAN.md for detailed breakdown

---

## 📊 Success Metrics

### PoC Success Criteria
- ✅ OCR accuracy ≥85%
- ✅ Response time <5 seconds
- ✅ Cost per scan <$0.01
- ✅ Works in typical store conditions

### MVP Success Criteria
- 📱 App launch <2 seconds
- 🔄 Real-time sync <1 second
- 📴 100% functional offline (except OCR)
- ⭐ App store rating >4.0
- 📊 Day 7 retention >40%

---

## 🎨 Design Principles

1. **Minimalism** - Clean, uncluttered interface
2. **Speed** - < 3 taps to any action
3. **One-handed** - Optimized for thumb zone
4. **Offline-first** - Works without internet
5. **Collaborative** - Real-time sync feels instant

---

## 💡 Unique Selling Points

vs. AnyList, Out of Milk, Google Keep:

1. 📸 **Photo price scanning** - Only app with automatic OCR
2. 🧠 **Smart recommendations** - Learn patterns, suggest lists
3. ⚡ **Minimalist UX** - Fastest, simplest interface
4. 🔄 **Best-in-class sync** - Real-time collaboration
5. 💵 **Rolling total** - See spending as you shop

---

## 📈 Development Timeline

```
Week 1-2:  PoC - Test OCR accuracy
Week 3-4:  Foundation - Auth, navigation, UI
Week 5-6:  Core Features - Lists, items, sync
Week 7-8:  Polish - OCR, offline, history
Week 9:    Beta testing
Week 10:   Public launch (App Store + Play Store)
Week 11-14: Phase 2 - Recommendations, voice, etc.
```

---

## 💰 Cost Estimates

### Development (Solo)
- PoC: 40-60 hours (2 weeks)
- MVP: 150-200 hours (6 weeks)
- Phase 2: 100-150 hours (4 weeks)

### Operating Costs (Monthly)
- Startup (<1K users): ~$10/month
- Growing (1-10K users): ~$60-185/month
- Scale (10K+ users): ~$650-1,000+/month

### Monetization
- **Free Tier**: 5 lists, 10 scans/day, ads
- **Premium**: $4.99/month - unlimited, ad-free, advanced features
- **Target**: 5-10% conversion rate

---

## 🔐 Security & Privacy

- ✅ Firebase Authentication (email + social login)
- ✅ Data encrypted at rest and in transit
- ✅ User data never shared with third parties
- ✅ GDPR compliant (data export/deletion)
- ✅ Shopping history stays private
- ✅ Opt-out of recommendations anytime

---

## 🧪 Testing Strategy

### PoC Testing
- 50+ real price tag photos
- Multiple stores and conditions
- Calculate accuracy metrics
- Compare OCR providers

### MVP Testing
- Unit tests (Jest)
- Integration tests (React Native Testing Library)
- E2E tests (Detox)
- Beta testing (50-100 users)
- Dog-fooding (use it ourselves)

---

## 📝 Next Steps

### This Week
1. ✅ Read POC_PLAN.md
2. ✅ Set up Google Cloud Vision API
3. ✅ Create test environment
4. ✅ Build simple camera app
5. ✅ Test with 5-10 sample images

### Next 2 Weeks
1. Complete PoC testing (50+ images)
2. Analyze results
3. Make go/no-go decision
4. If successful → Start MVP development

### First Month
1. Build MVP core features
2. Implement shopping history
3. Test with beta users
4. Iterate based on feedback

---

## 🤝 Contributing

This is a solo project for now, but feedback is welcome!

If you have ideas or suggestions:
1. Check existing documentation first
2. Consider the minimalist philosophy
3. Focus on features that save time
4. Keep it simple and fast

---

## 📖 Learning Resources

- [React Native Docs](https://reactnative.dev/)
- [Expo Docs](https://docs.expo.dev/)
- [Firebase Docs](https://firebase.google.com/docs)
- [Google Vision API](https://cloud.google.com/vision/docs)
- [React Query](https://tanstack.com/query/latest)

---

## 🎯 Project Goals

1. **Validate PoC** - Confirm OCR works reliably
2. **Build MVP** - Launch in 10 weeks
3. **Get 100 users** - Initial user base
4. **Iterate** - Improve based on feedback
5. **Grow** - 1,000 users by Month 6
6. **Monetize** - Convert 5-10% to premium

---

## 📧 Contact

For questions or feedback, open an issue or discussion.

---

## 📄 License

To be determined (currently private/personal project)

---

**Current Status:** 🟡 Planning & PoC Phase
**Last Updated:** 2025-11-28
**Version:** 0.1.0 (Pre-alpha)

---

## 🗺️ Roadmap

- [x] Complete comprehensive planning
- [x] Design UX and features
- [x] Create PoC plan
- [x] Design shopping history & recommendations
- [ ] **→ Execute 2-week PoC** (Current)
- [ ] Analyze PoC results
- [ ] Make go/no-go decision
- [ ] Start MVP development (Week 3-8)
- [ ] Beta testing (Week 9)
- [ ] Public launch (Week 10)
- [ ] Phase 2 features (Week 11-14)
- [ ] 100 users milestone
- [ ] 1,000 users milestone

---

**Let's build something amazing! 🚀**
