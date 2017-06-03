* communication
** 2-n participant (ref - member)
	1 position (ref)
	[dialogs]
		- participant (ref)
		- text
		- timestamp
- company
	name
- position
	company (ref) 
	n member (ref)
- member
	company (ref)
        type - 0/1 recruiter / company representative
- notification
	data
- knowledgebase
	[document]
		name
		desc
		s3 link