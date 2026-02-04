# Academic Organization Ontology

This project presents an OWL 2 ontology that models the structure and activities of an academic organization, including universities, departments, programs, courses, students, professors, and administrative staff. The ontology was developed using Protégé and follows the principles of Description Logics covered in the course, with a clear separation between the TBox (conceptual schema) and the ABox (individual data).

## Model Overview

The ontology models the academic domain around a few core concepts. An AcademicOrganization contains one or more Universities, which in turn contain Departments. Departments offer Courses and AcademicPrograms (e.g. Bachelor and Master programs). Professors teach courses, while Students enroll in courses through an explicit Enrollment entity, which captures additional information such as the academic term and the academic program. Administrative staff are modeled separately and are linked to organizational units.

Relationships between entities are represented using object properties such as teaches / taughtBy, hasEnrollment, enrollmentCourse, enrollmentTerm, enrollmentProgram, enrolledIn, offersCourse, offersProgram, and partOf. The Enrollment class is explicitly modeled in order to represent enrollment-specific information and to support reasoning over students, programs, and academic terms.

## Reasoning and Inferred Knowledge

Several classes are defined using logical class expressions and are inferred automatically by a DL reasoner. Examples include TeachingProfessor and OverloadedProfessor (based on teaching activity and cardinality constraints), ActiveStudent and UndergraduateStudent (based on enrollments and academic programs), FallStudent (based on enrollment term), CSStudent (based on courses offered by a specific department), and TeachingDepartment (based on offered courses). These inferred classes demonstrate the use of existential restrictions, qualified cardinalities, value restrictions, inverse properties, and role-based reasoning.

The ontology has been checked for consistency using a reasoner, and DL Queries are used to validate the inferred knowledge and answer competency questions. The focus of the project is on correct modeling and meaningful inference rather than on the size of the dataset.
