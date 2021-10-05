

## Retrieve SNOMED CT code from DeviceDefinition

```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX fhir: <http://hl7.org/fhir/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT DISTINCT * WHERE {
    ?deviceDefinition a fhir:DeviceDefinition .
    ?deviceDefinition fhir:DeviceDefinition.identifier
                [ fhir:Element.id         [ fhir:value  "PrimaryDI" ] ;
                  fhir:Identifier.system  [ fhir:value  "http://hl7.org/fhir/DeviceDefinition"^^xsd:anyURI ] ;
                  fhir:Identifier.value   [ fhir:value  ?primaryDI ]
                ] .
    ?deviceDefinition fhir:DeviceDefinition.deviceName
                [ fhir:DeviceDefinition.deviceName.name
                          [ fhir:value  ?deviceName ] ;
                  fhir:DeviceDefinition.deviceName.type
                          [ fhir:value  "user-friendly-name" ]
                ] .
    ?deviceDefinition fhir:DeviceDefinition.type  
            [ fhir:CodeableConcept.coding  
                [ fhir:Coding.code     [ fhir:value  ?code ] ;                                          
                  fhir:Coding.display  [ fhir:value  ?display ] ;
                  fhir:Coding.system   [ fhir:value  ?system ] 
                  ] ].
    
    FILTER (str(?system) = "http://snomed.info/sct" )

}


```