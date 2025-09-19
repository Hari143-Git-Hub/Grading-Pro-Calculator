# Student Grade Calculator

A modern, responsive web application for calculating student grades, GPA, and performance analytics.

## Features

- **Grade Calculation**: Calculate percentage scores and GPA on a 10.0 scale
- **Performance Analytics**: Visual charts and performance feedback
- **Data Persistence**: Save and load student data locally
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Export Options**: Export results and share performance data

## Technologies Used

- **Frontend**: React, TypeScript, Tailwind CSS
- **Charts**: Recharts for data visualization
- **Build Tool**: Vite
- **UI Components**: Radix UI components with custom styling

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone the repository
```bash
git clone <repository-url>
cd student-grade-calculator
```

2. Install dependencies
```bash
npm install
```

3. Start the development server
```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:8080`

## Usage

1. **Add Subjects**: Enter subject names and marks
2. **Calculate Results**: View percentage, GPA, and performance analytics
3. **Save Data**: Store your results locally for future reference
4. **Export Results**: Download or share your performance data

## GPA Scale

The application uses a 10.0 GPA scale:
- 95-100%: 10.0 GPA
- 90-94%: 9.0 GPA
- 85-89%: 8.0 GPA
- 80-84%: 7.0 GPA
- 75-79%: 6.0 GPA
- 70-74%: 5.0 GPA
- 65-69%: 4.0 GPA
- 60-64%: 3.0 GPA
- 55-59%: 2.0 GPA
- 50-54%: 1.0 GPA
- Below 50%: 0.0 GPA

## Building for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

## License

This project is open source and available under the MIT License.