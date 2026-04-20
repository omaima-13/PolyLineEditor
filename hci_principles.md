# HCI Principles: Polyline Editor
Prepared by: Omaima Fatima (Seat No: 132)

According to Phase 3 (Design) of the Interaction Design Process, our system adheres to the following HCI principles:

### 1. Visibility of System Status
The system provides immediate visual feedback. When a user presses 'b', the starting point is rendered instantly. During a 'move' operation, the line rubber-bands to follow the cursor, ensuring the user always knows the state of their drawing.

### 2. User Control and Freedom
The 'd' (Delete) and 'm' (Move) keys provide a "digital safety net." Unlike physical drawing, where mistakes are permanent, our system allows users to undo errors or adjust vertices without destroying the rest of the shape.

### 3. Consistency and Standards
The application uses standard single-key triggers ('q' for quit, 'r' for refresh) that are common in technical software, reducing the learning curve for new users.

### 4. Error Prevention
By using Euclidean distance calculations to find the nearest vertex, the system prevents the user from accidentally deleting the wrong line segment. The system only acts when the user is within a specific proximity to a vertex.