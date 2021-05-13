Welcome to the practicework wiki!

The Question:
The email_list function receives a dictionary, which contains domain names as keys, and a list of users as values. Fill in the blanks to generate a list that contains complete email addresses (e.g. diana.prince@gmail.com).

`def email_list(domains):
	emails = []
	domains = {}
	for domain, group in domains.items():
	  for names in domains.values():
	    emails.append(names + "@" + group)
	return(emails)

print(email_list({"gmail.com": ["clark.kent", "diana.prince", "peter.parker"], "yahoo.com": ["barbara.gordon", "jean.grey"], "hotmail.com": ["bruce.wayne"]}))`

This is the output i got:
[]

I even debugged it in pycharm (i couldn't work VSC), got no errors, and the output came as that^, an empty list; which means items did not get append 
