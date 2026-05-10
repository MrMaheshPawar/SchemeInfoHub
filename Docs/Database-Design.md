# Database Design

## Users Table
- Id
- Name
- Mobile
- Email
- Role
- City
- State

## ServiceCenters Table
- Id
- Name
- OwnerName
- Mobile
- Address
- City
- Rating
- Verified

## Services Table
- Id
- Name
- Category
- Description
- Price

## Orders Table
- Id
- UserId
- CenterId
- ServiceId
- Status
- CreatedAt

## Appointments Table
- Id
- OrderId
- Date
- TimeSlot
- Status

## Documents Table
- Id
- UserId
- OrderId
- DocumentType
- FilePath