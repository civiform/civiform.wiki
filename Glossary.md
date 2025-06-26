# Glossary of CiviForm Terms

## Table of Contents
- [Page names](#page-names) 
- [Other business terms](#other-business-terms) 
- [Terms in Code](#terms-in-code)  
  - [Question related terms and classes](#question-related-terms-and-classes)   

## Page names

| Page name  | Previous names | Page clipping |
| ------------- | ------------- | ------------- |
| Applicant Home | Landing<br> Home<br> Program Index<br> Applicant Program List<br> Applicant Application Index| ![image](https://github.com/user-attachments/assets/29396c78-6a00-4724-9d85-c388dd97e7fa) |
| Program Overview  | Program Details<br> Program Preview | ![image](https://github.com/user-attachments/assets/0c119f3a-281c-44a2-b516-a03e9d47a57f) |
| Confirmation | Upsell | ![image](https://github.com/user-attachments/assets/2b0c7689-fd86-4f16-bf7e-b286e8027c5b) |

## Other business terms

| Preferred term | Previous names |
| ------------- | ------------- |
| Pre-screener | Common intake form |

## Terms in Code

## Question related terms and classes
- `QuestionDefinition`  ([source](https://github.com/civiform/civiform/blob/main/server/app/services/question/types/QuestionDefinition.java)) -  The spec for a question, contains its ID, name, path, text, etc.
- `ProgramQuestionDefinition` ([source](https://github.com/civiform/civiform/blob/main/server/app/services/program/ProgramQuestionDefinition.java)) - A wrapper around a `QuestionDefinition`, to put it in the context of a `ProgramDefinition`. Holds information about a question's optionality, if address correction is enabled, etc.
- `ApplicantQuestion`  ([source](https://github.com/civiform/civiform/blob/main/server/app/services/applicant/question/ApplicantQuestion.java)) - Represents a question in the context of a specific applicant. Holds a `ProgramQuestionDefinition` and an applicant's `ApplicantData`, and has methods for accessing the question details, metadata about the question, or question-type-specific subclasses of `AbstractQuestion`.
- `AbstractQuestion` ([source](https://github.com/civiform/civiform/blob/main/server/app/services/applicant/question/AbstractQuestion.java)) - Superclass for other `*Question` classes. Contains an `ApplicantQuestion` and provides `QuestionType`-specific methods for accessing the paths and the answers for each scalar in the question for the `ApplicantData` in the `ApplicantQuestion`.
- `NameQuestion` and other subclasses of `AbstractQuestion`  ([source](https://github.com/civiform/civiform/blob/main/server/app/services/applicant/question/NameQuestion.java)) - `QuestionType`-specific accessors for the paths and answers in the `ApplicantQuestion`'s inner `ApplicantData`.
- *Contextualized Path* - A contextualized path is the question path, but in the specific context of an applicant. For non-repeated questions, this path is the same across all applicants. For repeated questions, this path is the path to the question for a specific repeated entity. This is not a specific type, but rather a specific way of using the `Path` type.
- *JsonPath* - JsonPath is the library used to access and build JSON documents: https://github.com/json-path/JsonPath