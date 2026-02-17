# 🏠 SmartAI Habitat – Intelligent Property & Lifestyle Assistant

## Project Overview

**SmartAI Habitat** is an AI-powered web application that helps users discover, analyze, and compare properties using intelligent recommendation algorithms, growth prediction models, and comprehensive cost analysis. Built with Python and Streamlit, this application provides a complete decision support system for property seekers.

## 🚀 Unique Innovation

### 1. **Intelligent AI Recommendation Engine**
- **Weighted Scoring Algorithm**: Uses a sophisticated multi-factor scoring system:
  - 30% Budget Match (optimal budget utilization)
  - 20% Amenities Score
  - 15% Safety Score
  - 15% Transport Score
  - 20% Preference Match (metro, IT parks, schools, hospitals)
- Provides personalized top 5 recommendations based on user preferences

### 2. **Future Area Growth Predictor** (UNIQUE FEATURE)
- **Machine Learning Model**: Uses Linear Regression to predict 3-year property value growth
- **Growth Potential Score**: Converts predictions to 0-100 score
- **Investment Labels**: Automatically categorizes properties as Low/Medium/High Investment Potential
- **5-Year Trend Projection**: Visualizes growth trajectory over time
- **Feature-Based Prediction**: Considers amenities, safety, transport, infrastructure projects, and metro proximity

### 3. **Commute Intelligence Engine**
- Calculates monthly commute time and travel costs
- Considers metro availability and distance
- Provides time and cost savings comparisons
- Estimates total monthly expenses including hidden costs

### 4. **Hidden Cost Analyzer**
- **Real Affordability Score**: Calculates total monthly cost (rent + maintenance + travel)
- Reveals true cost of living beyond just rent
- Helps users make informed financial decisions

### 5. **Smart Comparison System**
- Compare up to 3 properties side by side
- Visual charts for cost and score comparisons
- AI-powered "Best Property" recommendation based on weighted final score

### 6. **Natural Language Chat Interface**
- Rule-based NLP for understanding user queries
- Extracts budget, property type, location, and preferences from natural language
- Example queries: "Show 2BHK under 20000 near metro"
- Provides instant property recommendations through conversation

### 7. **🚗 Enhanced Commute Analysis** (NEW)
- Comprehensive commute intelligence with detailed visualizations
- Time and cost breakdown analysis
- Comparison with other properties
- Route optimization recommendations
- Monthly commute time and cost projections
- Metro accessibility analysis
- Interactive charts and insights

### 8. **🎥 Virtual Walkthrough Experience** (NEW)
- 360° panoramic images for immersive property viewing
- Virtual tour videos for complete property exploration
- Room-by-room visualization
- Property highlights and features
- Interactive 360° image viewer
- Complete property details integration

### 9. **🎤 Voice-Based Search** (NEW)
- Natural language voice commands
- Speech-to-text processing
- Confidence scoring for voice input
- Voice-optimized response formatting
- Example voice commands provided
- Seamless integration with chat interface

### 10. **🖼️ Interactive Visual Browsing** (NEW)
- Visual property cards with key information
- Real-time filtering with sliders and dropdowns
- Grid-based property display
- Quick action buttons for property details
- Instant property selection
- Beautiful card-based UI

## 🏗️ Architecture

The project follows a modular architecture for maintainability and scalability:

```
SmartAI Habitat/
├── app.py                    # Main Streamlit application
├── data_loader.py            # Data loading and filtering
├── recommendation_engine.py  # AI recommendation algorithm
├── growth_predictor.py       # ML growth prediction model
├── commute_engine.py         # Commute analysis engine
├── chatbot_engine.py         # NLP chat interface
├── virtual_walkthrough.py    # Virtual tour and 360° images
├── voice_search.py           # Voice-based search functionality
├── generate_dataset.py       # Dataset generator script
├── properties.csv            # Property dataset (200 properties)
├── requirements.txt          # Python dependencies
└── README.md                 # Project documentation
```

## 📊 Dataset

The application uses a comprehensive dataset of 200 properties with the following fields:

- `property_id`: Unique identifier
- `location`: Property location (20 different areas)
- `rent`: Monthly rent in rupees
- `property_type`: 1BHK, 2BHK, or 3BHK
- `amenities_score`: Amenities quality score (0-100)
- `safety_score`: Safety rating (0-100)
- `transport_score`: Transport connectivity score (0-100)
- `nearby_it_parks`: Number of nearby IT parks
- `nearby_schools`: Number of nearby schools
- `nearby_hospitals`: Number of nearby hospitals
- `future_infra_projects`: Count of upcoming infrastructure projects
- `avg_area_price_growth_percent`: Current area growth rate
- `distance_to_metro`: Distance to nearest metro station (km)
- `distance_to_office`: Distance to office/IT park (km)

## 🤖 AI Logic Explanation

### Recommendation Algorithm

The AI recommendation engine uses a weighted scoring formula:

```
Property Score = (0.30 × Budget Match) +
                (0.20 × Amenities Score) +
                (0.15 × Safety Score) +
                (0.15 × Transport Score) +
                (0.20 × Preference Match)
```

**Budget Match Calculation**:
- Properties within budget get higher scores
- Optimal range: 70-95% of budget utilization
- Penalties for exceeding budget

**Preference Match**:
- Metro proximity: +20 points if within 2km
- IT parks: +15 points if 3+ nearby
- Schools: +10 points if 5+ nearby
- Hospitals: +5 points if 3+ nearby

### Growth Prediction Model

The growth predictor uses **Linear Regression** with the following features:
- Amenities score
- Safety score
- Transport score
- Nearby IT parks count
- Nearby schools count
- Nearby hospitals count
- Future infrastructure projects
- Distance to metro

The model predicts annual growth percentage, then applies compound growth formula for multi-year projections:

```
Total Growth = ((1 + annual_growth/100)^years - 1) × 100
```

### Chatbot NLP

The chatbot uses rule-based keyword extraction:
- **Property Type**: Detects "1BHK", "2BHK", "3BHK" variations
- **Budget**: Extracts numbers with keywords like "under", "below", "upto"
- **Location**: Matches against available locations
- **Metro Preference**: Detects "metro", "near metro" keywords

## 💼 Business Potential

### Target Market
- **Property Seekers**: Individuals looking for rental properties
- **Real Estate Agents**: Tools for client recommendations
- **Property Investors**: Growth prediction and ROI analysis
- **Property Management Companies**: Tenant matching and pricing optimization

### Monetization Opportunities
1. **Freemium Model**: Free basic recommendations, premium for detailed analysis
2. **API Access**: Charge for API access to recommendation engine
3. **Property Listings**: Commission from property owners for premium listings
4. **Data Analytics**: Sell anonymized market insights to real estate companies
5. **B2B Solutions**: White-label solution for real estate platforms

### Competitive Advantages
- **AI-Powered**: Not just filtering, but intelligent scoring
- **Growth Prediction**: Unique feature not found in typical property apps
- **Cost Transparency**: Reveals hidden costs (commute, maintenance)
- **Natural Language**: Easy-to-use chat interface
- **Comprehensive Analysis**: All-in-one platform for property decisions
- **Virtual Tours**: 360° images and video walkthroughs
- **Voice Search**: Hands-free property search
- **Visual Browsing**: Interactive property exploration

## 🔮 Future Scope

### Short-term Enhancements
1. **User Profiles**: Save preferences and search history
2. **Favorites System**: Bookmark properties for later
3. **Email Alerts**: Notify users of new matching properties
4. **Advanced Filters**: More granular filtering options
5. **Real 360° Images**: Integrate actual property 360° photography
6. **Real-time Voice Recognition**: Browser-based speech-to-text API

### Medium-term Features
1. **Deep Learning Models**: Replace Linear Regression with Neural Networks
2. **Sentiment Analysis**: Analyze reviews and social media for area sentiment
3. **Price Prediction**: Predict rent changes over time
4. **Neighborhood Insights**: Crime rates, demographics, lifestyle scores
5. **Mobile App**: Native mobile application

### Long-term Vision
1. **Real-time Data Integration**: Connect to live property listings APIs
2. **Blockchain Verification**: Property ownership and rental history verification
3. **AR/VR Integration**: Virtual property tours using 360° images
4. **Voice Assistant**: Full voice-based interaction
5. **Multi-city Expansion**: Support for multiple cities with city-specific models
6. **Community Features**: User reviews, ratings, and community insights
7. **Financial Planning**: Integration with loan calculators and financial planning tools

## 🛠️ Installation & Setup

### Prerequisites
- Python 3.8 or higher
- pip package manager

### Installation Steps

1. **Clone or download the project**
   ```bash
   cd SmartAI-Habitat
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Generate the dataset** (if not already present)
   ```bash
   python generate_dataset.py
   ```

4. **Run the application**
   ```bash
   streamlit run app.py
   ```

5. **Access the application**
   - The app will open automatically in your default browser
   - Default URL: `http://localhost:8501`

## 📱 Usage Guide

### 1. **Home Tab**
- View overall statistics
- Apply filters using sidebar
- See filtered property count

### 2. **Recommendations Tab**
- Get AI-powered top 5 recommendations
- View detailed property information
- See cost breakdown and affordability scores
- Compare scores visually

### 3. **Investment Insights Tab**
- Select any property to analyze
- View growth predictions and potential
- See 5-year growth trend projection
- Get investment recommendations

### 4. **Compare Tab**
- Select 2-3 properties to compare
- View side-by-side comparison
- See cost and score charts
- Get AI recommendation for best property

### 5. **🚗 Commute Analysis Tab** (NEW)
- Enter your office distance
- Select a property to analyze
- View detailed commute metrics (time, cost)
- See cost breakdown pie and bar charts
- Compare commute with other properties
- Get time and cost savings insights
- Check metro accessibility

### 6. **🎥 Virtual Tour Tab** (NEW)
- Select a property for virtual walkthrough
- View 360° panoramic images of rooms
- Watch virtual tour video
- See property highlights
- Explore complete property details
- Interactive image viewing

### 7. **💬 AI Chat Tab** (Enhanced)
- **Text Chat**: Ask questions in natural language
- **Voice Search**: Use voice commands for property search
- **Example Queries**: Click suggested queries
- **Voice Commands**: Try voice-based searches
- **Interactive Visual Browsing**: Browse properties visually with filters
- Get instant property recommendations
- View results in chat interface or visual cards

## 🎨 Features Highlights

- ✅ **Interactive Filters**: Budget, property type, location, preferences
- ✅ **Real-time Scoring**: Instant AI score calculation
- ✅ **Visual Charts**: Bar charts, line charts for data visualization
- ✅ **Responsive Design**: Clean, professional UI
- ✅ **Comprehensive Metrics**: Multiple scoring systems
- ✅ **Cost Analysis**: Hidden cost breakdown
- ✅ **Growth Prediction**: ML-based future value prediction
- ✅ **Natural Language**: Chat-based property search

## 🔧 Technical Stack

- **Frontend**: Streamlit (Python web framework)
- **Backend**: Python 3.8+
- **Data Processing**: Pandas, NumPy
- **Machine Learning**: scikit-learn (Linear Regression)
- **Visualization**: Plotly
- **Data Storage**: CSV files

## 📝 Notes

- The application uses dummy data for demonstration
- All calculations are performed locally (no external APIs)
- The ML model is trained on the provided dataset
- Growth predictions are estimates based on historical patterns
- Commute calculations use average city speeds and costs

## 👥 Contributing

This is a hackathon project demonstrating AI capabilities in property recommendation. For production use, consider:
- Real property data integration
- More sophisticated ML models
- User authentication and profiles
- Database instead of CSV
- API integration for real-time data

## 📄 License

This project is created for educational and demonstration purposes.

## 🏆 Hackathon Highlights

This project demonstrates:
- **AI/ML Integration**: Real machine learning models
- **Intelligent Algorithms**: Sophisticated scoring systems
- **User Experience**: Intuitive interface with multiple interaction modes
- **Data Visualization**: Professional charts and metrics
- **Innovation**: Unique growth prediction feature
- **Completeness**: Full-stack application with all features working

---

**Built with ❤️ using Python, Streamlit, and AI/ML**

*SmartAI Habitat - Making Property Discovery Intelligent*

#   H a c k g e n s i s  
 