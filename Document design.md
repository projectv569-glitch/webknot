# Campus Event Management System - Design Document

## 1. Data to Track

### Core Entities
- **Events**: Event details, dates, types, college associations
- **Student Registrations**: Who registered for which events
- **Attendance Records**: Who actually attended events
- **Feedback**: Student ratings and reviews for attended events
- **Colleges**: Institution information for multi-college support

## 2. Database Schema

### Tables Structure

#### Events Table
```
events {
  id: INTEGER (Primary Key, Auto-increment)
  collegeId: INTEGER (Foreign Key to colleges)
  name: VARCHAR(255)
  type: ENUM('Workshop', 'Hackathon', 'Tech Talk', 'Fest', 'Seminar')
  date: DATE
  description: TEXT
  createdAt: TIMESTAMP
}
```

#### Registrations Table
```
registrations {
  id: INTEGER (Primary Key, Auto-increment)
  eventId: INTEGER (Foreign Key to events)
  studentName: VARCHAR(255)
  studentEmail: VARCHAR(255)
  registeredAt: TIMESTAMP
  
  UNIQUE(eventId, studentEmail) -- Prevent duplicate registrations
}
```

#### Attendance Table
```
attendance {
  id: INTEGER (Primary Key, Auto-increment)
  eventId: INTEGER (Foreign Key to events)
  studentEmail: VARCHAR(255) (Foreign Key to registrations)
  checkedInAt: TIMESTAMP
  
  UNIQUE(eventId, studentEmail) -- Prevent duplicate check-ins
}
```

#### Feedback Table
```
feedback {
  id: INTEGER (Primary Key, Auto-increment)
  eventId: INTEGER (Foreign Key to events)
  studentEmail: VARCHAR(255)
  rating: INTEGER (1-5)
  submittedAt: TIMESTAMP
  
  UNIQUE(eventId, studentEmail) -- One feedback per student per event
}
```

#### Colleges Table
```
colleges {
  id: INTEGER (Primary Key, Auto-increment)
  name: VARCHAR(255)
}
```

## 3. API Design

### Core Functions

#### Event Management
- `createEvent(collegeId, name, type, date, description)`
- `getEventsByCollege(collegeId)`
- `getAllEvents()`

#### Registration Management
- `registerForEvent(eventId, studentName, studentEmail)`
- `getRegistrationsByEvent(eventId)`
- `checkIfRegistered(eventId, studentEmail)`

#### Attendance Management
- `markAttendance(eventId, studentEmail)`
- `getAttendanceByEvent(eventId)`
- `checkIfAttended(eventId, studentEmail)`

#### Feedback Management
- `submitFeedback(eventId, studentEmail, rating)`
- `getFeedbackByEvent(eventId)`
- `calculateAverageRating(eventId)`

#### Reporting Functions
- `generatePopularityReport()` - Events sorted by registrations
- `generateParticipationReport()` - Student engagement statistics
- `getTopActiveStudents(limit)` - Most active participants
- `calculateAttendanceRate(eventId)` - Attendance percentage

## 4. Workflows

### Registration Workflow
1. Student selects college → System filters events by college
2. Student enters personal details (name, email)
3. Student clicks "Register" → System validates:
   - Required fields are filled
   - No duplicate registration exists
4. Registration record created → Success message displayed

### Attendance Workflow
1. Student arrives at event venue
2. Student clicks "Check-in" → System validates:
   - Student email is provided
   - Student is registered for the event
   - Attendance not already marked
3. Attendance record created → Confirmation displayed

### Feedback Workflow
1. After event completion, student clicks "Give Feedback"
2. System validates:
   - Student attended the event
   - Feedback not already submitted
3. Student provides rating (1-5 stars)
4. Feedback record created → Thank you message shown

### Reporting Workflow
1. Admin navigates to Reports section
2. System calculates real-time statistics:
   - Aggregates registration counts per event
   - Calculates attendance percentages
   - Computes average ratings
   - Ranks students by participation
3. Reports displayed with visual formatting

## 5. Assumptions & Edge Cases

### Key Assumptions
- **Scale**: 50 colleges × 500 students × 20 events per semester
- **Event IDs**: Unique across all colleges for system-wide consistency
- **Email**: Used as primary student identifier (assuming unique emails)
- **Single Registration**: One registration per student per event
- **Feedback Requirement**: Must attend event to provide feedback

### Edge Cases Handled

#### Duplicate Prevention
- **Duplicate Registrations**: Prevented with email+eventId uniqueness check
- **Multiple Check-ins**: System prevents duplicate attendance marking
- **Multiple Feedback**: One feedback per student per event enforced

#### Data Validation
- **Missing Information**: Required field validation on frontend
- **Invalid Ratings**: Feedback limited to 1-5 star range
- **Registration Before Attendance**: Must register before checking in
- **Attendance Before Feedback**: Must attend before rating

#### Business Logic
- **Cancelled Events**: Events remain in system for historical reporting
- **Missing Feedback**: Reports handle events without ratings gracefully
- **Empty States**: User-friendly messages for no data scenarios
- **College Filtering**: Students only see events from their college

### Scalability Considerations
- **Event ID Strategy**: Timestamp-based IDs ensure uniqueness
- **Data Partitioning**: College-based filtering enables future sharding
- **Index Strategy**: Email and eventId combinations for fast lookups
- **Caching Strategy**: Static college data cached, dynamic event data real-time

## 6. Technology Stack

### Frontend
- **HTML5**: Semantic markup and form handling
- **CSS3**: Advanced animations, gradients, and responsive design
- **JavaScript**: Dynamic interactions and real-time updates

### Data Storage
- **In-Memory**: JavaScript objects simulating database tables
- **Future Migration**: Ready for PostgreSQL/MySQL integration

### Deployment
- **Static Hosting**: Single HTML file for easy deployment
- **No Dependencies**: Pure web technologies for maximum compatibility

## 7. Future Enhancements

### Phase 2 Features
- **Authentication**: Admin login and student profiles
- **Email Notifications**: Event reminders and confirmations
- **Payment Integration**: Support for paid events
- **Mobile App**: React Native companion application

### Advanced Analytics
- **Trend Analysis**: Historical participation patterns
- **Predictive Insights**: Event success forecasting
- **Demographics**: Student participation by department/year
- **Export Capabilities**: PDF reports and CSV data export