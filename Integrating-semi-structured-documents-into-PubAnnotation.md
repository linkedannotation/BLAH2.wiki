# Introduction
Currently PubAnnotation is able to annotate textual documents. PubAnnotation are allows to annotate denotations, relations and modifications in text. However, it is tricky to annotate semi-structured documents while preserving their structure. In this work we will mainly be looking at XML documents. Main motivation for annotating XML documents would be annotating tables which are using HTML-like structure and even figures if they can be retrieved in vector graphic format such as .svg. 

#Current PubAnnotation schema

Currently PubAnnotations looks like this:

```json
{
   "text": "IRF-4 expression in CML may be induced by IFN-α therapy",
   "denotations": [
      {"id": "T1", "span": {"begin": 0, "end": 5}, "obj": "Protein"},
      {"id": "T2", "span": {"begin": 42, "end": 47}, "obj": "Protein"},
      {"id": "E1", "span": {"begin": 6, "end": 16}, "obj": "Expression"},
      {"id": "E2", "span": {"begin": 31, "end": 38}, "obj": "Regulation"}
   ],
   "relations": [
      {"id": "R1", "subj": "T1", "pred": "themeOf", "obj": "E1"},
      {"id": "R2", "subj": "E1", "pred": "themeOf", "obj": "E2"},
      {"id": "R3", "subj": "T2", "pred": "causeOf", "obj": "E2"}
   ],
   "modifications": [
      {"id": "M1", "pred": "Speculation", "obj": "E2"}
   ]
} 
```

We want to allow backwards compatibility, so this schema should not change. However, json format for annotating XML documents will differ in some attributes.

# Proposed schema for XML
The only difference for XML semi-structured document is usage of xml parameter instead of text and span will  no more exist and span values and mapping of the xml element will be done using "xpath" attribute. 
```json
{
   "xml": "<table>
              <tr><td>parameter</td><td>number</td></tr>
              <tr><td>male/famale</td><td>15/18</td></tr>
          </table>",
   "denotations": [
      {"id": "T1", "xpath": "/table/tr[1]/td[1]", "obj": "Header"},
      {"id": "T2", "xpath": "/table/tr[1]/td[1]", "obj": "Stub"},
      {"id": "T3","xpath": "/table/tr[1]/td[2]", "obj": "Header"},
      {"id": "T4","xpath": "/table/tr[2]/td[1]", "obj": "Stub"},
      {"id": "T5", "xpath": "/table/tr[2]/td[2]", "obj": "Data"},
      {"id" : "T6","xpath": "substring(/table/tr[1]/td[1],2,5)", 
"obj": "substringEx"}
   ],
   "relations": [
      {"id": "R1", "subj": "T4", "pred": "dataOfHeader", "obj": "T1"},
      {"id": "R2", "subj": "T5", "pred": "dataOfHeader", "obj": "T3"},
      {"id": "R3", "subj": "T5", "pred": "dataOfStub", "obj": "T4"},
   ]
} 
```
There is also modification attribute, but it is not showed in this example as it is same as in original modification. 

PubAnnotation contain matching feature, so only relevant part of the XML document need to be added to the json annotation. Matching with relevant PMC document will be done by PubAnnotation automatically if the xml is sufficiently long (50+ characters). 