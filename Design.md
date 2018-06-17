Welcome to the sumit1606-cs5200-summer-2018-bhanwala wiki!

UML CLASS DIAGRAM:-

<a href="https://ibb.co/kmWUCy"><img src="https://preview.ibb.co/kYpGsy/Screen_Shot_2018_06_17_at_4_37_59_PM.png" alt="Screen_Shot_2018_06_17_at_4_37_59_PM" border="0"></a>


SEQUENCE DIAGRAM:-
<a href="https://ibb.co/d2SakJ"><img src="https://preview.ibb.co/eSKAKd/sequence.png" alt="sequence" border="0"></a>


Problem Statement: Search on different criteria and schedule appointment with Doctor
In this project we are going to create a system where a user can search doctor on different criteria like state, doctor's specialties, symptoms, insurance supported and schedule appointment with a doctor of his /her choice. At this phase of our project, we have identified three actors namely patient, doctor and insurance provider. There will be an admin and few searching facilities for anonymous user by default, however for anonymous user to book an appointment with the doctor he/she have to first login inside the system. We will be treating doctor's appointment, health insurance and blogs(which can be followed by other doctors or users) as three domain objects to work on. 
 For each human user, list at least 3 goals the user could accomplish using your Website:
1.	An anonymous user can search doctor on different criteria, can view doctors’ profiles, lookup different insurance and plans available and read blogs written by doctors. 
2.	A patient can search doctor on different criteria, schedule an appointment, get diagnosis report, and see the bills accumulated in his/her insurance plan. Patient can like doctors’ blogs and follow them.
3.	 A doctor can manage his appointments, manage insurance being supported by him, write blogs, follow other doctors.
4.	 Insurance provider can manage the insurance plans being offered, see the doctors supporting his plans, manage existing customers, and follow doctors online by liking or following their Blog. 
5.	Admin can read, write, update, and delete any data related to domain objects or actors. 
 For each human user, list at least 2 relations with other users:
1.	A patient can interact with doctor by scheduling and appointment or following them online. Patient interact with insurance provider by keeping active enrollment in their plan. 
2.	A doctor interacts with patient by appointment schedule and providing diagnosis report to patient. Doctor share patient's bill with insurance provider.
3.	Insurance provider follows doctor online and like their blog. Manages the active subscriptions of their plans by doctors and patients. Furthermore, this can be extended to find the coverage of the plans. 
4.	Admin interacts with all other users by default as he has full access to the system. Admin can read, write, update, and delete any data related to domain objects or actors.
5.	Anonymous user can search doctors as well as insurance plan. Can read a doctor’s blog.
For each human user, list at least 2 relations with domain objects:
1.	Patient can schedule appointment. Follow a doctor or like his blog. He can pay/subscribe to insurance plan.
2.	Doctor conducts appointments with patients. Write blogs and can follow or like other doctor’s blog.
3.	Insurance provider manages insurance, follow a doctor or like his blog.
4.	Anonymous user can look up for health insurance plans, view blogs written by doctor.
For each domain object, list at least 2 relations with other domain objects:
1.	Appointment generates bill, which is covered by Insurance.
2.	Insurance covers the bills generated during doctor’s appointments.
3.	A doctor can read  and write blog which can be read by patient too. Doctor can comment on the blogs.
 
 We will be using BetterDoctor API https://developer.betterdoctor.com/documentation15 to fetch data on the runtime. So each time a user will search symptoms or a doctor we give make a call to the api which will give us a list of doctors and containing their specialties. If than the user tries to book an appointment than the system will check if the doctor is present or not. If not present we will add the doctor to the Doctor table as an entity. Hence in this way we will add data.
