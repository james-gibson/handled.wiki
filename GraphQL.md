# GraphQL

## Schema first vs Code first

### Schema First
GraphQL initially only supported code first, so schema first was created to fill in some gaps
Based around the SDL (get link). 
Simple graphs benefit, works best if there are a limited number of types to manage.

### Code First
Multiple ways to implement.


## Scaling
### Schema Stitching
Difficult to manage, resolution logic becomes detached from implementation

### Federation
Officially only supported by Apollo (currently)

It allows subgraphs to be domain specific. Given subgraphs [ users, books, reviews ] users and books are not related, while reviews relates to users by id (key fields, important) and books by id/isbn. The federated gateway uses the full graph to plan (query planner, gateway only) and execute each subquery against the relevant subgraphs. Once resolved the gateway assembles all the responses into the proper format. 

Subgraphs extend types. Apollo magic keeps it aligned. 

Each subgraph should be validated in context of the whole graph prior to releasing 