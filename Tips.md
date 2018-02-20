Request and response are influenced by Ring: https://github.com/ring-clojure/ring/blob/master/SPEC#L109 Not 100% compatabile because Clojurescript

# Request


# Response
Note it is recommended to use Ring response even vanilla string or data structures are also supported.

* Azure likes to guess content-type from client headers. Setting explicit content-type ensures that function
  app outputs data as JSON instead of XML. Ref: https://stackoverflow.com/questions/42636106/how-to-disable-xml-serialization-in-azure-functions 

