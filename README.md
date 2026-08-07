# BookingHub - Bus, Train & Event Booking System

A modern, responsive booking application built with React, TypeScript, and TailwindCSS that allows users to book bus tickets, train tickets, and event tickets through a unified interface.

## Features

### 🚌 Bus Booking
- Search buses by route, date, and passenger count
- View available buses with departure/arrival times and amenities
- Compare prices from different operators
- Complete booking with payment integration

### 🚂 Train Booking
- Search train routes with multiple class options (Economy, Business, First Class)
- Interactive seat selection interface
- Real-time seat availability
- Detailed journey information

### 🎭 Event Booking
- Browse events by category (Concerts, Theater, Sports, Conferences)
- Filter by location, date, and ticket type
- Multiple ticket tiers (General, VIP, Premium)
- Event details and venue information

### 💳 Shared Features
- Unified payment processing
- Booking summary and confirmation
- Responsive design for all devices
- Modern UI with smooth interactions
- Form validation and error handling

## Technology Stack

- **Frontend**: React 18 with TypeScript
- **Styling**: TailwindCSS with custom components
- **Icons**: Lucide React
- **Build Tool**: Vite
- **State Management**: React Hooks
- **API Integration**: RESTful API service with fallback to mock data

## Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd booking-system
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:5173`

### Building for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

## Project Structure

```
src/
├── components/
│   ├── BusBooking.tsx          # Bus booking component
│   ├── TrainBooking.tsx        # Train booking component
│   ├── EventBooking.tsx        # Event booking component
│   └── shared/
│       ├── PaymentForm.tsx     # Reusable payment form
│       └── BookingSummary.tsx  # Booking summary component
├── data/
│   └── mockData.ts             # Mock data for development
├── services/
│   └── api.ts                  # API service layer
├── App.tsx                     # Main application component
├── main.tsx                    # Application entry point
└── index.css                   # Global styles and TailwindCSS
```

## API Integration

The application includes a comprehensive API service that:

- Handles search requests for buses, trains, and events
- Processes bookings and payments
- Gracefully falls back to mock data when API is unavailable
- Provides type-safe interfaces for all API responses

### API Endpoints

- `GET /api/buses/search` - Search bus routes
- `GET /api/trains/search` - Search train routes  
- `GET /api/events/search` - Search events
- `POST /api/bookings` - Create booking
- `POST /api/payments/process` - Process payment

## Components

### BusBooking
- Route search with from/to locations
- Date and passenger selection
- Bus results with filtering options
- Payment flow integration

### TrainBooking
- Advanced search with class selection
- Interactive seat map
- Seat availability visualization
- Multi-step booking process

### EventBooking
- Category-based browsing
- Event cards with images
- Ticket type selection
- Venue and date filtering

### Shared Components
- **PaymentForm**: Comprehensive payment processing with validation
- **BookingSummary**: Dynamic booking details display

## Styling

The application uses TailwindCSS with custom utility classes:

- `.btn-primary` - Primary action buttons
- `.btn-secondary` - Secondary action buttons  
- `.card` - Consistent card styling
- `.input-field` - Form input styling

## Responsive Design

The application is fully responsive and optimized for:
- Desktop (1024px+)
- Tablet (768px - 1023px)
- Mobile (320px - 767px)

## Development

### Adding New Features

1. Create new components in `src/components/`
2. Add mock data to `src/data/mockData.ts`
3. Update API service if needed
4. Add responsive design considerations

### Code Style

- TypeScript for type safety
- Functional components with hooks
- Consistent naming conventions
- Proper error handling
- Responsive-first design

## Environment Variables

Create a `.env` file in the root directory:

```env
REACT_APP_API_BASE_URL=http://localhost:3001/api
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Future Enhancements

- User authentication and profiles
- Booking history and management
- Real-time notifications
- Advanced filtering and sorting
- Multi-language support
- Accessibility improvements
- Performance optimizations
