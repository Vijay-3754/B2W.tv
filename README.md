# b2w.tv Video Recommendation Engine

A modern web app prototype that helps users find the perfect video production service based on their specific requirements.

## Features

- **Smart Matching Algorithm**: Analyzes user requirements across multiple dimensions (category, budget, duration, style, timeline)
- **Comprehensive Service Database**: 10 different video service packages covering various needs
- **Match Scoring System**: Provides percentage-based match scores for each recommendation
- **Advanced Filtering**: Filter results by category, price range, and minimum match score
- **Flexible Sorting**: Sort by match score, price (low to high or high to low), or alphabetically
- **Filter Tags**: Visual indicators showing active filters with easy removal
- **Reset Functionality**: Reset form and clear all filters with one click
- **Modern UI**: Beautiful, responsive design with smooth animations
- **Best Match Highlighting**: Automatically highlights the top recommendation

## How to Use

1. **Open the App**: Simply open `index.html` in any modern web browser
2. **Fill in Your Requirements**:
   - Select video type/category
   - Choose your budget range
   - Specify desired video duration
   - Pick a video style
   - Set your timeline
   - Add any additional requirements in the text area
3. **Get Recommendations**: Click "Find My Perfect Video Solution" to see matched services
4. **Filter & Sort Results**: 
   - Use the filter controls to narrow down by category, price, or match score
   - Sort results by match score, price, or name
   - Click filter tags to quickly remove individual filters
   - Use "Clear Filters" to reset all filters at once
5. **Review Results**: Browse through recommendations with visual match indicators
6. **Reset**: Use "Reset Form" button to start a new search

## Service Categories

The app includes recommendations for:
- Corporate Videos
- Commercial/Advertisement
- Event Coverage
- Product Demos
- Training/Educational
- Social Media Content
- Documentary Production
- Wedding Cinematography
- Animation & Motion Graphics
- Live Streaming

## Technical Details

- **Pure HTML/CSS/JavaScript**: No dependencies required
- **Responsive Design**: Works on desktop, tablet, and mobile
- **Client-Side Processing**: All matching happens in the browser
- **Easy to Customize**: Simple to modify service database and matching algorithm

## Customization

To add or modify services, edit the `videoServices` array in the JavaScript section. Each service should include:
- Basic info (name, category, description, price)
- Matching criteria (budget, duration, style, timeline)
- Features list
- Keywords for text matching

## New Features Added

✅ **Filtering System**
- Filter by category (Corporate, Social Media, Commercial, etc.)
- Filter by price range (Under $2K, $2K-$8K, $8K-$15K, $15K+)
- Filter by minimum match score (50%, 60%, 70%, 80%, 90%+)

✅ **Sorting Options**
- Sort by match score (high to low or low to high)
- Sort by price (low to high or high to low)
- Sort alphabetically by name

✅ **Enhanced UX**
- Visual filter tags showing active filters
- One-click filter removal
- Clear all filters button
- Reset form functionality
- Real-time filtering and sorting

## Future Enhancements

- Integration with b2w.tv API for real-time service availability
- User accounts and saved searches
- Price calculator with detailed breakdown
- Portfolio/preview integration with video samples
- Booking system integration
- Export recommendations as PDF
- Share recommendations via link
- Comparison view for multiple services

