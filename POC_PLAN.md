# Shopping App - Proof of Concept (PoC) Plan

## Objective

Validate the core technical assumption: **Can we reliably extract prices from photos of price tags in real-world shopping conditions?**

**Success Criteria:** Achieve ≥85% accuracy on price detection across various lighting conditions, fonts, and price tag styles.

---

## Timeline: 2 Weeks

### Week 1: Setup & Basic Testing
- Days 1-2: Environment setup & API testing
- Days 3-5: Build simple test app
- Days 6-7: Initial testing & data collection

### Week 2: Advanced Testing & Analysis
- Days 8-10: Test edge cases & different scenarios
- Days 11-12: Compare OCR providers
- Days 13-14: Analyze results & make decision

---

## Phase 1: Environment Setup (Day 1-2)

### 1.1 Create React Native PoC Project

```bash
# Initialize Expo project
npx create-expo-app shopping-poc --template blank

cd shopping-poc

# Install required packages
npx expo install expo-camera expo-media-library expo-image-picker
npm install axios react-native-paper

# Install Firebase (optional for now)
npm install firebase
```

### 1.2 Set Up Google Cloud Vision API

**Steps:**
1. Go to Google Cloud Console (console.cloud.google.com)
2. Create new project: "shopping-app-poc"
3. Enable Cloud Vision API
4. Create credentials (API Key)
5. Set up billing (Free tier: 1,000 requests/month)

**Alternative:** Test locally without API first using sample images

### 1.3 Set Up Test Environment

**Create test structure:**
```
shopping-poc/
├── App.js                    # Main app
├── screens/
│   ├── CameraScreen.js      # Take photo
│   ├── TestResultScreen.js  # Show results
│   └── HistoryScreen.js     # View all tests
├── services/
│   ├── googleVision.js      # Google Vision API
│   ├── tesseract.js         # Tesseract.js (offline)
│   └── priceParser.js       # Price extraction logic
├── utils/
│   └── testLogger.js        # Log test results
└── test-images/             # Sample images for testing
```

---

## Phase 2: Build Simple Test App (Day 3-5)

### 2.1 Core Features

**Screen 1: Camera**
```
┌─────────────────────────────┐
│  Price Scanner PoC          │
├─────────────────────────────┤
│                             │
│    [CAMERA VIEWFINDER]      │
│                             │
│    ┌─────────────┐          │
│    │  Aim at     │          │
│    │  price tag  │          │
│    └─────────────┘          │
│                             │
│                             │
│  ┌──────────────────────┐  │
│  │   Capture Photo      │  │
│  └──────────────────────┘  │
│                             │
│  ┌──────────────────────┐  │
│  │   Pick from Gallery  │  │
│  └──────────────────────┘  │
└─────────────────────────────┘
```

**Screen 2: Results**
```
┌─────────────────────────────┐
│  ← Test Result              │
├─────────────────────────────┤
│                             │
│  [CAPTURED IMAGE]           │
│                             │
│  ─────────────────────────  │
│                             │
│  Google Vision API          │
│  Detected: $7.99            │
│  Confidence: 94%            │
│  Time: 2.3s                 │
│  Status: ✅ Success         │
│                             │
│  ─────────────────────────  │
│                             │
│  Tesseract.js               │
│  Detected: $7.99            │
│  Confidence: 78%            │
│  Time: 4.1s                 │
│  Status: ✅ Success         │
│                             │
│  ─────────────────────────  │
│                             │
│  Actual Price: $____        │
│  [Correct] [Wrong] [Retry]  │
│                             │
└─────────────────────────────┘
```

### 2.2 Implementation

**CameraScreen.js:**
```javascript
import React, { useState } from 'react';
import { View, Button, Image } from 'react-native';
import * as ImagePicker from 'expo-image-picker';
import { Camera } from 'expo-camera';

export default function CameraScreen({ navigation }) {
  const [hasPermission, setHasPermission] = useState(null);

  React.useEffect(() => {
    (async () => {
      const { status } = await Camera.requestCameraPermissionsAsync();
      setHasPermission(status === 'granted');
    })();
  }, []);

  const takePhoto = async () => {
    // Take photo with camera
    const result = await ImagePicker.launchCameraAsync({
      mediaTypes: ImagePicker.MediaTypeOptions.Images,
      quality: 0.8,
      allowsEditing: true,
    });

    if (!result.canceled) {
      navigation.navigate('TestResult', { imageUri: result.assets[0].uri });
    }
  };

  const pickImage = async () => {
    // Pick from gallery
    const result = await ImagePicker.launchImageLibraryAsync({
      mediaTypes: ImagePicker.MediaTypeOptions.Images,
      quality: 0.8,
      allowsEditing: true,
    });

    if (!result.canceled) {
      navigation.navigate('TestResult', { imageUri: result.assets[0].uri });
    }
  };

  return (
    <View>
      <Button title="Take Photo" onPress={takePhoto} />
      <Button title="Pick from Gallery" onPress={pickImage} />
    </View>
  );
}
```

**services/googleVision.js:**
```javascript
import axios from 'axios';

const GOOGLE_VISION_API_KEY = 'YOUR_API_KEY'; // Replace with your key

export async function detectPriceWithGoogleVision(imageUri) {
  const startTime = Date.now();

  try {
    // Convert image to base64
    const base64Image = await convertToBase64(imageUri);

    // Call Google Vision API
    const response = await axios.post(
      `https://vision.googleapis.com/v1/images:annotate?key=${GOOGLE_VISION_API_KEY}`,
      {
        requests: [
          {
            image: { content: base64Image },
            features: [
              {
                type: 'TEXT_DETECTION',
                maxResults: 10,
              },
            ],
          },
        ],
      }
    );

    const endTime = Date.now();
    const duration = (endTime - startTime) / 1000;

    // Extract text
    const textAnnotations = response.data.responses[0]?.textAnnotations || [];
    const fullText = textAnnotations[0]?.description || '';

    // Extract price
    const price = extractPrice(fullText);

    return {
      provider: 'Google Vision',
      detectedPrice: price,
      confidence: textAnnotations[0]?.confidence || 0,
      rawText: fullText,
      duration: duration,
      success: price !== null,
    };
  } catch (error) {
    return {
      provider: 'Google Vision',
      detectedPrice: null,
      confidence: 0,
      rawText: '',
      duration: 0,
      success: false,
      error: error.message,
    };
  }
}

function extractPrice(text) {
  // Price extraction patterns
  const patterns = [
    /\$\s?(\d+\.?\d{0,2})/,           // $7.99 or $ 7.99
    /(\d+\.?\d{0,2})\s?\$/,           // 7.99$ or 7.99 $
    /(\d+[.,]\d{2})/,                 // 7,99 or 7.99
    /Price:\s*\$?\s*(\d+\.?\d{0,2})/, // Price: $7.99
    /USD\s*(\d+\.?\d{0,2})/i,         // USD 7.99
  ];

  for (const pattern of patterns) {
    const match = text.match(pattern);
    if (match) {
      const priceStr = match[1].replace(',', '.');
      const price = parseFloat(priceStr);
      if (!isNaN(price) && price > 0 && price < 10000) {
        return price;
      }
    }
  }

  return null;
}

async function convertToBase64(imageUri) {
  // Convert image to base64
  const response = await fetch(imageUri);
  const blob = await response.blob();
  return new Promise((resolve, reject) => {
    const reader = new FileReader();
    reader.onloadend = () => {
      const base64 = reader.result.split(',')[1];
      resolve(base64);
    };
    reader.onerror = reject;
    reader.readAsDataURL(blob);
  });
}
```

**services/priceParser.js:**
```javascript
export function extractPrice(text, currency = 'USD') {
  // Comprehensive price extraction
  const patterns = {
    USD: [
      /\$\s?(\d+\.?\d{0,2})/,
      /(\d+\.?\d{0,2})\s?\$/,
      /USD\s*(\d+\.?\d{0,2})/i,
    ],
    EUR: [
      /€\s?(\d+[.,]?\d{0,2})/,
      /(\d+[.,]?\d{0,2})\s?€/,
      /EUR\s*(\d+[.,]?\d{0,2})/i,
    ],
    GBP: [
      /£\s?(\d+\.?\d{0,2})/,
      /(\d+\.?\d{0,2})\s?£/,
      /GBP\s*(\d+\.?\d{0,2})/i,
    ],
  };

  const currencyPatterns = patterns[currency] || patterns.USD;

  for (const pattern of currencyPatterns) {
    const match = text.match(pattern);
    if (match) {
      const priceStr = match[1].replace(',', '.');
      const price = parseFloat(priceStr);

      // Validate price is reasonable
      if (!isNaN(price) && price > 0 && price < 10000) {
        return {
          value: price,
          currency: currency,
          formatted: formatPrice(price, currency),
        };
      }
    }
  }

  return null;
}

function formatPrice(value, currency) {
  const symbols = { USD: '$', EUR: '€', GBP: '£' };
  return `${symbols[currency] || '$'}${value.toFixed(2)}`;
}

export function calculateConfidence(detectedPrice, rawText) {
  let confidence = 0;

  // Check if price pattern is clear
  if (/\$\d+\.\d{2}/.test(rawText)) confidence += 0.3;
  if (/Price:/.test(rawText)) confidence += 0.2;
  if (detectedPrice > 0 && detectedPrice < 1000) confidence += 0.3;

  // Check text quality
  if (rawText.length > 3 && rawText.length < 100) confidence += 0.2;

  return Math.min(confidence, 1.0);
}
```

---

## Phase 3: Testing Protocol (Day 6-10)

### 3.1 Test Scenarios

**Prepare 50+ test images across categories:**

#### Scenario 1: Ideal Conditions (10 images)
- ✅ Good lighting
- ✅ Clear font
- ✅ Straight-on angle
- ✅ High contrast
- **Expected accuracy: 95%+**

#### Scenario 2: Common Conditions (15 images)
- ⚠️ Normal store lighting
- ⚠️ Slight angle
- ⚠️ Various fonts
- ⚠️ Different price formats ($X.XX, X.XX, etc.)
- **Expected accuracy: 85%+**

#### Scenario 3: Challenging Conditions (15 images)
- ❌ Low light / fluorescent glare
- ❌ Curved surfaces (bottles, cans)
- ❌ Multiple prices on label
- ❌ Small text
- ❌ Handwritten prices
- **Expected accuracy: 60%+**

#### Scenario 4: Edge Cases (10 images)
- ❌ Very low light
- ❌ Extreme angles
- ❌ Motion blur
- ❌ Reflective surfaces
- ❌ Partial occlusion
- **Expected accuracy: 40%+**

### 3.2 Data Collection Spreadsheet

Create a testing log:

```csv
Test ID,Date,Store,Item,Actual Price,Lighting,Angle,Surface,Google Vision Result,Google Confidence,Google Time,Tesseract Result,Tesseract Confidence,Tesseract Time,Correct?,Notes
001,2025-11-28,Walmart,Milk,$3.99,Good,Straight,Flat,$3.99,0.95,2.1s,$3.99,0.82,4.3s,Yes,Perfect capture
002,2025-11-28,Target,Bread,$4.50,Fluorescent,Slight,Flat,$4.50,0.89,2.3s,$4.00,0.65,4.8s,Partial,Tesseract wrong
003,2025-11-28,Kroger,Cheese,$7.99,Low,Angled,Curved,$799,0.72,2.7s,null,0.0,5.1s,No,Missed decimal
...
```

### 3.3 Testing Process

**For each test:**
1. Take photo in real store OR use test image
2. Record actual price manually
3. Run through Google Vision API
4. Run through Tesseract.js (optional)
5. Log results in spreadsheet
6. Note conditions (lighting, angle, etc.)
7. Save image with test ID

**Go to 3 different stores:**
- Grocery store (Walmart, Target, Kroger)
- Hardware store (Home Depot, Lowe's)
- Convenience store (7-Eleven, local shop)

**Test different price formats:**
- Standard: $3.99
- With cents: $3.99¢
- Without dollar sign: 3.99
- Multiple prices: Was $5.99, Now $3.99
- Bulk pricing: 2 for $5.00
- Unit pricing: $2.99/lb

---

## Phase 4: Analysis (Day 11-13)

### 4.1 Calculate Metrics

```javascript
// Calculate accuracy
function calculateAccuracy(tests) {
  const total = tests.length;
  const correct = tests.filter(t => t.correct).length;
  const partiallyCorrect = tests.filter(t =>
    Math.abs(t.detectedPrice - t.actualPrice) < 0.50
  ).length;

  return {
    accuracy: (correct / total) * 100,
    partialAccuracy: (partiallyCorrect / total) * 100,
    totalTests: total,
    correctTests: correct,
  };
}

// Analyze by scenario
function analyzeByScenario(tests) {
  const scenarios = {
    ideal: tests.filter(t => t.scenario === 'ideal'),
    common: tests.filter(t => t.scenario === 'common'),
    challenging: tests.filter(t => t.scenario === 'challenging'),
    edge: tests.filter(t => t.scenario === 'edge'),
  };

  return Object.entries(scenarios).map(([name, tests]) => ({
    scenario: name,
    ...calculateAccuracy(tests),
  }));
}

// Compare providers
function compareProviders(tests) {
  return {
    googleVision: {
      ...calculateAccuracy(tests.map(t => ({
        ...t,
        correct: t.googleVisionCorrect,
      }))),
      avgTime: average(tests.map(t => t.googleVisionTime)),
      avgConfidence: average(tests.map(t => t.googleVisionConfidence)),
    },
    tesseract: {
      ...calculateAccuracy(tests.map(t => ({
        ...t,
        correct: t.tesseractCorrect,
      }))),
      avgTime: average(tests.map(t => t.tesseractTime)),
      avgConfidence: average(tests.map(t => t.tesseractConfidence)),
    },
  };
}
```

### 4.2 Decision Matrix

**Proceed with MVP if:**
- ✅ Overall accuracy ≥85% (Google Vision)
- ✅ Common scenarios ≥90%
- ✅ Average response time <5 seconds
- ✅ Cost per scan <$0.01
- ✅ Offline fallback works (Tesseract ≥70%)

**Need more work if:**
- ⚠️ Accuracy between 70-85%
- ⚠️ Response time 5-10 seconds
- ⚠️ Too many false positives

**Pivot/Cancel if:**
- ❌ Accuracy <70%
- ❌ Response time >10 seconds
- ❌ Cost prohibitive (>$0.05/scan)
- ❌ Too many edge cases fail

---

## Phase 5: Optimization (Day 14)

### 5.1 If Results are Good (≥85%)

**Document findings:**
- Best practices for users (lighting, angle)
- Confidence thresholds
- Fallback strategy
- Proceed to MVP development

### 5.2 If Results Need Improvement (70-85%)

**Try optimizations:**

1. **Image preprocessing:**
```javascript
import * as ImageManipulator from 'expo-image-manipulator';

async function preprocessImage(imageUri) {
  // Increase contrast
  const processed = await ImageManipulator.manipulateAsync(
    imageUri,
    [
      { resize: { width: 1024 } },
    ],
    {
      compress: 0.9,
      format: ImageManipulator.SaveFormat.JPEG,
    }
  );

  return processed.uri;
}
```

2. **Multiple OCR providers:**
- Try OpenAI GPT-4 Vision
- Try AWS Textract
- Use ensemble approach (majority vote)

3. **Region of Interest (ROI):**
```javascript
// Let user highlight price area
async function extractROI(imageUri, region) {
  const cropped = await ImageManipulator.manipulateAsync(
    imageUri,
    [
      {
        crop: {
          originX: region.x,
          originY: region.y,
          width: region.width,
          height: region.height,
        },
      },
    ]
  );

  return cropped.uri;
}
```

4. **Machine learning enhancement:**
- Fine-tune OCR model on price tags
- Train custom price detector
- Use object detection to find price labels first

### 5.3 If Results are Poor (<70%)

**Alternative approaches:**

1. **Manual entry with smart suggestions:**
- Show OCR result as suggestion
- Quick keypad for price entry
- Save photo for reference only

2. **Barcode scanning instead:**
- Scan product barcode
- Look up price from database
- Crowdsourced pricing

3. **Voice input:**
- "Seven ninety-nine"
- Natural language processing
- Faster than camera

---

## Phase 6: Report & Decision (Day 14)

### 6.1 Create Report

**Include:**
- Executive summary
- Test methodology
- Results by scenario
- Provider comparison
- Cost analysis
- Recommendations
- Next steps

### 6.2 Make Decision

**Option A: Proceed with MVP**
- Results meet criteria (≥85% accuracy)
- Cost is acceptable
- User experience is good
- Timeline: Start MVP development

**Option B: Iterate on PoC**
- Results are promising but need improvement
- Try optimizations
- Additional 1-2 weeks testing
- Re-evaluate

**Option C: Pivot**
- OCR not reliable enough
- Implement alternative features:
  - Manual price entry (faster UX)
  - Barcode scanning
  - Price database lookup
  - Voice input

**Option D: Cancel feature**
- Technical limitations too severe
- Focus on other differentiators
- Keep as future roadmap item

---

## Required Resources

### Hardware
- 📱 Smartphone with good camera (iPhone/Android)
- 🏪 Access to 2-3 different stores
- 💡 Optional: Small LED light for low-light tests

### Software
- React Native + Expo environment
- Google Cloud account (with $300 free credit)
- Text editor (VS Code)
- Spreadsheet software (Google Sheets, Excel)

### Time
- **Developer time:** 40-60 hours over 2 weeks
- **Testing time:** 10-15 hours (visiting stores, taking photos)
- **Analysis time:** 5-10 hours

### Budget
- Google Cloud Vision API: ~$0-5 (free tier covers testing)
- No other costs for PoC

---

## Success Indicators

### Quantitative
- ✅ Overall accuracy ≥85%
- ✅ Common scenarios ≥90%
- ✅ Average response time <5s
- ✅ Cost per scan <$0.01
- ✅ User can scan 10 items in <5 minutes

### Qualitative
- ✅ User finds it faster than manual entry
- ✅ Confidence in detected prices is high
- ✅ Works in typical shopping conditions
- ✅ Errors are recoverable (manual fallback)
- ✅ Feature feels like "magic" when it works

---

## Risk Mitigation

### Technical Risks
1. **Low accuracy:** Have manual entry fallback
2. **Slow processing:** Set timeout, show loading state
3. **API costs:** Monitor usage, implement rate limiting
4. **Offline mode:** Use Tesseract.js as fallback

### Business Risks
1. **Feature not valuable:** Validate with users during testing
2. **Too complex:** Keep UI simple, hide complexity
3. **Privacy concerns:** Don't store sensitive photos

---

## Deliverables

### Code
- Working PoC app (React Native)
- OCR service integrations
- Price extraction logic
- Test logging utilities

### Documentation
- Test results spreadsheet
- Analysis report
- Best practices guide
- Decision document

### Assets
- 50+ test images
- Screenshots of app
- Demo video
- Presentation for stakeholders

---

## Next Steps After PoC

### If Successful (≥85% accuracy)
1. ✅ Finalize MVP feature list
2. ✅ Design full app UI/UX
3. ✅ Set up Firebase backend
4. ✅ Begin MVP development (Week 1-6 plan)
5. ✅ Recruit beta testers

### If Needs Improvement (70-85%)
1. ⚠️ Implement optimizations
2. ⚠️ Test additional OCR providers
3. ⚠️ Consider hybrid approach (OCR + manual)
4. ⚠️ Re-test in 1 week
5. ⚠️ Re-evaluate decision

### If Not Viable (<70%)
1. ❌ Document findings
2. ❌ Implement alternative features
3. ❌ Adjust MVP scope
4. ❌ Consider different differentiator
5. ❌ Keep OCR on roadmap for future

---

## Sample Test Results (Expected)

Based on similar OCR projects, expected results:

| Scenario | Google Vision | Tesseract | GPT-4V |
|----------|--------------|-----------|---------|
| Ideal conditions | 95-98% | 75-85% | 98-99% |
| Common conditions | 85-92% | 65-75% | 90-95% |
| Challenging | 60-75% | 40-55% | 75-85% |
| Edge cases | 30-50% | 20-35% | 50-70% |
| **Overall** | **85-90%** | **65-75%** | **88-93%** |

**Cost per 1,000 scans:**
- Google Vision: $1.50
- Tesseract: $0 (on-device)
- GPT-4V: $10-30

**Recommendation:** Google Vision for primary, Tesseract for offline fallback

---

## Timeline Summary

```
Week 1:
Mon-Tue: Setup environment, test APIs
Wed-Thu: Build PoC app
Fri-Sat: Initial testing (20 images)
Sun:     Review & adjust

Week 2:
Mon-Tue: More testing (30+ images)
Wed:     Edge case testing
Thu:     Analysis & comparison
Fri:     Optimization attempts
Sat-Sun: Report & decision
```

---

## Quick Start Commands

```bash
# Day 1: Create project
npx create-expo-app shopping-poc --template blank
cd shopping-poc
npx expo install expo-camera expo-image-picker
npm install axios react-native-paper

# Day 1: Run app
npx expo start

# Day 6: Start testing
# Just use the app and take 50+ photos!

# Day 14: Analyze
# Export test spreadsheet and calculate metrics
```

---

## Questions to Answer

By the end of this PoC, you should know:

1. ✅ Can we reliably detect prices? (accuracy %)
2. ✅ How fast is price detection? (avg seconds)
3. ✅ What conditions work best? (lighting, angle)
4. ✅ What's the cost per scan? (USD)
5. ✅ Do users find it valuable? (feedback)
6. ✅ Should we proceed with this feature? (yes/no)
7. ✅ What's the fallback strategy? (manual entry)
8. ✅ Which OCR provider is best? (Google/Tesseract/GPT)

---

**Good luck with the PoC! This is the most critical phase - take your time and test thoroughly.** 🚀

---

**Document Version:** 1.0
**Last Updated:** 2025-11-28
**Timeline:** 2 weeks
**Budget:** $0-5
