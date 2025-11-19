# Product Requirements Document: Merchant Profiling & Consolidation Layer

**Version:** 1.0  
**Status:** Draft  
**Owner:** Product Team

---

## 1. Problem Statement

### Current State
Sellers generate orders from multiple e-commerce platforms (Pathao Shop, Daraz, custom websites, etc.), but the courier system treats each platform's merchant account as a separate entity. This creates several operational inefficiencies:

- **Multiple Pickup Requests**: A single physical store location generates multiple pickup requests (one per platform/merchant account)
- **Redundant Rider Visits**: Riders must visit the same location multiple times to collect orders from different platforms
- **Communication Overhead**: Riders contact the same store multiple times for coordination
- **Routing Inefficiency**: The system cannot optimize routes because it doesn't recognize that multiple pickup requests belong to the same physical location
- **Operational Confusion**: Hub managers see fragmented pickup tasks, making resource allocation difficult

### Example Scenario
Beauty Orchestra receives:
- 3 orders from Pathao Shop (merchant account: `pathao_shop_123`)
- 2 orders from Daraz (merchant account: `daraz_merchant_456`)
- 1 order from their website (merchant account: `custom_web_789`)

**Current Behavior**: System creates 3 separate pickup requests → Rider visits 3 times → 3 separate phone calls → Inefficient routing

**Desired Behavior**: System recognizes all 3 accounts belong to Beauty Orchestra → Creates 1 consolidated pickup request → Rider visits once → Single communication → Optimized routing

---

## 2. Goals & Non-Goals

### Goals
1. **Consolidate Pickup Requests**: Automatically group pickup requests from multiple sub-merchant accounts that belong to the same physical location
2. **Reduce Rider Visits**: Minimize redundant visits to the same store location by consolidating pickups
3. **Improve Operational Efficiency**: Enable hub managers to see unified pickup tasks and optimize rider allocation
4. **Support Enterprise Sellers**: Handle large sellers (e.g., Bata with 30+ store locations) with location-specific profiles
5. **Intelligent Matching**: Use fuzzy matching algorithms to suggest potential sub-merchant account linkages based on address, phone, and business name similarity
6. **Unified Communication**: Provide riders with a single consolidated pickup sheet containing all relevant information
7. **Scalability**: Design system to support future integration with additional e-commerce platforms and merchant account types

### Non-Goals
1. **Order Management**: This feature does not handle order creation, modification, or cancellation - it only consolidates pickup requests
2. **Payment Processing**: No changes to payment or billing workflows
3. **Delivery Optimization**: While routing is improved, this does not include advanced delivery route optimization algorithms
4. **Real-time Tracking**: Does not include real-time order tracking features (assumes existing tracking system)
5. **Merchant Onboarding**: Does not replace the existing merchant account creation process - works with existing accounts
6. **Multi-warehouse Management**: Does not handle complex warehouse inventory management or multi-warehouse routing

---

## 3. User Personas

### 3.1 Merchant (Store Owner/Manager)
**Profile**: 
- Operates a physical store or multiple stores
- Sells products through multiple platforms (Pathao Shop, Daraz, own website)
- Manages multiple merchant accounts across platforms
- Needs to ensure efficient pickup coordination

**Goals**:
- Ensure all orders are picked up efficiently
- Minimize disruption to store operations
- Have clear visibility into pickup schedules

**Pain Points**:
- Receiving multiple calls from different riders for the same location
- Confusion when riders arrive at different times
- Difficulty managing pickup coordination across platforms

**Use Cases**:
- View consolidated pickup schedule
- Update working hours and pickup instructions
- Link additional merchant accounts to profile

---

### 3.2 Courier Operations (Hub Manager)
**Profile**:
- Manages daily courier operations at hub level
- Allocates riders to pickup tasks
- Monitors pickup completion rates
- Optimizes resource allocation

**Goals**:
- See unified pickup tasks instead of fragmented requests
- Optimize rider allocation
- Reduce operational overhead
- Improve pickup efficiency metrics

**Pain Points**:
- Seeing multiple pickup requests for the same location
- Difficulty in route optimization
- Manual consolidation of pickup tasks
- Inefficient rider allocation

**Use Cases**:
- View consolidated pickup dashboard
- Create and manage master merchant profiles
- Link sub-merchant accounts
- Review fuzzy matching suggestions
- Monitor consolidation effectiveness

---

### 3.3 Pickup Agent/Rider
**Profile**:
- Collects parcels from merchant locations
- Uses mobile app for navigation and task management
- Needs clear, actionable pickup information
- Works under time constraints

**Goals**:
- Complete pickups efficiently
- Minimize travel time
- Have clear pickup instructions
- Avoid redundant visits to same location

**Pain Points**:
- Multiple visits to the same store
- Confusion about which orders to collect
- Unclear pickup instructions
- Wasted time on redundant communication

**Use Cases**:
- View consolidated pickup sheet with all orders
- See unified contact information and working hours
- Access location-specific pickup instructions
- Navigate to pickup location

---

## 4. Detailed Requirements

### 4.1 Functional Requirements

#### FR1: Master Merchant Profile Management
**FR1.1**: System shall allow Hub Managers to create a Master Merchant Profile with the following fields:
- Merchant Name (required)
- Business Registration Number (optional)
- Primary Contact Person Name (required)
- Primary Phone Number (required)
- Secondary Phone Number (optional)
- Email Address (optional)
- Physical Address (required)
  - Street Address
  - City
  - District
  - Postal Code
  - Landmarks
  - GPS Coordinates (lat/long) - auto-populated if available
- Working Hours (required)
  - Days of week (Mon-Sun)
  - Opening time
  - Closing time
  - Break times (optional)
- Pickup Instructions (optional)
  - Special notes for riders
  - Preferred pickup times
  - Access instructions
- Status: Active/Inactive (default: Active)

**FR1.2**: System shall support multiple store locations for enterprise merchants (e.g., Bata with 30 stores)
- Each location is a separate Master Merchant Profile
- Parent-Child relationship for enterprise accounts (optional)

**FR1.3**: System shall allow editing of Master Merchant Profile information
- All fields except Merchant ID are editable
- Audit trail of changes (who changed what and when)

**FR1.4**: System shall allow soft deletion of Master Merchant Profiles
- Deleted profiles are marked as inactive
- Historical data is preserved

---

#### FR2: Sub-Merchant Account Linking
**FR2.1**: System shall allow linking multiple sub-merchant accounts to a Master Merchant Profile
- Supported account types:
  - Pathao Shop merchant ID
  - Daraz merchant ID
  - Custom website merchant ID
  - Other platform merchant IDs (extensible)

**FR2.2**: System shall validate that a sub-merchant account is not already linked to another Master Merchant Profile
- One sub-merchant account can only belong to one Master Merchant Profile
- System shall prevent duplicate linkages

**FR2.3**: System shall allow unlinking of sub-merchant accounts
- Unlinking requires confirmation
- Historical pickup data remains associated with the Master Merchant Profile

**FR2.4**: System shall display all linked sub-merchant accounts for a Master Merchant Profile
- List view with account type, account ID, linked date, status

---

#### FR3: Intelligent Fuzzy Matching
**FR3.1**: System shall automatically suggest potential sub-merchant account linkages using fuzzy matching algorithms
- Matching criteria:
  - Business name similarity (Levenshtein distance, threshold: 80%)
  - Address similarity (normalized address comparison, threshold: 75%)
  - Phone number exact match or similar (normalized phone comparison)
  - Email domain match (if available)

**FR3.2**: System shall present matching suggestions to Hub Managers
- Suggestions displayed in a review queue
- Confidence score for each suggestion (High/Medium/Low)
- Hub Manager can approve or reject suggestions

**FR3.3**: System shall allow manual search for sub-merchant accounts
- Search by merchant ID, business name, phone number, or address
- Results ranked by relevance

---

#### FR4: Pickup Request Consolidation
**FR4.1**: System shall automatically consolidate pickup requests from linked sub-merchant accounts
- Consolidation occurs when:
  - Multiple pickup requests exist for the same Master Merchant Profile
  - Pickup requests are within the same time window (configurable, default: 2 hours)
  - All requests are in "Pending Pickup" status

**FR4.2**: System shall create a Consolidated Pickup Request containing:
- Master Merchant Profile information
- Total parcel count (sum of all individual requests)
- List of all orders with source platform
- Combined working hours
- Unified contact information
- Consolidated pickup instructions
- Single GPS location for navigation

**FR4.3**: System shall maintain traceability
- Consolidated pickup request links to all original pickup requests
- Individual order tracking remains functional

---

#### FR5: Consolidated Pickup Sheet for Riders
**FR5.1**: System shall display a unified pickup sheet to riders with:
- **Header Section**:
  - Merchant Name
  - Address (clickable for navigation)
  - Distance from current location
  - Estimated arrival time

- **Contact Information**:
  - Primary phone (clickable to call)
  - Secondary phone (if available)
  - Working hours (highlighted if current time is outside working hours)

- **Pickup Details**:
  - Total parcels count
  - Breakdown by platform:
    - Pathao Shop: X parcels
    - Daraz: Y parcels
    - Custom: Z parcels
  - Order IDs list (expandable)

- **Instructions**:
  - Pickup instructions
  - Special notes
  - Access instructions

- **Actions**:
  - Navigate button (opens maps app)
  - Call merchant button
  - Mark as arrived button
  - Complete pickup button

**FR5.2**: System shall update pickup status in real-time
- When rider marks pickup as complete, all individual orders are updated
- Status syncs across all linked sub-merchant accounts

---

#### FR6: Hub Manager Dashboard
**FR6.1**: System shall provide a dashboard showing:
- **Overview Metrics**:
  - Total Master Merchant Profiles
  - Total consolidated pickups today
  - Consolidation rate (% of pickups consolidated)
  - Average parcels per consolidated pickup

- **Master Merchant List**:
  - Search and filter capabilities
  - Sort by name, location, number of linked accounts
  - Quick actions: View details, Edit, Link accounts

- **Pending Suggestions Queue**:
  - List of fuzzy matching suggestions awaiting review
  - Quick approve/reject actions

- **Consolidated Pickup Tasks**:
  - List of all consolidated pickup requests
  - Status filter (Pending, In Progress, Completed)
  - Rider assignment view

---

### 4.2 Non-Functional Requirements

#### NFR1: Performance
- **NFR1.1**: System shall consolidate pickup requests within 30 seconds of order creation
- **NFR1.2**: Fuzzy matching suggestions shall be generated within 5 seconds
- **NFR1.3**: Dashboard shall load within 2 seconds for up to 10,000 Master Merchant Profiles
- **NFR1.4**: API response time shall be < 500ms for 95th percentile

#### NFR2: Scalability
- **NFR2.1**: System shall support up to 50,000 Master Merchant Profiles
- **NFR2.2**: System shall handle up to 100,000 sub-merchant account linkages
- **NFR2.3**: System shall process up to 10,000 pickup requests per hour
- **NFR2.4**: System shall support enterprise merchants with up to 100 store locations

#### NFR3: Reliability
- **NFR3.1**: System uptime shall be 99.9% (excluding scheduled maintenance)
- **NFR3.2**: Data consistency: All linked accounts must maintain referential integrity
- **NFR3.3**: System shall handle partial failures gracefully (e.g., if fuzzy matching service is down, system continues with manual linking)

#### NFR4: Security
- **NFR4.1**: Only authorized Hub Managers can create/edit Master Merchant Profiles
- **NFR4.2**: Role-based access control (RBAC) for different user types
- **NFR4.3**: Audit logging for all profile creation, linking, and modification actions
- **NFR4.4**: Sensitive merchant data (phone, email) shall be encrypted at rest

#### NFR5: Usability
- **NFR5.1**: Mobile app interface shall be optimized for riders (touch-friendly, readable in sunlight)
- **NFR5.2**: Dashboard shall be responsive and work on desktop and tablet
- **NFR5.3**: All user actions shall provide clear feedback (success/error messages)
- **NFR5.4**: System shall support multi-language (English, Bengali) - Phase 2

#### NFR6: Integration
- **NFR6.1**: System shall integrate with existing order management system
- **NFR6.2**: System shall integrate with existing rider mobile app
- **NFR6.3**: System shall support webhook notifications for pickup status changes
- **NFR6.4**: API shall be RESTful and follow OpenAPI 3.0 specification

---

## 4.3 Working Hours Management

### Working Hours Configuration

**FR-WH1**: System shall support flexible working hours configuration per Master Merchant Profile:

- **Day-based Configuration**: Each day of the week (Monday through Sunday) can be configured independently
- **Time Format**: 24-hour format (HH:MM) or 12-hour format with AM/PM
- **Opening and Closing Times**: Required for each active day
- **Break Times** (Optional): 
  - Single break period (e.g., 1:00 PM - 2:00 PM)
  - Multiple break periods per day
  - Break times are excluded from available pickup windows
- **Closed Days**: Days marked as closed (e.g., Sunday) will not accept pickup requests
- **Holiday Management** (Future Enhancement): Support for holiday calendars and special hours

### Working Hours Display

**FR-WH2**: System shall display working hours in multiple contexts:

- **Master Merchant Profile View**: Full weekly schedule with all days and break times
- **Consolidated Pickup Sheet (Rider App)**: 
  - Current day's hours prominently displayed
  - Visual indicator if current time is within/outside working hours
  - Warning message if rider attempts pickup outside working hours
- **Hub Manager Dashboard**: 
  - Working hours summary for each merchant
  - Filter merchants by working hours (e.g., "Open now", "Open after 6 PM")
  - Bulk update working hours for enterprise merchants

### Working Hours Validation

**FR-WH3**: System shall validate working hours:

- Opening time must be before closing time
- Break times must be within opening and closing times
- No overlapping break periods
- At least one day must be configured as open
- Time format validation (e.g., 09:00, 9:00 AM, 21:00)

### Working Hours Consolidation

**FR-WH4**: When multiple sub-merchant accounts are linked to one Master Merchant Profile:

- **Conflicting Hours**: If sub-merchant accounts have different working hours, system uses the most permissive schedule:
  - Earliest opening time across all accounts
  - Latest closing time across all accounts
  - Union of all break times (if applicable)
- **Warning System**: Hub Manager receives notification if working hours differ significantly (>2 hours difference)
- **Override Option**: Hub Manager can manually set working hours for Master Merchant Profile, overriding sub-merchant account hours

### Working Hours Examples

**Example 1: Standard Business Hours**
```
Monday: 9:00 AM - 6:00 PM
Tuesday: 9:00 AM - 6:00 PM
Wednesday: 9:00 AM - 6:00 PM
Thursday: 9:00 AM - 6:00 PM
Friday: 9:00 AM - 6:00 PM
Saturday: 10:00 AM - 4:00 PM
Sunday: Closed
```

**Example 2: Business Hours with Break**
```
Monday-Friday: 9:00 AM - 6:00 PM
Break: 1:00 PM - 2:00 PM
Saturday: 10:00 AM - 4:00 PM (No break)
Sunday: Closed
```

**Example 3: Extended Hours (E-commerce)**
```
Monday-Sunday: 10:00 AM - 10:00 PM
No breaks
```

### Working Hours API Requirements

**API-WH1**: `GET /api/v1/master-merchants/{id}/working-hours`
- Returns working hours configuration for a Master Merchant Profile
- Response includes all days, times, and break periods

**API-WH2**: `PUT /api/v1/master-merchants/{id}/working-hours`
- Updates working hours for a Master Merchant Profile
- Validates time format and logical consistency
- Triggers notification to Hub Manager if significant changes detected

**API-WH3**: `GET /api/v1/master-merchants?open_now=true`
- Filter Master Merchant Profiles that are currently open
- Useful for Hub Manager dashboard and rider assignment

---

## 5. System Workflow

### 5.1 Master Merchant Profile Creation Flow

```
1. Hub Manager navigates to "Merchant Profiles" section
2. Clicks "Create New Profile" button
3. Fills in required fields:
   - Merchant Name
   - Contact Information
   - Address
   - Working Hours
   - Pickup Instructions (optional)
4. System validates input:
   - Checks for duplicate profiles (by name + address)
   - Validates phone number format
   - Validates address completeness
5. If validation passes:
   - System creates Master Merchant Profile
   - Generates unique Master Merchant ID
   - Auto-populates GPS coordinates (if address geocoding succeeds)
   - Triggers fuzzy matching scan for potential sub-merchant accounts
6. System displays success message and profile details
7. Hub Manager can immediately link sub-merchant accounts
```

---

### 5.2 Sub-Merchant Account Linking Flow

#### 5.2.1 Manual Linking
```
1. Hub Manager opens Master Merchant Profile
2. Clicks "Link Sub-Merchant Account" button
3. Selects account type (Pathao Shop, Daraz, Custom, etc.)
4. Enters merchant account ID or searches for account
5. System validates:
   - Account exists in system
   - Account is not already linked to another Master Merchant
6. If valid:
   - System creates linkage
   - Updates consolidation engine
   - Future pickup requests from this account will be consolidated
7. System displays confirmation and updated linked accounts list
```

#### 5.2.2 Fuzzy Matching Suggestion Flow
```
1. System periodically scans unlinked merchant accounts (or triggers on profile creation)
2. For each unlinked account, system calculates similarity scores:
   - Business name similarity
   - Address similarity
   - Phone number match
   - Email domain match
3. If combined confidence score > threshold (e.g., 75%):
   - Suggestion added to "Pending Suggestions" queue
4. Hub Manager reviews suggestions in dashboard
5. For each suggestion:
   - Hub Manager reviews details (side-by-side comparison)
   - Can approve or reject
6. If approved:
   - System creates linkage automatically
   - Notification sent to Hub Manager
7. If rejected:
   - Suggestion marked as rejected
   - System learns from rejection (optional ML improvement)
```

---

### 5.3 Pickup Request Consolidation Flow

```
1. Order created in system (from any platform)
2. System identifies merchant account associated with order
3. System checks if merchant account is linked to a Master Merchant Profile
4. If linked:
   a. System creates individual pickup request (as before)
   b. Consolidation Engine checks for existing pickup requests:
      - Same Master Merchant Profile
      - Within time window (default: 2 hours)
      - Status: Pending Pickup
   c. If matching requests found:
      - System creates/updates Consolidated Pickup Request
      - Links all individual pickup requests to consolidated request
      - Calculates total parcel count
      - Aggregates order information
   d. If no matching requests:
      - Individual pickup request remains (will be consolidated when next request arrives)
5. If not linked:
   - System creates individual pickup request (existing behavior)
   - No consolidation occurs
6. Consolidated Pickup Request appears in:
   - Hub Manager dashboard
   - Rider mobile app (assigned rider)
7. When rider completes pickup:
   - All linked individual pickup requests marked as completed
   - Status updates propagate to all platforms
```

---

### 5.4 Rider Pickup Flow

```
1. Rider opens mobile app and views assigned pickup tasks
2. Rider sees consolidated pickup sheet (if consolidation occurred) or individual pickup
3. Consolidated pickup sheet displays:
   - Single merchant location
   - Total parcel count
   - Breakdown by platform
   - Unified contact information
4. Rider taps "Navigate" button → Opens maps app with merchant location
5. Rider arrives at location and taps "Mark as Arrived"
6. Rider collects all parcels (from all platforms)
7. Rider taps "Complete Pickup" button
8. System updates:
   - Consolidated pickup request status: Completed
   - All individual pickup requests: Completed
   - All order statuses: Picked Up
   - Timestamp recorded
9. Rider proceeds to next pickup task
```

---

### 5.5 Enterprise Multi-Location Flow (e.g., Bata with 30 stores)

```
1. Hub Manager creates Master Merchant Profile for "Bata - Dhanmondi Branch"
2. Links sub-merchant accounts for this specific location
3. Repeats for each store location (30 separate profiles)
4. Optional: Creates parent enterprise account linking all 30 profiles
5. When orders come in:
   - System identifies which store location based on sub-merchant account
   - Consolidation happens per location (not across locations)
   - Each location has its own consolidated pickup requests
6. Hub Manager can:
   - View all Bata locations in one view (filtered by parent account)
   - See consolidated pickups per location
   - Manage working hours per location independently
7. Riders see separate pickup tasks for each location (as they are different physical addresses)
```

---

## 6. Edge Cases

### EC1: Conflicting Working Hours
**Scenario**: Two sub-merchant accounts linked to same Master Merchant have different working hours (e.g., Pathao Shop: 9 AM - 6 PM, Daraz: 10 AM - 8 PM)

**Handling**:
- System uses the most permissive working hours (earliest opening, latest closing)
- Consolidated pickup sheet shows combined working hours
- System warns Hub Manager if working hours differ significantly

---

### EC2: Pickup Requests Outside Working Hours
**Scenario**: Pickup request created for a time outside merchant's working hours

**Handling**:
- System still creates consolidated pickup request
- Rider app highlights that current time is outside working hours
- System sends notification to merchant (optional)
- Rider can still attempt pickup but is warned

---

### EC3: Partial Pickup Completion
**Scenario**: Rider arrives but merchant only has some parcels ready (e.g., 5 out of 8 parcels)

**Handling**:
- System allows partial pickup completion
- Rider marks which parcels were collected
- Remaining parcels create new pickup request
- Original consolidated request marked as "Partially Completed"
- New consolidated request created for remaining parcels

---

### EC4: Sub-Merchant Account Deactivation
**Scenario**: A linked sub-merchant account is deactivated or suspended

**Handling**:
- System automatically unlinks the account (or marks as inactive)
- Existing consolidated pickup requests remain valid
- Future orders from deactivated account are not consolidated
- Hub Manager receives notification

---

### EC5: Address Changes
**Scenario**: Merchant moves to a new location, but some sub-merchant accounts still have old address

**Handling**:
- Hub Manager updates Master Merchant Profile address
- System flags sub-merchant accounts with mismatched addresses
- System suggests updating sub-merchant account addresses
- Consolidation continues to work, but address mismatch is highlighted

---

### EC6: Time Window Boundary
**Scenario**: Two pickup requests arrive 2 hours and 1 minute apart (outside consolidation window)

**Handling**:
- System creates two separate consolidated pickup requests
- Hub Manager can manually merge if needed (future enhancement)
- System logs the scenario for analysis

---

### EC7: Fuzzy Matching False Positives
**Scenario**: System suggests linking two unrelated merchants (e.g., "Beauty Shop" and "Beauty Salon" at different addresses)

**Handling**:
- Hub Manager reviews and rejects suggestion
- System learns from rejection (optional ML feedback)
- System adjusts confidence thresholds if pattern detected
- Manual review queue prevents automatic incorrect linkages

---

### EC8: Enterprise Merchant - Same Sub-Account for Multiple Locations
**Scenario**: Bata uses same Daraz merchant account for multiple store locations

**Handling**:
- System cannot auto-consolidate (same account, different locations)
- Hub Manager must create separate Master Merchant Profiles per location
- System flags this scenario and requires manual intervention
- Future enhancement: Support location-specific order routing based on delivery address

---

### EC9: Rapid Order Creation
**Scenario**: 10 orders created within 30 seconds from different platforms for same merchant

**Handling**:
- Consolidation engine processes requests in batch
- System creates single consolidated pickup request
- All orders linked to consolidated request
- Performance optimized to handle rapid creation

---

### EC10: Rider Assignment Before Consolidation
**Scenario**: Individual pickup request assigned to rider before consolidation occurs

**Handling**:
- System checks for consolidation opportunities before final assignment
- If consolidation possible, system reassigns consolidated request
- Original rider assignment updated automatically
- Rider receives notification of updated pickup task

---

### EC11: GPS Coordinate Mismatch
**Scenario**: Master Merchant Profile has GPS coordinates, but sub-merchant accounts have slightly different coordinates

**Handling**:
- System uses Master Merchant Profile coordinates for navigation
- If coordinates differ by > 100 meters, system flags for review
- Hub Manager can verify and update coordinates

---

### EC12: Merchant Name Variations
**Scenario**: Same merchant registered with different names:
- "Beauty Orchestra"
- "Beauty Orchestra Ltd."
- "Beauty Orchestra - Main Branch"

**Handling**:
- Fuzzy matching algorithm handles name variations
- System suggests linkages based on similarity
- Hub Manager reviews and approves correct matches
- System normalizes display name to Master Merchant Profile name

---

## 7. Data Model / Entity Diagram

### 7.1 Core Entities

```
┌─────────────────────────────────────┐
│     MasterMerchantProfile           │
├─────────────────────────────────────┤
│ - master_merchant_id (PK)          │
│ - merchant_name                     │
│ - business_reg_number              │
│ - contact_person_name               │
│ - primary_phone                     │
│ - secondary_phone                   │
│ - email                             │
│ - street_address                    │
│ - city                              │
│ - district                          │
│ - postal_code                       │
│ - landmarks                         │
│ - latitude                          │
│ - longitude                         │
│ - working_hours_json                │
│ - pickup_instructions               │
│ - status (active/inactive)          │
│ - created_at                        │
│ - updated_at                        │
│ - created_by (user_id)             │
│ - parent_enterprise_id (FK)         │
└─────────────────────────────────────┘
            │
            │ 1:N
            │
            ▼
┌─────────────────────────────────────┐
│     SubMerchantLinkage              │
├─────────────────────────────────────┤
│ - linkage_id (PK)                   │
│ - master_merchant_id (FK)           │
│ - sub_merchant_account_id            │
│ - account_type                      │
│   (pathao_shop/daraz/custom/other)  │
│ - account_platform_id                │
│ - linked_at                          │
│ - linked_by (user_id)               │
│ - status (active/inactive)          │
│ - confidence_score (if fuzzy match) │
└─────────────────────────────────────┘
            │
            │ N:1
            │
            ▼
┌─────────────────────────────────────┐
│     MerchantAccount (Existing)      │
├─────────────────────────────────────┤
│ - merchant_account_id (PK)          │
│ - platform_type                     │
│ - business_name                     │
│ - address                           │
│ - phone                             │
│ - ... (existing fields)             │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│     ConsolidatedPickupRequest       │
├─────────────────────────────────────┤
│ - consolidated_pickup_id (PK)       │
│ - master_merchant_id (FK)           │
│ - total_parcel_count                │
│ - pickup_window_start               │
│ - pickup_window_end                 │
│ - status                            │
│   (pending/in_progress/completed)   │
│ - assigned_rider_id                 │
│ - created_at                        │
│ - completed_at                      │
│ - consolidated_instructions         │
└─────────────────────────────────────┘
            │
            │ 1:N
            │
            ▼
┌─────────────────────────────────────┐
│     ConsolidatedPickupOrderLink     │
├─────────────────────────────────────┤
│ - link_id (PK)                      │
│ - consolidated_pickup_id (FK)       │
│ - individual_pickup_request_id (FK)│
│ - order_id                          │
│ - platform_source                   │
│ - linked_at                         │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│     FuzzyMatchingSuggestion         │
├─────────────────────────────────────┤
│ - suggestion_id (PK)                │
│ - master_merchant_id (FK)           │
│ - sub_merchant_account_id (FK)      │
│ - confidence_score                  │
│ - matching_criteria_json            │
│   (name_score, address_score, etc.)│
│ - status                            │
│   (pending/approved/rejected)       │
│ - reviewed_by (user_id)             │
│ - reviewed_at                       │
│ - created_at                        │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│     EnterpriseAccount (Optional)    │
├─────────────────────────────────────┤
│ - enterprise_id (PK)                │
│ - enterprise_name                   │
│ - corporate_contact                 │
│ - created_at                        │
└─────────────────────────────────────┘
            │
            │ 1:N
            │
            ▼
    (MasterMerchantProfile.parent_enterprise_id)
```

### 7.2 Key Relationships

1. **MasterMerchantProfile** ↔ **SubMerchantLinkage**: One-to-Many
   - One Master Merchant can have multiple linked sub-merchant accounts
   - Each linkage is unique (one sub-account → one master merchant)

2. **MasterMerchantProfile** ↔ **ConsolidatedPickupRequest**: One-to-Many
   - One Master Merchant can have multiple consolidated pickup requests over time
   - Each consolidated request belongs to one Master Merchant

3. **ConsolidatedPickupRequest** ↔ **ConsolidatedPickupOrderLink**: One-to-Many
   - One consolidated pickup can contain multiple individual pickup requests/orders
   - Maintains traceability to original orders

4. **MasterMerchantProfile** ↔ **EnterpriseAccount**: Many-to-One (Optional)
   - Multiple store locations can belong to one enterprise
   - Enables enterprise-level reporting and management

### 7.3 Indexing Strategy

- **MasterMerchantProfile**: Index on `merchant_name`, `primary_phone`, `latitude/longitude` (for geospatial queries)
- **SubMerchantLinkage**: Index on `sub_merchant_account_id`, `master_merchant_id`, `status`
- **ConsolidatedPickupRequest**: Index on `master_merchant_id`, `status`, `pickup_window_start`
- **FuzzyMatchingSuggestion**: Index on `status`, `confidence_score`, `created_at`

---

## 8. API-Level Requirements

### 8.1 Master Merchant Profile APIs

#### POST `/api/v1/master-merchants`
**Description**: Create a new Master Merchant Profile

**Request Body**:
```json
{
  "merchant_name": "Beauty Orchestra",
  "business_reg_number": "TRAD/12345/2020",
  "contact_person_name": "John Doe",
  "primary_phone": "+8801712345678",
  "secondary_phone": "+8801712345679",
  "email": "contact@beautyorchestra.com",
  "address": {
    "street": "123 Main Street",
    "city": "Dhaka",
    "district": "Dhanmondi",
    "postal_code": "1205",
    "landmarks": "Near Dhanmondi Lake"
  },
  "working_hours": {
    "monday": {"open": "09:00", "close": "18:00"},
    "tuesday": {"open": "09:00", "close": "18:00"},
    "wednesday": {"open": "09:00", "close": "18:00"},
    "thursday": {"open": "09:00", "close": "18:00"},
    "friday": {"open": "09:00", "close": "18:00"},
    "saturday": {"open": "10:00", "close": "16:00"},
    "sunday": {"closed": true}
  },
  "pickup_instructions": "Ring bell twice. Parcels ready at counter.",
  "parent_enterprise_id": null
}
```

**Response**: `201 Created`
```json
{
  "master_merchant_id": "MM-12345",
  "status": "active",
  "created_at": "2024-01-15T10:30:00Z",
  "gps_coordinates": {
    "latitude": 23.7500,
    "longitude": 90.3667
  }
}
```

---

#### GET `/api/v1/master-merchants/{master_merchant_id}`
**Description**: Get Master Merchant Profile details

**Response**: `200 OK`
```json
{
  "master_merchant_id": "MM-12345",
  "merchant_name": "Beauty Orchestra",
  "contact_person_name": "John Doe",
  "primary_phone": "+8801712345678",
  "address": {...},
  "working_hours": {...},
  "linked_accounts_count": 3,
  "status": "active"
}
```

---

#### PUT `/api/v1/master-merchants/{master_merchant_id}`
**Description**: Update Master Merchant Profile

**Request Body**: (Same as POST, all fields optional)

**Response**: `200 OK`

---

#### GET `/api/v1/master-merchants`
**Description**: List Master Merchant Profiles with filtering and pagination

**Query Parameters**:
- `page`: Page number (default: 1)
- `limit`: Items per page (default: 20, max: 100)
- `search`: Search by name, phone, or address
- `status`: Filter by status (active/inactive)
- `city`: Filter by city
- `enterprise_id`: Filter by enterprise

**Response**: `200 OK`
```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "total_pages": 8
  }
}
```

---

### 8.2 Sub-Merchant Linking APIs

#### POST `/api/v1/master-merchants/{master_merchant_id}/link-accounts`
**Description**: Link a sub-merchant account to Master Merchant Profile

**Request Body**:
```json
{
  "sub_merchant_account_id": "DARAZ-456",
  "account_type": "daraz",
  "account_platform_id": "456789"
}
```

**Response**: `201 Created`
```json
{
  "linkage_id": "LINK-789",
  "master_merchant_id": "MM-12345",
  "sub_merchant_account_id": "DARAZ-456",
  "status": "active",
  "linked_at": "2024-01-15T11:00:00Z"
}
```

---

#### DELETE `/api/v1/master-merchants/{master_merchant_id}/link-accounts/{linkage_id}`
**Description**: Unlink a sub-merchant account

**Response**: `200 OK`

---

#### GET `/api/v1/master-merchants/{master_merchant_id}/link-accounts`
**Description**: Get all linked sub-merchant accounts for a Master Merchant

**Response**: `200 OK`
```json
{
  "linked_accounts": [
    {
      "linkage_id": "LINK-789",
      "account_type": "daraz",
      "account_platform_id": "456789",
      "business_name": "Beauty Orchestra - Daraz",
      "linked_at": "2024-01-15T11:00:00Z",
      "status": "active"
    }
  ]
}
```

---

### 8.3 Fuzzy Matching APIs

#### GET `/api/v1/fuzzy-matching/suggestions`
**Description**: Get pending fuzzy matching suggestions

**Query Parameters**:
- `status`: pending/approved/rejected (default: pending)
- `confidence_min`: Minimum confidence score (0-100)
- `page`, `limit`: Pagination

**Response**: `200 OK`
```json
{
  "suggestions": [
    {
      "suggestion_id": "SUGG-123",
      "master_merchant": {
        "id": "MM-12345",
        "name": "Beauty Orchestra",
        "address": "123 Main Street, Dhanmondi"
      },
      "sub_merchant_account": {
        "id": "DARAZ-456",
        "name": "Beauty Orchestra Ltd.",
        "address": "123 Main St, Dhanmondi"
      },
      "confidence_score": 85,
      "matching_criteria": {
        "name_similarity": 90,
        "address_similarity": 88,
        "phone_match": true
      },
      "created_at": "2024-01-15T10:35:00Z"
    }
  ]
}
```

---

#### POST `/api/v1/fuzzy-matching/suggestions/{suggestion_id}/approve`
**Description**: Approve a fuzzy matching suggestion

**Response**: `200 OK`
```json
{
  "suggestion_id": "SUGG-123",
  "status": "approved",
  "linkage_id": "LINK-789",
  "approved_at": "2024-01-15T12:00:00Z"
}
```

---

#### POST `/api/v1/fuzzy-matching/suggestions/{suggestion_id}/reject`
**Description**: Reject a fuzzy matching suggestion

**Request Body**:
```json
{
  "rejection_reason": "Different business owner"
}
```

**Response**: `200 OK`

---

### 8.4 Consolidated Pickup APIs

#### GET `/api/v1/consolidated-pickups`
**Description**: Get consolidated pickup requests

**Query Parameters**:
- `status`: pending/in_progress/completed
- `master_merchant_id`: Filter by Master Merchant
- `rider_id`: Filter by assigned rider
- `date`: Filter by date (YYYY-MM-DD)
- `page`, `limit`: Pagination

**Response**: `200 OK`
```json
{
  "consolidated_pickups": [
    {
      "consolidated_pickup_id": "CP-12345",
      "master_merchant": {
        "id": "MM-12345",
        "name": "Beauty Orchestra",
        "address": "123 Main Street, Dhanmondi",
        "primary_phone": "+8801712345678",
        "working_hours": {...}
      },
      "total_parcel_count": 6,
      "orders_breakdown": {
        "pathao_shop": 3,
        "daraz": 2,
        "custom": 1
      },
      "pickup_window_start": "2024-01-15T14:00:00Z",
      "pickup_window_end": "2024-01-15T16:00:00Z",
      "status": "pending",
      "assigned_rider_id": null,
      "created_at": "2024-01-15T13:30:00Z"
    }
  ]
}
```

---

#### GET `/api/v1/consolidated-pickups/{consolidated_pickup_id}`
**Description**: Get detailed consolidated pickup request

**Response**: `200 OK`
```json
{
  "consolidated_pickup_id": "CP-12345",
  "master_merchant": {...},
  "total_parcel_count": 6,
  "orders": [
    {
      "order_id": "ORD-001",
      "platform": "pathao_shop",
      "parcel_count": 1,
      "individual_pickup_request_id": "PR-111"
    },
    ...
  ],
  "pickup_instructions": "Ring bell twice. Parcels ready at counter.",
  "status": "pending"
}
```

---

#### POST `/api/v1/consolidated-pickups/{consolidated_pickup_id}/assign-rider`
**Description**: Assign rider to consolidated pickup

**Request Body**:
```json
{
  "rider_id": "RIDER-789"
}
```

**Response**: `200 OK`

---

#### POST `/api/v1/consolidated-pickups/{consolidated_pickup_id}/complete`
**Description**: Mark consolidated pickup as completed (called by rider app)

**Request Body**:
```json
{
  "rider_id": "RIDER-789",
  "completed_at": "2024-01-15T15:30:00Z",
  "notes": "All parcels collected successfully"
}
```

**Response**: `200 OK`

---

### 8.5 Dashboard APIs

#### GET `/api/v1/dashboard/overview`
**Description**: Get dashboard overview metrics

**Response**: `200 OK`
```json
{
  "metrics": {
    "total_master_merchants": 1250,
    "total_consolidated_pickups_today": 342,
    "consolidation_rate": 68.5,
    "average_parcels_per_consolidated_pickup": 4.2,
    "pending_suggestions_count": 15
  }
}
```

---

### 8.6 Webhook Events

#### `pickup.consolidated`
**Triggered when**: Pickup requests are consolidated

**Payload**:
```json
{
  "event_type": "pickup.consolidated",
  "consolidated_pickup_id": "CP-12345",
  "master_merchant_id": "MM-12345",
  "total_parcel_count": 6,
  "timestamp": "2024-01-15T13:30:00Z"
}
```

#### `pickup.completed`
**Triggered when**: Consolidated pickup is completed

**Payload**:
```json
{
  "event_type": "pickup.completed",
  "consolidated_pickup_id": "CP-12345",
  "master_merchant_id": "MM-12345",
  "completed_at": "2024-01-15T15:30:00Z",
  "rider_id": "RIDER-789"
}
```

---

## 9. Acceptance Criteria

### AC1: Master Merchant Profile Creation
- [ ] Hub Manager can create a Master Merchant Profile with all required fields
- [ ] System validates input and prevents duplicate profiles (same name + address)
- [ ] System auto-populates GPS coordinates from address
- [ ] System triggers fuzzy matching scan after profile creation
- [ ] Profile appears in dashboard immediately after creation

### AC2: Sub-Merchant Account Linking
- [ ] Hub Manager can manually link sub-merchant accounts to Master Merchant Profile
- [ ] System prevents linking same sub-account to multiple Master Merchants
- [ ] System displays all linked accounts in profile view
- [ ] Hub Manager can unlink accounts with confirmation
- [ ] Historical data remains intact after unlinking

### AC3: Fuzzy Matching
- [ ] System generates suggestions with confidence scores > 75%
- [ ] Suggestions appear in review queue within 5 seconds
- [ ] Hub Manager can approve/reject suggestions
- [ ] Approved suggestions automatically create linkages
- [ ] System handles false positives gracefully

### AC4: Pickup Consolidation
- [ ] System consolidates pickup requests from linked accounts within 30 seconds
- [ ] Consolidated pickup shows total parcel count and platform breakdown
- [ ] All individual orders remain traceable
- [ ] Consolidation respects time window (default: 2 hours)
- [ ] System handles rapid order creation (10+ orders in 30 seconds)

### AC5: Rider Experience
- [ ] Rider sees consolidated pickup sheet with all relevant information
- [ ] Rider can navigate to location, call merchant, and complete pickup
- [ ] Completion updates all linked individual orders
- [ ] Rider sees working hours and warnings if outside hours
- [ ] Mobile app is responsive and touch-friendly

### AC6: Dashboard
- [ ] Dashboard displays overview metrics accurately
- [ ] Hub Manager can search and filter Master Merchant Profiles
- [ ] Pending suggestions queue is accessible and actionable
- [ ] Consolidated pickup tasks are visible and assignable
- [ ] Dashboard loads within 2 seconds

### AC7: Enterprise Support
- [ ] System supports multiple store locations per enterprise
- [ ] Each location has independent working hours and instructions
- [ ] Consolidation works per location (not across locations)
- [ ] Hub Manager can view all locations under enterprise filter

### AC8: Performance & Reliability
- [ ] API response time < 500ms (95th percentile)
- [ ] System handles 10,000 pickup requests per hour
- [ ] System uptime 99.9%
- [ ] Data consistency maintained (no orphaned linkages)

---

## 10. Risks & Mitigations

### Risk 1: Data Quality Issues
**Risk**: Sub-merchant accounts have inconsistent or incorrect data (addresses, phone numbers), leading to poor fuzzy matching accuracy.

**Impact**: High - False positives/negatives in matching suggestions

**Mitigation**:
- Implement data normalization and validation during account creation
- Use multiple matching criteria (name, address, phone) with weighted scores
- Require manual review for all suggestions (no auto-linking)
- Allow Hub Managers to provide feedback to improve matching algorithm

---

### Risk 2: Consolidation Timing Conflicts
**Risk**: Orders arrive at different times outside consolidation window, but merchant wants single pickup.

**Impact**: Medium - Some pickups may not be consolidated

**Mitigation**:
- Make consolidation time window configurable per merchant
- Allow Hub Manager to manually merge pickup requests
- Provide analytics on consolidation effectiveness to optimize windows

---

### Risk 3: Partial Pickup Scenarios
**Risk**: Rider arrives but merchant only has some parcels ready, causing confusion.

**Impact**: Medium - Operational inefficiency

**Mitigation**:
- Support partial pickup completion in system
- Clear UI for riders to mark which parcels were collected
- Automatic creation of new pickup request for remaining parcels
- Notification to merchant about partial pickup

---

### Risk 4: Performance at Scale
**Risk**: System performance degrades with large number of Master Merchants (50,000+) and high order volume.

**Impact**: High - System becomes unusable

**Mitigation**:
- Implement database indexing strategy (as defined in Data Model)
- Use caching for frequently accessed Master Merchant Profiles
- Implement pagination and lazy loading in dashboard
- Consider read replicas for dashboard queries
- Load testing before production deployment

---

### Risk 5: Integration Complexity
**Risk**: Integration with existing order management system and rider app may be complex and cause delays.

**Impact**: High - Project timeline delays

**Mitigation**:
- Early integration planning and API contract definition
- Use webhooks for async communication
- Implement feature flags to enable/disable consolidation gradually
- Phased rollout: Start with limited merchants, expand gradually

---

### Risk 6: User Adoption
**Risk**: Hub Managers may not actively use fuzzy matching suggestions or create profiles, limiting consolidation benefits.

**Impact**: Medium - Low consolidation rate

**Mitigation**:
- Provide training and documentation
- Set up notifications for pending suggestions
- Create incentives/metrics for Hub Managers (consolidation rate targets)
- Make UI intuitive and reduce friction in profile creation
- Provide bulk import tools for enterprise merchants

---

### Risk 7: Enterprise Account Complexity
**Risk**: Large enterprises (e.g., Bata with 30 stores) may have complex account structures that don't fit the model.

**Impact**: Medium - Some merchants may not benefit

**Mitigation**:
- Support parent-child enterprise relationships
- Allow per-location profiles with enterprise grouping
- Provide dedicated onboarding support for enterprise merchants
- Flexible data model to accommodate variations

---

### Risk 8: Address Changes and Relocations
**Risk**: Merchants move locations, but sub-merchant accounts aren't updated, causing consolidation to wrong location.

**Impact**: High - Riders go to wrong address

**Mitigation**:
- System flags address mismatches between Master Profile and sub-accounts
- Require Hub Manager verification when address changes
- Regular data quality checks and merchant outreach
- GPS coordinate validation (flag if > 100m difference)

---

## 11. Success Metrics

### Primary Metrics

1. **Consolidation Rate**
   - **Definition**: % of eligible pickup requests that are consolidated
   - **Target**: 70% within 3 months of launch
   - **Measurement**: (Consolidated pickups / Total eligible pickups) × 100

2. **Reduction in Rider Visits**
   - **Definition**: Average number of visits per merchant location per day
   - **Target**: 40% reduction in redundant visits
   - **Measurement**: Compare pre/post implementation average visits per location

3. **Average Parcels per Consolidated Pickup**
   - **Definition**: Average number of parcels in consolidated pickup requests
   - **Target**: 3.5+ parcels per consolidated pickup
   - **Measurement**: Total parcels in consolidated pickups / Number of consolidated pickups

4. **Time Saved per Pickup**
   - **Definition**: Average time saved per consolidated pickup (reduced travel + communication)
   - **Target**: 15 minutes per consolidated pickup
   - **Measurement**: Track rider time from pickup assignment to completion

---

### Secondary Metrics

5. **Master Merchant Profile Coverage**
   - **Definition**: % of active merchants with Master Merchant Profiles
   - **Target**: 60% within 6 months
   - **Measurement**: (Merchants with profiles / Total active merchants) × 100

6. **Fuzzy Matching Accuracy**
   - **Definition**: % of approved suggestions that are correct (no false positives)
   - **Target**: 85% accuracy
   - **Measurement**: Track approved suggestions and verify correctness over time

7. **Hub Manager Adoption**
   - **Definition**: % of Hub Managers actively using the system
   - **Target**: 90% weekly active users
   - **Measurement**: Track login frequency and actions taken

8. **System Performance**
   - **Definition**: API response time and system uptime
   - **Target**: < 500ms (95th percentile), 99.9% uptime
   - **Measurement**: Application performance monitoring (APM) tools

9. **Merchant Satisfaction**
   - **Definition**: Merchant feedback on pickup experience
   - **Target**: 4.0+ rating (out of 5)
   - **Measurement**: Post-pickup surveys

10. **Rider Satisfaction**
    - **Definition**: Rider feedback on consolidated pickup sheets
    - **Target**: 4.0+ rating (out of 5)
    - **Measurement**: Rider app feedback forms

---

### Business Impact Metrics

11. **Operational Cost Reduction**
    - **Definition**: Reduction in operational costs (rider time, fuel, communication)
    - **Target**: 20% reduction in pickup-related operational costs
    - **Measurement**: Financial analysis of pre/post implementation costs

12. **Pickup Completion Time**
    - **Definition**: Average time from pickup request to completion
    - **Target**: 15% reduction in average completion time
    - **Measurement**: Track time metrics in system

---

## 12. Visual Mockups / UI Wireframes

### 12.1 Merchant Profiling Overview Page (Hub Manager Dashboard)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  Merchant Profiling & Consolidation                    [Hub Manager] [⚙️] │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │  Overview Metrics                                                     │ │
│  ├───────────────────────────────────────────────────────────────────────┤ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────┐ │ │
│  │  │ Total Profiles│  │ Consolidated │  │ Consolidation│  │ Pending  │ │
│  │  │               │  │ Pickups Today│  │ Rate         │  │ Suggestions│ │
│  │  │     1,250     │  │     342      │  │    68.5%     │  │    15     │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  └──────────┘ │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │  Master Merchant Profiles                    [+ Create New Profile]   │ │
│  ├───────────────────────────────────────────────────────────────────────┤ │
│  │  [Search: Beauty Orchestra...]  [Filter: All ▼]  [Sort: Name ▼]      │ │
│  │                                                                       │ │
│  │  ┌─────────────────────────────────────────────────────────────────┐ │ │
│  │  │ 🏪 Beauty Orchestra                                    [Edit] [⋯] │ │
│  │  │ 📍 123 Main Street, Dhanmondi, Dhaka                            │ │
│  │  │ 📞 +8801712345678  |  🕐 Mon-Fri: 9AM-6PM, Sat: 10AM-4PM        │ │
│  │  │ 🔗 Linked Accounts: 3 (Pathao Shop, Daraz, Custom)              │ │
│  │  │ 📦 Consolidated Pickups Today: 5                                │ │
│  │  └─────────────────────────────────────────────────────────────────┘ │ │
│  │                                                                       │ │
│  │  ┌─────────────────────────────────────────────────────────────────┐ │ │
│  │  │ 🏪 Fashion Hub Ltd.                                  [Edit] [⋯] │ │
│  │  │ 📍 456 Commercial Road, Gulshan, Dhaka                         │ │
│  │  │ 📞 +8801987654321  |  🕐 Mon-Sun: 10AM-8PM                     │ │
│  │  │ 🔗 Linked Accounts: 2 (Pathao Shop, Daraz)                     │ │
│  │  │ 📦 Consolidated Pickups Today: 3                                │ │
│  │  └─────────────────────────────────────────────────────────────────┘ │ │
│  │                                                                       │ │
│  │  [< Previous]  Page 1 of 25  [Next >]                               │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │  Pending Suggestions (15)                    [View All →]            │ │
│  ├───────────────────────────────────────────────────────────────────────┤ │
│  │  ┌─────────────────────────────────────────────────────────────────┐ │ │
│  │  │ ⚠️  High Confidence (85%)                                         │ │
│  │  │ Master: Beauty Orchestra | Sub: Beauty Orchestra Ltd.          │ │
│  │  │ 📍 Address Match: 88% | 📞 Phone Match: ✓ | 📧 Email: ✓         │ │
│  │  │ [Approve] [Reject] [View Details →]                              │ │
│  │  └─────────────────────────────────────────────────────────────────┘ │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

### 12.2 Sub-Merchant Linking Modal

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  Link Sub-Merchant Account to Beauty Orchestra                      [✕]    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Current Linked Accounts:                                                  │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │ ✓ Pathao Shop (PS-12345)                    [Unlink]                  │ │
│  │ ✓ Daraz (DARAZ-456)                         [Unlink]                  │ │
│  │ ✓ Custom Website (CUSTOM-789)                [Unlink]                  │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
│  ────────────────────────────────────────────────────────────────────────  │
│                                                                             │
│  Add New Sub-Merchant Account:                                            │
│                                                                             │
│  Account Type:  [Select Platform ▼]                                       │
│                 ┌─────────────────────────┐                                │
│                 │ Pathao Shop             │                                │
│                 │ Daraz                   │                                │
│                 │ Custom Website          │                                │
│                 │ Other Platform          │                                │
│                 └─────────────────────────┘                                │
│                                                                             │
│  Search Merchant Account:                                                  │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │ [Search by ID, Name, Phone, or Address...]                    [🔍]  │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
│  Or Enter Manually:                                                        │
│  Merchant Account ID: [________________]                                   │
│  Platform ID:        [________________]                                   │
│                                                                             │
│  ────────────────────────────────────────────────────────────────────────  │
│                                                                             │
│  Suggested Matches (Fuzzy Matching):                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │ 💡 Beauty Orchestra - Daraz Branch                                   │ │
│  │    📍 123 Main St, Dhanmondi (Similar Address)                       │ │
│  │    📞 +8801712345678 (Phone Match)                                    │ │
│  │    Confidence: 82%                              [Link This Account]   │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │ 💡 Beauty Shop Orchestra                                             │ │
│  │    📍 125 Main Street, Dhanmondi (Similar Address)                  │ │
│  │    📞 +8801712345679 (Different Phone)                               │ │
│  │    Confidence: 65%                              [Link This Account]   │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
│                                                                             │
│                                    [Cancel]  [Link Account]                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

### 12.3 Consolidated Pickup Sheet for Riders (Mobile App)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  ← Back                                    Consolidated Pickup        [⚙️]  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │  🏪 Beauty Orchestra                                                  │ │
│  │  📍 123 Main Street, Dhanmondi, Dhaka                                 │ │
│  │  📍 2.5 km away  |  ⏱️ 8 min                                          │ │
│  │                                                                       │ │
│  │  [📍 Navigate]  [📞 Call Merchant]                                    │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │  Contact Information                                                  │ │
│  ├───────────────────────────────────────────────────────────────────────┤ │
│  │  📞 Primary: +8801712345678                    [📞 Call]             │ │
│  │  📞 Secondary: +8801712345679                  [📞 Call]             │ │
│  │  🕐 Working Hours: Mon-Fri: 9AM-6PM, Sat: 10AM-4PM                   │ │
│  │  ⚠️  Currently OPEN (within working hours)                            │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │  Pickup Details                                                       │ │
│  ├───────────────────────────────────────────────────────────────────────┤ │
│  │  📦 Total Parcels: 6                                                  │ │
│  │                                                                       │ │
│  │  Breakdown by Platform:                                              │ │
│  │  ┌─────────────────────────────────────────────────────────────────┐ │ │
│  │  │ 🛒 Pathao Shop: 3 parcels                                       │ │
│  │  │    Orders: ORD-001, ORD-002, ORD-003                           │ │
│  │  └─────────────────────────────────────────────────────────────────┘ │ │
│  │  ┌─────────────────────────────────────────────────────────────────┐ │ │
│  │  │ 🛒 Daraz: 2 parcels                                             │ │
│  │  │    Orders: DZ-456, DZ-457                                       │ │
│  │  └─────────────────────────────────────────────────────────────────┘ │ │
│  │  ┌─────────────────────────────────────────────────────────────────┐ │ │
│  │  │ 🛒 Custom Website: 1 parcel                                     │ │
│  │  │    Orders: WEB-789                                              │ │
│  │  └─────────────────────────────────────────────────────────────────┘ │ │
│  │                                                                       │ │
│  │  [View All Order Details ▼]                                          │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │  Pickup Instructions                                                  │ │
│  ├───────────────────────────────────────────────────────────────────────┤ │
│  │  📝 Ring bell twice. Parcels ready at counter.                       │ │
│  │  🚪 Access: Main entrance, ground floor                              │ │
│  │  ⏰ Preferred Pickup Time: 2PM-4PM                                   │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │  Actions                                                              │ │
│  ├───────────────────────────────────────────────────────────────────────┤ │
│  │                                                                       │ │
│  │  [📍 Navigate to Location]                                           │ │
│  │                                                                       │ │
│  │  [✓ Mark as Arrived]                                                 │ │
│  │                                                                       │ │
│  │  [✅ Complete Pickup]                                                │ │
│  │                                                                       │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

### 12.4 Enterprise Store List (Bata Example - 30 Stores)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  Enterprise: Bata (30 Locations)                    [Filter] [Export] [⚙️] │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │  Enterprise Overview                                                  │ │
│  ├───────────────────────────────────────────────────────────────────────┤ │
│  │  Corporate Contact: corporate@bata.com | +880-2-12345678              │ │
│  │  Total Locations: 30 | Active Profiles: 30 | Linked Accounts: 45     │ │
│  │  Consolidated Pickups Today: 127                                      │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │  Store Locations                              [Search: Dhanmondi...]  │ │
│  ├───────────────────────────────────────────────────────────────────────┤ │
│  │  [Filter: All Cities ▼] [Filter: All Districts ▼] [Sort: Name ▼]     │ │
│  │                                                                       │ │
│  │  ┌─────────────────────────────────────────────────────────────────┐ │ │
│  │  │ 🏪 Bata - Dhanmondi Branch                          [Edit] [⋯]   │ │
│  │  │ 📍 Shop #15, Dhanmondi Road 27, Dhaka                           │ │
│  │  │ 📞 +8801711111111  |  🕐 Mon-Sat: 10AM-8PM, Sun: 12PM-6PM       │ │
│  │  │ 🔗 Linked: Pathao Shop (PS-BATA-01), Daraz (DZ-BATA-01)          │ │
│  │  │ 📦 Pickups Today: 8 | Status: Active                             │ │
│  │  └─────────────────────────────────────────────────────────────────┘ │ │
│  │                                                                       │ │
│  │  ┌─────────────────────────────────────────────────────────────────┐ │ │
│  │  │ 🏪 Bata - Gulshan Branch                            [Edit] [⋯]   │ │
│  │  │ 📍 Gulshan-2, Road 45, Dhaka                                    │ │
│  │  │ 📞 +8801722222222  |  🕐 Mon-Sun: 10AM-9PM                      │ │
│  │  │ 🔗 Linked: Pathao Shop (PS-BATA-02), Daraz (DZ-BATA-02)          │ │
│  │  │ 📦 Pickups Today: 12 | Status: Active                           │ │
│  │  └─────────────────────────────────────────────────────────────────┘ │ │
│  │                                                                       │ │
│  │  ┌─────────────────────────────────────────────────────────────────┐ │ │
│  │  │ 🏪 Bata - Uttara Branch                            [Edit] [⋯]   │ │
│  │  │ 📍 Sector 7, Uttara, Dhaka                                      │ │
│  │  │ 📞 +8801733333333  |  🕐 Mon-Sat: 9AM-7PM                       │ │
│  │  │ 🔗 Linked: Pathao Shop (PS-BATA-03)                              │ │
│  │  │ 📦 Pickups Today: 5 | Status: Active                            │ │
│  │  └─────────────────────────────────────────────────────────────────┘ │ │
│  │                                                                       │ │
│  │  ... (27 more stores)                                                │ │
│  │                                                                       │ │
│  │  [< Previous]  Page 1 of 3  [Next >]                                │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │  Bulk Actions                                                         │ │
│  ├───────────────────────────────────────────────────────────────────────┤ │
│  │  [📥 Import Stores from CSV]  [📤 Export Store List]                  │ │
│  │  [🔄 Sync Working Hours]  [📊 View Analytics]                         │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

### 12.5 Create Master Merchant Profile Form

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  Create Master Merchant Profile                                    [✕]      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Basic Information                                                          │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │ Merchant Name *                    [Beauty Orchestra____________]     │ │
│  │ Business Registration Number        [TRAD/12345/2020___________]     │ │
│  │ Contact Person Name *               [John Doe___________________]     │ │
│  │ Primary Phone *                      [+8801712345678____________]     │ │
│  │ Secondary Phone                      [+8801712345679____________]     │ │
│  │ Email                                [contact@beautyorchestra.com]     │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
│  Address Information                                                       │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │ Street Address *                     [123 Main Street____________]     │ │
│  │ City *                               [Dhaka_____________________]     │ │
│  │ District *                           [Dhanmondi_________________]     │ │
│  │ Postal Code                          [1205_____________________]     │ │
│  │ Landmarks                            [Near Dhanmondi Lake_______]     │ │
│  │                                      [📍 Auto-detect GPS]             │ │
│  │                                      📍 Lat: 23.7500, Long: 90.3667  │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
│  Working Hours *                                                           │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │ ☑ Monday     [09:00] to [18:00]  [Add Break]                         │ │
│  │ ☑ Tuesday    [09:00] to [18:00]  [Add Break]                         │ │
│  │ ☑ Wednesday  [09:00] to [18:00]  [Add Break]                         │ │
│  │ ☑ Thursday   [09:00] to [18:00]  [Add Break]                         │ │
│  │ ☑ Friday     [09:00] to [18:00]  [Add Break]                         │ │
│  │ ☑ Saturday   [10:00] to [16:00]  [Add Break]                         │ │
│  │ ☐ Sunday     [Closed]                                                │ │
│  │                                                                       │ │
│  │ [Copy to All Days]  [Set Same Hours for Weekdays]                    │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
│  Pickup Instructions (Optional)                                            │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │ ┌─────────────────────────────────────────────────────────────────┐ │ │
│  │ │ Ring bell twice. Parcels ready at counter.                      │ │ │
│  │ │                                                                 │ │ │
│  │ └─────────────────────────────────────────────────────────────────┘ │ │
│  │ Character count: 45/500                                              │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
│  Enterprise Account (Optional)                                              │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │ Link to Enterprise: [Select Enterprise ▼]  [Create New Enterprise]    │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
│                                                                             │
│                                    [Cancel]  [Create Profile]              │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 13. Appendix

### 13.1 Glossary
- **Master Merchant Profile**: The unified profile representing a physical store location
- **Sub-Merchant Account**: Individual merchant accounts from different platforms (Pathao Shop, Daraz, etc.)
- **Consolidated Pickup Request**: Single pickup request combining multiple orders from linked sub-merchant accounts
- **Fuzzy Matching**: Algorithm-based suggestion system for linking accounts based on similarity
- **Consolidation Window**: Time window (default: 2 hours) within which pickup requests are grouped together

### 13.2 Future Enhancements (Out of Scope)
- Machine learning-based matching improvements
- Automated consolidation window optimization
- Merchant self-service portal for profile management
- Advanced analytics and reporting dashboard
- Integration with additional e-commerce platforms
- Mobile app for merchants to update working hours

---

**Document End**


