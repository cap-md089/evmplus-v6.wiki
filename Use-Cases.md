# Use Cases
1. Actors
     1. Public
          1. To properly communicate event information, it is often expedient and desired to place some logistics information where it is easily accessible and not hidden behind account login credentials.  It is useful to allow those interested in membership an opportunity to see what kinds of activities in which the organization participates. 
          1. The public has no access to content restricted behind the authenticated login and all public access is read only.
     1. Member
          1. This is the group of people who are Civil Air Patrol members and would have some interest in understanding about or participating in events. 
          1. Members use the system to view event details and to indicate intent in participating in events by signing up.
          1. Members have permissions to view information and sign up for events when signed into the system via authenticated login
     1. Point of Contact
          1. This is a person who has information about a particular event.  A point of contact may be internal to the specific organization (within a unit account) or it may be external to that organization.
          1. In addition to all permissions of a Member, Points of Contact have permissions to modify event information for those events for which they have been assigned as a Point of Contact in the system.
     1. Cadet Staff
          1. Cadet Staff are cadet members who have been placed in positions of authority and responsibility.  This is assigned in the eServices web site and is inherited by EvMPlus.
          1. In addition to all permissions of a Member, Cadet Staff have tailored permission for system access.  For example, flight staff have access to contact information for those members of their flight.
     1. Manager
          1. A manager is a member who has responsibility for the management of events for a unit. 
          1. Managers have the same permissions as a Point of Contact but for all events, not just those for which a Manager is assigned as a Point of Contact.
     1. Administrator
          1. An administrator is someone responsible for assigning roles within the site.
          1. Administrators have permission to modify member permissions within their unit.
     1. System
          1. The system acts on the data store either as a result of some user-directed action or as a result of an automated, pre-defined sequence of commands.
          1. The system is configured to periodically pull data from eServices in the form of CAPWATCH files and upload those data to the EvMPlus database.
1. List of Use Cases
     1. View public calendar (public)
     1. View member content calendar (member)
     1. View public event information (public)
     1. View event member content information (members)
     1. Sign up for event (members)
     1. Modify sign up information (members)
     1. Download form as indicated in event information (members)
     1. Add event (manager)
     1. Modify event information (POC)
     1. Copy event (manager)
     1. Move event (POC)
     1. Delete event (manager)
     1. Add attendance records (POC)
     1. Scan add attendance records (POC)
     1. Display attendance email list (POC)
     1. Display attendance CAPID list (POC)
     1. Download attendance spreadsheet (POC)
     1. Modify attendance records/information (POC)
     1. View Notifications (members)
     1. View event list (members)
     1. View attendance (members, manager)
     1. Configure Multi-Factor Authentication (members)
     1. Manage temporary duty positions (manager)
     1. View/modify site configuration (administrator)
     1. Manage permissions (administrator)
     1. Select email addresses (members)
     1. Manage teams (manager)
     1. Indicate absence (members)
     1. View flight contact information (cadet staff)
     1. Create prospective member (manager)
     1. Manage prospective member accounts (manager)
1. Use Case Diagrams
![Use Case Diagrams](https://drive.google.com/file/d/1fxcwddSQSg4C45-19t3wArKHES-9RdZv/view?usp=sharing)
1. Use Cases
* Use Cases will be described using the following methodology:
![Description of Use Cases](https://drive.google.com/file/d/1zlGjyEWIQ7K8TC3dK1eGrCKOUYH-1eHS/view?usp=sharing)
     1. View public calendar (public)
          1. Name: View public calendar
          1. ID: UC1
          1. Description: View event names and placement on a monthly calendar on the EvMPlus site or on Google calendar
          1. Actors: Public, Members
          1. Organizational benefits: Coordination and communication of intended event activities to the public at large and also easy access to members without having to provide authentication information.
          1. Frequency of use: Very frequent (between bimonthly and daily)
          1. Triggers: User browses to unit EvMPlus.org page or visits unit Google calendar.
          1. Preconditions: Units must request and establish an EvMPlus account in order to publish events.
          1. Postconditions: Calendar is displayed.
          1. Main Course: 
               1. User opens browser and browses to unit EvMPlus site (ex: https://stmarys.evmplus.org)
               1. User clicks on 'Calendar' tab
               1. Calendar is displayed
          1. Alternate Courses: 
               1. User opens browser and browses to Maryland Wing web page (https://mdwg.cap.gov)
               1. User clicks on 'Calendars' tab
               1. Calendars are displayed
               1. User may deselect calendars that are not of interest
          1. Exceptions: 
     1. View member content calendar (member)
          1. Name: View event information
          1. ID: UC1
          1. Description: View details of event including who, what, when, where, how, and why
          1. Actors: 
          1. Organizational benefits: 
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. View public event information (public)
          1. Name: View event information
          1. ID: UC1
          1. Description: View details of event including who, what, when, where, how, and why
          1. Actors: 
          1. Organizational benefits: 
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. View event member content information (members)
          1. Name: View event information
          1. ID: UC1
          1. Description: View details of event including who, what, when, where, how, and why
          1. Actors: 
          1. Organizational benefits: 
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. Sign up for event (members)
          1. Name:
          1. ID: 
          1. Description:
          1. Actors:
          1. Organizational benefits:
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. Modify sign up information (members)
          1. Name:
          1. ID: 
          1. Description:
          1. Actors:
          1. Organizational benefits:
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. Download form as indicated in event information (members)
          1. Name:
          1. ID: 
          1. Description:
          1. Actors:
          1. Organizational benefits:
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. Add event (manager)
          1. Name:
          1. ID: 
          1. Description:
          1. Actors:
          1. Organizational benefits:
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. Modify event information (POC)
          1. Name:
          1. ID: 
          1. Description:
          1. Actors:
          1. Organizational benefits:
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. Copy event (manager)
          1. Name:
          1. ID: 
          1. Description:
          1. Actors:
          1. Organizational benefits:
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. Move event (POC)
          1. Name:
          1. ID: 
          1. Description:
          1. Actors:
          1. Organizational benefits:
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. Delete event (manager)
          1. Name:
          1. ID: 
          1. Description:
          1. Actors:
          1. Organizational benefits:
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. Add attendance records (POC)
          1. Name:
          1. ID: 
          1. Description:
          1. Actors:
          1. Organizational benefits:
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. Scan add attendance records (POC)
          1. Name:
          1. ID: 
          1. Description:
          1. Actors:
          1. Organizational benefits:
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. Display attendance email list (POC)
          1. Name:
          1. ID: 
          1. Description:
          1. Actors:
          1. Organizational benefits:
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. Display attendance CAPID list (POC)
          1. Name:
          1. ID: 
          1. Description:
          1. Actors:
          1. Organizational benefits:
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. Download attendance spreadsheet (POC)
          1. Name:
          1. ID: 
          1. Description:
          1. Actors:
          1. Organizational benefits:
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. Modify attendance records/information (POC)
          1. Name:
          1. ID: 
          1. Description:
          1. Actors:
          1. Organizational benefits:
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. View Notifications (members)
          1. Name:
          1. ID: 
          1. Description:
          1. Actors:
          1. Organizational benefits:
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. View event list (members)
          1. Name:
          1. ID: 
          1. Description:
          1. Actors:
          1. Organizational benefits:
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. View attendance (members, manager)
          1. Name:
          1. ID: 
          1. Description:
          1. Actors:
          1. Organizational benefits:
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. Configure Multi-Factor Authentication (members)
          1. Name:
          1. ID: 
          1. Description:
          1. Actors:
          1. Organizational benefits:
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. Manage temporary duty positions (manager)
          1. Name:
          1. ID: 
          1. Description:
          1. Actors:
          1. Organizational benefits:
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. View/modify site configuration (administrator)
          1. Name:
          1. ID: 
          1. Description:
          1. Actors:
          1. Organizational benefits:
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. Manage permissions (administrator)
          1. Name:
          1. ID: 
          1. Description:
          1. Actors:
          1. Organizational benefits:
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. Select email addresses (members)
          1. Name:
          1. ID: 
          1. Description:
          1. Actors:
          1. Organizational benefits:
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. Manage teams (manager)
          1. Name:
          1. ID: 
          1. Description:
          1. Actors:
          1. Organizational benefits:
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. Indicate absence (members)
          1. Name:
          1. ID: 
          1. Description:
          1. Actors:
          1. Organizational benefits:
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. View flight contact information (cadet staff)
          1. Name:
          1. ID: 
          1. Description:
          1. Actors:
          1. Organizational benefits:
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. Create prospective member (manager)
          1. Name:
          1. ID: 
          1. Description:
          1. Actors:
          1. Organizational benefits:
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
     1. Manage prospective member accounts (manager)
          1. Name:
          1. ID: 
          1. Description:
          1. Actors:
          1. Organizational benefits:
          1. Frequency of use: 
          1. Triggers: 
          1. Preconditions: 
          1. Postconditions: 
          1. Main Course: 
          1. Alternate Courses: 
          1. Exceptions: 
