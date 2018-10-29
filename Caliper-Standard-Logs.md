# Caliper Event Logs Standard: Design Flow 


### Context
Find an interoperability standard for educational click stream data. IMS Caliper provides this required unified learning data environment which allows to measure, predict, visualize and report the learning activity. 
As of right now there is no standard used by edX. The logs are transformed to a self created format, used by edX Analytics, which are not flexible to share between potential sources of learning data.

### Proposed Solution
IMS Caliper Specification
A standard to define rules, relationships and interaction of learning activities. A high level Caliper Event is explained below: 

<img src="http://drive.google.com/uc?export=view&id=1PRi0edDWy4nFaeufu4DimmJRGY7ff6AH" atl="Event" />


### Proposed Design Flow
The following diagram describes the purposed design flow of [Pull Request](https://github.com/ucsd-ets/edx-platform/pull/2)

<img src="http://drive.google.com/uc?export=view&id=1H6M3Dpa3zZMct_pWS7NQIdFQiW51xzPc" alt="Event Flow" />


- **Processed Event:** Event transformed by edX processors.
- **Caliper Specific Processor:** Processor to map event to specific caliper transformer function.
- **Base Caliper Transformer:** Transformer to implement generic `Caliper` standards.
- **Transformer A, B, C...** Event specific caliper transformer function.

##### Reference 

- https://www.imsglobal.org/sites/default/files/caliper/v1p1/caliper-spec-v1p1/caliper-spec-v1p1.html#dataSerialization

- http://www.laceproject.eu/blog/ims-caliper-published-we-now-have-a-clearer-picture-how-activity-streams-should-be-described/