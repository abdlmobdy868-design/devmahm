
1-hospital---------------

Ward(ward_id PK, Name)

Patient(patient_id PK, Name, DOB, ward_id FK → Ward, consultant_id FK → Consultant)



Consultant(consultant_id PK, Name)

Nurse(nurse_id PK, Name)

Drug(drug_code PK, Rec_Dosage)

Brand(drug_code FK → Drug, brand_name PK)

Examines(patient_id FK → Patient, consultant_id FK → Consultant, PK(patient_id, consultant_id))
 

Gives(nurse_id FK → Nurse, patient_id FK → Patient, drug_code FK → Drug, 
      Date, Time, Dosage, PK(nurse_id, patient_id, drug_code))


Supervises(ward_id FK → Ward, nurse_id FK → Nurse, PK(ward_id))

2-sales---------------------

SalesOffice(num PK, Loc)

Employee(emp_id PK, Name)

Property(property_id PK, Add, City, State, Zip, sales_office_num FK → SalesOffice)
Owner(owner_id PK, Name)

Has(property_id FK → Property, owner_id FK → Owner, Percent-owned, PK(property_id, owner_id))


Manage(emp_id FK → Employee, sales_office_num FK → SalesOffice, PK(sales_office_num))

Work(emp_id FK → Employee, sales_office_num FK → SalesOffice, PK(emp_id, sales_office_num))

3musiacn------------------------


Musician(musician_id PK, Name, Phone, St, City)


Instrument(instrument_name PK, Key)

Song(song_title PK, Author)

Album(album_id PK, Title, Date)

Produce(musician_id FK → Musician, album_id FK → Album, PK(album_id))


Play_Musician_Instrument(musician_id FK → Musician, instrument_name FK → Instrument, 
                         PK(musician_id, instrument_name))y

Play_Musician_Song(musician_id FK → Musician, song_title FK → Song, 
                   PK(musician_id, song_title))


Appears_At(album_id FK → Album, song_title FK → Song, PK(album_id, song_title)d
