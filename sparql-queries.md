# OnTimeExecutedAction

CONSTRUCT {
    ?ac rdf:type gem:OnTimeExecutedAction .
}
WHERE {
    gc:elapse gc:numericAtTime ?te .

    ?o  a  gc:Obligation ;
           gc:obligationContent ?ta .

    ?ta a  gc:TemporalAction ;
           gc:numericStartTime ?st ;
           gc:numericDeadline ?d ;
           gc:actionContent ?ac .

    ?ac a  gc:RegulatedAction ;
           gc:numericAtTime ?t .

    FILTER (?t <= ?te)
    FILTER (?st <= ?t)
    FILTER (?t < ?d)
}

# FailedExecutedAction

CONSTRUCT {
    ?ac rdf:type gem:FailedExecutedAction .
}
WHERE {
    ?o  a  gc:Obligation ;
           gc:obligationContent ?ta .

    ?ta a  gc:TemporalAction ;
           gc:actionContent ?ac .

    ?ac a  :RegulatedAction .

    MINUS {
        ?ac a gem:OnTimeExecutedAction .
    }

}

# ActiveTemporalAction

CONSTRUCT {
    ?ta rdf:type gem:ActiveTemporalAction .
}
WHERE {
    gc:elapse gc:numericAtTime ?te .

    ?o rdf:type gc:Obligation ;
       gc:obligationContent ?ta .

    ?ta rdf:type gc:TemporalAction ;
        gc:numericStartTime ?st ;
        gc:numericDeadline ?d .

    FILTER (?st <= ?te)
    FILTER (?te < ?d)
}

# ExpiredTemporalAction

CONSTRUCT {
    ?ta rdf:type gem:ExpiredTemporalAction .
}
WHERE {
    gc:elapse gc:numericAtTime ?te .

    ?o rdf:type gc:Obligation ;
       gc:obligationContent ?ta .

    ?ta rdf:type gc:TemporalAction ;
        gc:numericDeadline ?d .

    FILTER (?d < ?te)
}

# TriggeredEvent

CONSTRUCT {
    ?ac rdf:type gem:TriggeredEvent .
}
WHERE {
    ?o rdf:type gc:Obligation ;
       gc:activationCondition ?ac .

    ?ac gc:numericAtTime ?t .
}


# Fulfilled

CONSTRUCT {
    ?o a gem:Fulfilled .
}
WHERE {
    ?o a :Obligation ;
       :obligationContent ?ta .
    ?ta a :TemporalAction ;
        :actionContent ?action .
    ?action a gem:OnTimeExecutedAction .
}

# Violated

CONSTRUCT {
    ?o a gem:Violated .
}
WHERE {
    ?o a :Obligation ;
       :obligationContent ?ta ;
       :activationCondition ?event .
    ?ta a gem:ExpiredTemporalAction ;
        :actionContent ?action .
    ?action a gem:FailedExecutedAction .
    ?event a gem:TriggeredEvent .
}

# Expired

CONSTRUCT {
    ?o a gem:Expired .
}
WHERE {
    ?o a :Obligation ;
       :obligationContent ?ta .
    ?ta a gem:ExpiredTemporalAction .
}

# Active

CONSTRUCT {
    ?o a gem:Active .
}
WHERE {
    ?o a :Obligation ;
       :obligationContent ?ta ;
       :activationCondition ?event .
    ?ta a gem:ActiveTemporalAction ;
        a :TemporalAction ;
        :actionContent ?action .
    ?action a gem:FailedExecutedAction .
    ?event a gem:TriggeredEvent .
}

# Entity 

CONSTRUCT {
    ?e rdf:type :Entity .
}
WHERE {

?e  rdf:type  ?d .
?d rdfs:subClassOf :Entity .

}


# Resource

CONSTRUCT {
    ?r rdf:type :Resource .
}
WHERE {

?r  rdf:type  ?d .
?d rdfs:subClassOf :Resource .

}
