# 0002. MongoDB as the data store

Status: Accepted (reasoning to be confirmed by the author)

## Context
Courses contain lectures and assessments with varying shapes. Progress and enrollment link students to courses.

## Decision
Use MongoDB through PyMongo, one collection per entity, with references by ObjectId. The connection string is read from `MONGO_URI`, so Atlas or a local container both work.

## Consequences
- Flexible schemas for quizzes and lectures, and a free hosted tier.
- Relationships are enforced in application code, not by the database.
- No indexes or schema validation are defined in the repo.
