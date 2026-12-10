# WORKSHEET 3

## UML Class Diagram, Design Explanation, and Approval

### 1. UML Class Diagram (Upload as Separate Image File)

Create your UML Class Diagram using an appropriate diagramming tool.

Your diagram should include:

- Class names
- Attributes
- Methods
- Relationships
- Appropriate UML notation
- Multiplicity/cardinality, where appropriate

---<img width="570" height="822" alt="image" src="https://github.com/user-attachments/assets/14088286-8bd9-4a00-b063-3548433bc8a2" />


### 2. Explain Your Class Diagram
| Class | What does it represent? | Why is it needed? |

Class: Student
What does it represent? If a student loses or breaks something  in the laboratory then they must complete an accident report and provide a new item.
Why is it needed? It is important that it can be established who reported and replaced an item. Students should be able to ‘report’ and replace an item.

Class: Incident Report 
Why does it represent? A document that contains the details about the incident, like what happened, where, what, when, who was involved and its current status.
Whys is it needed? All relevant information  and progress must be documented and recorded during the evaluation , sign off and re-submission phases.

Class: Teacher 
What does it represent? A school staff member assigned to review, evaluate, and approve submitted reports.
Whys is it needed? It represents the auth figure responsible for verifying  the report and giving official approval of feedback.

Class: LabRegistrar
What does it represent? The school personnel in charge of managing, processing, etc. of all approved incident reports.
Why is it needed? It handles the administrative  side like receiving approved reports, storing them, and managing the official records. |


#### A. Explain Your Classes

| Class | What does it represent? | Why is it needed? |
Class: Student
What does it represent? If a student loses or breaks something in the laboratory, they must complete an accident report and provide a new item.
Why is it needed? It is important to establish who reported and replaced an item. Students should be able to report and replace an item.

Class: Incident Report
What does it represent? A document that contains the details about the incident, including what happened, where, when, who was involved, and its current status.
Why is it needed? All relevant information and progress must be documented and recorded during the evaluation, sign-off, and resubmission phases.

Class: Teacher
What does it represent? A school staff member assigned to review, evaluate, and approve submitted reports.
Why is it needed? It represents the authority figure responsible for verifying the report and giving official approval or feedback.

Class: LabRegistrar
What does it represent? The school personnel in charge of managing and processing all approved incident reports.
Why is it needed? It handles the administrative side, such as receiving approved reports, storing them, and managing official records.

#### B. Explain Your Relationships

| Relationship | Explanation |
Relationship: Student and IncidentReport (submits)
Explanation: The action where a Student creates and submits an IncidentReport. This links the student to the specific report they filed.

Relationship: IncidentReport and Teacher (reviews and approves)
Explanation: The workflow where a Teacher evaluates and reviews an IncidentReport. A teacher can review and approve zero or more reports, while each of these reports is tied to 1 teacher.

Relationship: IncidentReport and LabRegistrar (manages and processes)
Explanation: The workflow where a LabRegistrar handles an IncidentReport. A lab registrar can manage and process zero or more reports, and each of these reports is associated with 1 lab registrar.

#### C. Overall Design Explanation
Our system digitizes the process of replacing broken or lost laboratory items through four classes: Student, IncidentReport, Teacher, and LabRegistrar. The Student submits an IncidentReport containing the details of the incident, such as the item, date, time, location, and students involved. The Teacher reviews and approves the report, then the LabRegistrar processes it and sends replacement instructions. After the Student returns the replacement item, the LabRegistrar accepts it and the report's status is updated. IncidentReport is the center of the design because it connects all the users and lets the system track each case, reducing the need for paper forms and face-to-face signatures.


