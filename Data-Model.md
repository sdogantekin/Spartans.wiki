**1. communication**
* 2-n participant (ref - member)
* 1 position (ref)
* [dialogs]
	- participant (ref)
	- text
	- timestamp

**2. company**
* name
* [tag]

**3. position**
* company (ref) 
* [member] (ref)
* description
* [tag]

**4. member**
* company (ref)
* type - 0/1 recruiter / company representative
* name
* [tag]

**5. notification**
* data
* [tag]

**6. knowledgebase**
* [document]
	- name
	- desc
	- s3 link
        - [tag]