# agent-mapping

![](https://img.shields.io/github/v/release/hmrc/agent-mapping)

## What is agent-mapping and why is it needed?

An Agent acts on behalf of one or more clients. To do so they require a valid relationship to be in place. 
As Agents move to MDTP, our intention where possible is that their Agent/Client relationships that exist in HoDs are honoured. 

The Mapping journey has arisen due to the need to honour SA relationships that are stored within CESA. 
The relationships are not stored in a normalised data store that can be queried. In order to understand if an Agent has a relationship with a client,
we have to retrieve the client record and check if the CESA Agent Ref is present. 
A prerequisite for this check is knowing the CESA Agent Ref, this is captured and linked to the Agents ARN via the Mapping journey.

### Automated testing
This service is tested by the following automated test repositories:
- [agent-services-account-ui-tests](https://github.com/hmrc/agent-services-account-ui-tests)
- [agent-onboarding-ui-tests](https://github.com/hmrc/agent-onboarding-ui-tests)
- [agent-mapping-performance-tests](https://github.com/hmrc/agent-mapping-performance-tests)

## API

### create mapping between ARN and available identifiers

    PUT  /agent-mapping/mappings/arn/:arn
   
path parameters:   
    
    :arn - AgentReferenceNumber
                   
examples:
    
    PUT /agent-mapping/mappings/arn/AARN0000002
    
responses:

    201 CREATED         if successfully captured and mapped one or more identifiers to the ARN
    401 UNAUTHORIZED    if user is not authenticated (missing bearer token or no active session)
    403 FORBIDDEN       if user is not authorised to use the endpoint (either has no identifiers eligible for mapping, not logged in with GG auth provider, or does not have agent affinity)
    409 CONFLICT        if all available identifiers has been already mapped
                       
### find SA mappings for the given ARN

    GET /agent-mapping/mappings/sa/:arn
    
responses:

    200 OK 
    {
        "mappings":[
            { "arn" : "AARN0000002", "saAgentReference" : "A1111A" },
            { "arn" : "AARN0000002", "saAgentReference" : "A1111B" }
        ]
    }
    
    404 NOT FOUND

### find other identifier mappings for the given ARN

    GET /agent-mapping/mappings/key/:key/arn/:arn  
    
supported keys: `char`,`gts`,`mgd`,`novrn`,`ct`,`paye`,`sdlt`
    
responses:

    200 OK 
    {
        "mappings":[
            { "arn" : "AARN0000002", "identifier" : "XYZ00000" },
            { "arn" : "AARN0000002", "identifier" : "ABCD9999" }
        ]
    } 
    
    404 NOT FOUND 
    

### find all mappings for the given ARN

    GET /agent-mapping/mappings/arn/:arn
    
responses:

    200 OK
    {
        "IR-SA-AGENT": [ "A1111A", "A1111B" ],
        "IR-SDLT-AGENT": [ "AAA0008" ],
        "HMRC-MGD-AGNT": [ "737B.89" ],
        "HMRC-GTS-AGNT": [ "AB8964622K" ],
        "IR-CT-AGENT": [ "B2121C" ],
        "HMCE-VAT-AGNT": [ "101747696", "101747641" ],
        "HMRC-NOVRN-AGNT": [ "FGH7996KUJ" ],
        "HMRC-CHAR-AGENT": [ "FGH7996KUJ" ],
        "IR-PAYE-AGENT": [ "F9876J" ]
    }

    200 OK
    {}

    401 UNAUTHORIZED    if user is not authenticated

### find ARN mappings for the given enrolment key and agent code

    GET /agent-mapping/mappings/service/:enrolmentService/value/:value

path parameters:

    :enrolmentService - legacy enrolment key
    :value - identifier for the enrolment (agent code)

supported keys: 
    "IR-SA-AGENT", "IR-SDLT-AGENT", "HMRC-MGD-AGNT", "HMRC-GTS-AGNT", "IR-CT-AGENT", "HMCE-VAT-AGNT", "HMRC-NOVRN-AGNT", "HMRC-CHAR-AGENT", "IR-PAYE-AGENT"

responses:

    200 OK
    [ "JARN1234567", "JARN7654321" ]

    200 OK
    []

    401 UNAUTHORIZED    if user is not authenticated

### find ARN mappings for the given agent code

    GET /agent-mapping/mappings/code/:code

path parameters:

    :code - agent code

responses:

    200 OK
    [ "JARN1234567", "JARN7654321", "JARN1111111" ]

    200 OK
    []

    401 UNAUTHORIZED    if user is not authenticated

### check mapping status for the given ARN

    GET /mapping-status/service/:enrolmentService/value/:value

    See mappings-status-api.yaml for details of the response.

### License

This code is open source software licensed under the [Apache 2.0 License]("http://www.apache.org/licenses/LICENSE-2.0.html")
