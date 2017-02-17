* Rnp/{userAccountId}/Subdivision/{studyYearId}

` [
{  
  "mark": number,  
  "name": string,  
  "id": number  
 },...] `

***

* Rnp/{userAccountId}/Okr/{studyYearId}/{chosenSubdivisionId}/{chosenSubdivisionMark}  

` [
  {  
   "name": string,  
   "id": number  
  },...] `

***

* Rnp/{userAccountId}/Specialization/{studyYearId}/{chosenSubdivisionId}/{chosenSubdivisionMark}/{okrId}

` [{
  "code": string,  
  "name": string,  
  "id": number  
},...] `

***

* Rnp/{userAccountId}/StudyForm/{studyYearId}/{chosenSubdivisionId}/{chosenSubdivisionMark}/{specializationId}

` [{
  "name": string,
  "id": number
},..] `

***

* Rnp/{userAccountId}/XMLCode/{studyYearId}/{chosenSubdivisionId}/{chosenSubdivisionMark}/{specializationId}/{studyFormId}

` [{
  "name": string,
  "id": number
},...] `

***

* Rnp/{userAccountId}/StudyGroup/{chosenSubdivisionId}/{chosenSubdivisionMark}/{rnpId}

` [{
  "name": string,
  "id": number
},...] `

***

* Rnp/{userAccountId}/RNPRows/{chosenSubdivisionId}/{chosenSubdivisionMark}/{rnpId}

` [{  
  "cycleName": string,  
  "rnpRows": Array<Object*> [ ]
},...] `  
`Object* :
  {
      "rnp": Object {
        "name": string,
        "id": number
      },
      "subdivisionName": string,
      "credits": number,
      "countLecture": number,
      "countPractice": number,
      "countLaboratory": number,
      "independentStudentWork": number,
      "cycleName": string
       } `

***
