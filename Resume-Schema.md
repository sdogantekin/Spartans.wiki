Bir resume'nin tam olarak nasıl olması gerektiğine ilişkin JSON örneğini ekliyorum.
https://jsonresume.org/schema/  adresindeki schemayı ve LinkedIn ile entegre edildiğinde gelebilecek verileri düşünerek geniş olarak planladım. Bazı veriler zamanla içeriye alınacak ancak yapıyı önceden oluşturmak için tümüne örnek verdim.

```json
{
  "basics": {
    "name": "John Doe",
    "label": "Programmer",
    "picture": "",
    "email": "john@gmail.com",
    "phone": "(912) 555-4321",
    "website": "http://johndoe.com",
    "summary": "A summary of John Doe...",
    "location": {
      "address": "2712 Broadway St",
      "postalCode": "CA 94115",
      "city": "San Francisco",
      "countryCode": "US",
      "region": "California"
    },
    "profiles": [{
      "network": "Twitter",
      "username": "john",
      "url": "http://twitter.com/john"
    }]
  },
  "work": [
    {
      "company": "LojiPlatform e-Ticaret Hizmetleri AŞ",
      "position": "Co Founder, CTO",
      "website": "",
      "startDate": "2015-03-01",
      "summary": "Solving and relieving the biggest pain in the ass of online commerce companies",
      "highlights": []
    },
    {
      "company": "eteration",
      "position": "Director of Professional Services",
      "website": "",
      "startDate": "2014-01-01",
      "summary": "",
      "highlights": [],
      "endDate": "2015-02-01"
    },
    {
      "company": "FikriGelgit",
      "position": "Consultant",
      "website": "",
      "startDate": "2013-07-01",
      "summary": "Business analysis and product development\nBlockchain design, smart contract development (solidity), \nenterprise architecture design",
      "highlights": []
    },
    {
      "company": "Central Securities Depository",
      "position": "Director of Software Development Department",
      "website": "",
      "startDate": "2003-08-01",
      "summary": "managing  of all  software related projects",
      "highlights": [],
      "endDate": "2013-01-01"
    },
    {
      "company": "Disbank",
      "position": "Specialist",
      "website": "",
      "startDate": "2000-06-01",
      "summary": "Workflow analysis and make an advise report for increasing efficiency, eliminating some risk points \nor reducing risk degrees in Credit Card workflow, POS workflow, Disbank Management Information System,\nBudget Information System and Profit Management System",
      "highlights": [],
      "endDate": "2003-06-01"
    },
    {
      "company": "Garanti Bank",
      "position": "Specialist",
      "website": "",
      "startDate": "1997-07-01",
      "summary": "Participated in financial analysis project that is used for financial statement analysis of  a firm",
      "highlights": [],
      "endDate": "1998-09-01"
    }
  ],
  "education": [
    {
      "institution": "Istanbul Teknik Üniversitesi",
      "area": "Electronic And Telecommunication Engineer",
      "studyType": "BS",
      "startDate": "1991-01-01",
      "gpa": "",
      "courses": [],
      "endDate": "1995-01-01"
    },
    {
      "institution": "Boğaziçi Üniversitesi",
      "area": "Economy",
      "studyType": "MA",
      "startDate": "1996-01-01",
      "gpa": "",
      "courses": [],
      "endDate": "1998-01-01"
    }
  ],
  "skills": [
    {
      "name": "Software Development",
      "level": "",
      "keywords": []
    },
    {
      "name": "Software Project Management",
      "level": "",
      "keywords": []
    },
    {
      "name": "Web Applications",
      "level": "",
      "keywords": []
    }
  ],
  "languages": [
    {
      "language": "English",
      "fluency": "Advanced"
    },
    {
      "language": "Turkish",
      "fluency": "Native"
    }
  ],
  "projects": [
    {
      "name": "Enterprise Integration via Secure Web Service",
      "startDate": "2011-07-01",
      "summary": "Enterprise integration via Secure and digitally signed web service is developed",
      "url": "",
      "endDate": "2012-01-01"
    },
    {
      "name": "e-General Assembly",
      "startDate": "2011-06-01",
      "summary": "General assembly meetings of companies...........",
      "url": "https://egk.mkk.com.tr"
    },
    {
      "name": "e-CAS Investor Notification and Alert System",
      "startDate": "2010-09-01",
      "summary": "The e-CAS (Electronic Customer Alert System) which was developed by a CSD .........",
      "url": "",
      "endDate": "2011-10-01"
    },
    {
      "name": "e-Governance Portal",
      "startDate": "2010-07-01",
      "summary": "The e-GOVERNANCE Portal, which is developed by a central securities depository as a communication bridge between companies and shareholders ........”.",
      "url": "http://www.mkk.com.tr",
      "endDate": "2012-07-01"
    },
    {
      "name": "Central Dematerialized System (CDS)",
      "startDate": "2003-08-01",
      "summary": "CDS is the central application that provides all the business service of electronic security system....",
      "url": "",
      "endDate": "2005-03-01"
    }
  ],
  "volunteer": [{
    "organization": "Organization",
    "position": "Volunteer",
    "website": "http://organization.com/",
    "startDate": "2012-01-01",
    "endDate": "2013-01-01",
    "summary": "Description...",
    "highlights": [
      "Awarded 'Volunteer of the Month'"
    ]
  }],
  "awards": [{
    "title": "Award",
    "date": "2014-11-01",
    "awarder": "Company",
    "summary": "There is no spoon."
  }],
  "publications": [{
    "name": "Publication",
    "publisher": "Company",
    "releaseDate": "2014-10-01",
    "website": "http://publication.com",
    "summary": "Description..."
  }],
  "interests": [{
    "name": "Wildlife",
    "keywords": [
      "Ferrets",
      "Unicorns"
    ]
  }],
  "references": [{
    "name": "Jane Doe",
    "reference": "Reference..."
  }]
}
```