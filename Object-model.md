## Result
* `solvedModels` : Array of SolvedModel : foreign key
* `applicant` : Applicant : foreign key
* `solvedDate` : Date
## SolvedModel
* `model` : Model : foreign key
* `mark` : boolean
* `comment` : {good: string, bad: string}
## Model 
* `url` : string
* `answer` : boolean : private
* `name` : string
* `_id` : string
## Applicant
* `surname`: string
* `first_name`: string
* `second_name`: string
* `email`: string
* `token`: string
* `status`: string
* `created`: Date
* `comment`: string
* `expires`: Date
## Employer
* `name` : string
* `login` : string
* `password` : string
* `email` : string
* `notify` : boolean
