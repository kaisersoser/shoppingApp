# Shopping App - Proof of Concept

## Quick Start

This is a 2-week proof of concept to validate OCR price scanning accuracy.

### Goal
Test if we can reliably extract prices from photos of price tags with ≥85% accuracy.

### What to Do

1. **Read the Plan**: See `POC_PLAN.md` for complete details
2. **Set Up Environment**: Follow instructions below
3. **Build Simple Test App**: Basic camera + OCR integration
4. **Test in Real Stores**: Take 50+ photos of price tags
5. **Analyze Results**: Calculate accuracy metrics
6. **Make Decision**: Proceed with MVP or pivot

---

## Quick Setup (When Ready)

```bash
# Create the PoC project
npx create-expo-app shopping-poc --template blank
cd shopping-poc

# Install dependencies
npx expo install expo-camera expo-image-picker
npm install axios react-native-paper

# Run on your phone
npx expo start
# Scan QR code with Expo Go app
```

---

## Project Structure

```
shopping-poc/
├── App.js                    # Main entry point
├── screens/
│   ├── CameraScreen.js      # Take photo
│   ├── TestResultScreen.js  # Show OCR results
│   └── HistoryScreen.js     # View all tests
├── services/
│   ├── googleVision.js      # Google Vision API
│   ├── tesseract.js         # Tesseract.js (offline)
│   └── priceParser.js       # Price extraction
├── utils/
│   └── testLogger.js        # Log test results
└── test-images/             # Sample test images
```

---

## Google Cloud Vision API Setup

1. Go to https://console.cloud.google.com/
2. Create new project: "shopping-app-poc"
3. Enable "Cloud Vision API"
4. Create API Key under Credentials
5. Copy API key to `services/googleVision.js`

**Free Tier**: 1,000 requests/month free

---

## Testing Protocol

### Week 1
- [ ] Day 1-2: Setup environment, test API
- [ ] Day 3-5: Build test app
- [ ] Day 6-7: Test 20 images (ideal conditions)

### Week 2
- [ ] Day 8-10: Test 30+ images (various conditions)
- [ ] Day 11-12: Compare OCR providers
- [ ] Day 13-14: Analyze & report

---

## Success Criteria

- ✅ Overall accuracy ≥85%
- ✅ Common scenarios ≥90%
- ✅ Response time <5 seconds
- ✅ Cost per scan <$0.01

**If achieved → Proceed with MVP**
**If 70-85% → Try optimizations**
**If <70% → Consider alternatives**

---

## Test Scenarios

1. **Ideal conditions** (10 images): Good lighting, straight-on, clear font
2. **Common conditions** (15 images): Normal store lighting, slight angles
3. **Challenging** (15 images): Low light, curved surfaces, glare
4. **Edge cases** (10 images): Extreme angles, blur, occlusion

---

## Sample Test Log

| Test ID | Store | Item | Actual Price | Detected Price | Correct? | Notes |
|---------|-------|------|--------------|----------------|----------|-------|
| 001 | Walmart | Milk | $3.99 | $3.99 | ✅ | Perfect |
| 002 | Target | Bread | $4.50 | $4.50 | ✅ | Good |
| 003 | Kroger | Cheese | $7.99 | $799 | ❌ | Missed decimal |

Track in Google Sheets for easy analysis.

---

## Next Steps After PoC

### If Successful (≥85%)
1. Start MVP development (see SHOPPING_APP_PLAN.md)
2. Implement full app features
3. Add shopping history & recommendations
4. Launch beta in 6 weeks

### If Needs Work (70-85%)
1. Try image preprocessing
2. Test multiple OCR providers
3. Add manual confirmation step
4. Re-test in 1 week

### If Not Viable (<70%)
1. Keep manual price entry as primary
2. Add voice input alternative
3. Consider barcode scanning instead
4. Keep OCR as future feature

---

## Resources

- **Detailed Plan**: POC_PLAN.md
- **Full App Plan**: SHOPPING_APP_PLAN.md
- **History Feature**: SHOPPING_HISTORY_FEATURE.md
- **Google Vision API**: https://cloud.google.com/vision/docs
- **Expo Docs**: https://docs.expo.dev/
- **React Native Camera**: https://docs.expo.dev/versions/latest/sdk/camera/

---

## Tips for Testing

1. **Good Photos**:
   - Hold phone steady
   - Ensure good lighting
   - Fill frame with price tag
   - Avoid glare and shadows

2. **Variety**:
   - Test different stores
   - Try various price formats
   - Include sale prices
   - Test handwritten tags

3. **Be Honest**:
   - Log all results (good and bad)
   - Note conditions for each test
   - Don't cherry-pick successes
   - Document edge cases

4. **Quick Iterations**:
   - Take 5-10 photos, test immediately
   - Adjust approach based on results
   - Try different angles/lighting
   - Learn what works best

---

## Questions to Answer

By end of PoC, you should know:

- ✅ What's the accuracy rate?
- ✅ What conditions work best?
- ✅ What's the cost per scan?
- ✅ How fast is processing?
- ✅ Do users find it valuable?
- ✅ Should we build this feature?
- ✅ What's the fallback strategy?

---

## Budget

- **Development time**: 40-60 hours over 2 weeks
- **Google Cloud Vision**: $0-5 (free tier covers testing)
- **No other costs**

**Total: ~$5 for 2 weeks of validation**

---

## Timeline

```
Week 1: Setup + Initial Testing
Mon-Tue: Environment + API
Wed-Thu: Build test app
Fri-Sat: Test 20 images
Sun:     Review results

Week 2: Comprehensive Testing + Decision
Mon-Tue: Test 30+ images
Wed:     Edge cases
Thu:     Analysis
Fri:     Optimization
Weekend: Report + Decision
```

---

## Decision Tree

```
Start PoC
    |
    v
Test 50+ images
    |
    v
Calculate accuracy
    |
    ├──> ≥85% ──> ✅ Proceed with MVP
    |
    ├──> 70-85% ──> ⚠️ Try optimizations
    |                  └─> Re-test
    |
    └──> <70% ──> ❌ Pivot to alternatives
                      - Manual entry + voice
                      - Barcode scanning
                      - Database lookup
```

---

**Ready to start? Follow POC_PLAN.md for detailed instructions!**

**Document Version:** 1.0
**Last Updated:** 2025-11-28
**Timeline:** 2 weeks
**Budget:** $0-5
