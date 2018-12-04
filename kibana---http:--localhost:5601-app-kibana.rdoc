choose tools

GET _search
{
  "query": {
    "match_all": {}
  }
}

{
  "name" : "Elastic",
  "location" : {
   "location" : {
     "state" : "CA",
     "zipcode" : 94123
   }
  }
}

