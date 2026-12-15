# Ergaa: Participant Information, Consent and Withdrawal Forms (Recording Study)

*Addis Ababa University · College of Technology and Built Environment (CTBE) · School of Electrical and Computer Engineering (SECE) · BSc Thesis*

**Version 2 · [date]** · This English version is the master text. The Amharic version is a translation; if they differ, the English version applies. Fill in the parts in [brackets] before use. This is a working template, not legal advice.

---

## Part 1. Participant information and consent form

**Study title:** Ergaa: Edge-Optimized Mobile Computer Vision for Ethiopian Sign Language

**Researchers:** Lemi Negeso (UGR/1087/15) and Solomon Hizkiel (UGR/2559/15)

**Advisor:** Dr. Bisrat Derebssa Dufera

**Researcher contact:** phone [phone numbers] · email [email]

**Approval reference:** [ethics or department approval number, once issued]

**Participant ID (filled in by the researcher):** ____________

### 1. What the study is about

We are building a prototype Android app that recognises about 30 Ethiopian Sign Language (EthSL) signs and shows their meaning as Amharic text. The app can also play a demonstration video of a sign for a chosen Amharic phrase. To train and test the app, we need to video-record people performing these signs.

The app is a student thesis prototype. It is not a medical, legal or emergency tool, and it does not replace interpreters.

### 2. What taking part involves

- **Two recording sessions on different days**, at [place]. Each takes about [45–60] minutes, and you can take a break whenever you want.
- A person fluent in EthSL shows or confirms each sign for you first.
- You stand or sit in front of a smartphone on a stand. For each take, the phone counts down and then records for a few seconds while you perform the sign.
- You perform each sign about [5–6] times per session, so about [10–12] times in total.
- We also ask you to make about [10] short movements per session that are **not** signs from the list (for example, scratching your head, waving, or a different sign). These teach the app to say "I don't recognise this" instead of guessing.
- Software then extracts hand position points ("landmarks") from the videos.
- This information can be explained to you in EthSL, Amharic or English. Ask for the one you prefer.

### 3. What information we collect

- **Video of your hands, upper body and face.** Your face will be visible in the recordings, because signs are performed in front of the body and the camera must see the whole signing space.
- **Landmark data:** numbers describing the positions of your hand joints in each analysed frame. Landmark data contains no images.
- **Session details:** date, session number, lighting, camera position, which hand you sign with mainly, and that you are fluent in EthSL.
- We do **not** ask about your health or hearing status.
- Your name appears only on this form and in a separate, protected list that links names to participant IDs. It is never stored in the dataset.

### 4. Risks and benefits

The risks are small: tiredness, discomfort at being recorded, and a small privacy risk if recordings were misused. Section 5 describes how we reduce that risk. There is no direct benefit to you; you will be contributing to accessibility research. [Refreshments and local transport costs up to [amount] birr will be covered.]

### 5. How your information is protected

We keep your information in two separate forms:

**a) Videos (contain your face)**

- Recorded on a phone owned by the research team and copied to an encrypted laptop **by cable** on the same day, then deleted from the phone.
- Kept only in encrypted storage that only the two researchers [and, if needed, the advisor] can open.
- **Never uploaded to the internet or any cloud service.**
- Used only to extract landmark data again if our processing method changes.
- Deleted by **[31 July 2027]**, or earlier if you choose "No" for statement 5 below or withdraw.
- Never shared or published outside the research team unless you agree separately below.

**b) Landmark data (numbers only, no images)**

- Labelled with your participant ID only, never your name.
- Used to train and test the app's recognition model.
- Stored in the project's **private** online folder (Google Drive) and processed on online computing services (Google Colab or Kaggle). These services may store data on servers outside Ethiopia. Only the research team has access.

**In addition:**

- The list linking names to participant IDs and this signed form are kept offline and encrypted, apart from both the videos and the landmark data.
- Results are reported only as totals and averages (for example, "accuracy across all signers") and never identify you.
- University authorities may review study records to check that the study follows its approval.

### 6. Taking part is voluntary

You can refuse to take part, stop at any time, or skip any sign, without giving a reason and with no consequence.

You can also withdraw after a session by telling a researcher, contacting us at [phone / email], or filling in Part 2 of this document.

- **If you withdraw before [dataset lock date, planned 14 February 2027]**, we will delete all your videos, your landmark data and your entry in the linking list within [14] days.
- **If you withdraw after that date**, we will still delete your videos and stop any further use of your data. However, we cannot undo its effect on models already trained or on totals already reported.

### 7. Questions and complaints

For questions or complaints about the study, contact the researchers at [phone / email], the advisor at [contact], or [ethics committee or department office contact].

### 8. Consent statements

Please tick **Yes** or **No** for each statement.

**Required to take part**

1. ☐ Yes ☐ No: I am 18 years old or older.
2. ☐ Yes ☐ No: I have read this form, or it has been explained to me in a language I understand, and I have had the chance to ask questions.
3. ☐ Yes ☐ No: I agree to be video-recorded, with my face visible, while performing signs and other short movements in two sessions, and to landmark data being extracted from the recordings.
4. ☐ Yes ☐ No: I agree that my landmark data (numbers only, labelled with my participant ID) may be stored in the project's private online folder and processed on online computing services, as described in section 5b.
5. ☐ Yes ☐ No: I understand that I can stop or withdraw at any time without giving a reason.

**Optional choices (answering "No" does not affect your participation)**

6. ☐ Yes ☐ No: My raw videos may be kept, encrypted, until [31 July 2027] so the team can extract the data again if needed. If "No", my videos are deleted as soon as my landmark data has been extracted and checked.
7. ☐ Yes ☐ No: Short clips of my videos may be used in the thesis defence slides or report, with my identity protected as far as possible.
8. ☐ Yes ☐ No: My landmark data (no video) may be shared, with the same protections, with future AAU students or researchers.
9. ☐ Yes ☐ No: My recorded videos may be used as sign demonstration videos inside the Ergaa app (my hands and face would be visible).

### 9. Signatures

Participant: name ______________________ signature or mark ______________ date ____________

Interpreter or witness (if used): name ______________ language or mode (EthSL, Amharic, other) ____________ signature ____________ date ________

Researcher: name ______________________ signature ______________ date ____________

The participant receives a signed copy.

---

## Part 2. Withdrawal form

**Study title:** Ergaa: Edge-Optimized Mobile Computer Vision for Ethiopian Sign Language

**Participant name or ID:** ______________________ **Date:** ____________

Please tick **one** option only.

- ☐ **Stop taking part.** I do not want to take part any more. The data already collected may be used for the study.
- ☐ **Stop and have my data deleted.** I do not want to take part any more, and I ask that all my videos, my landmark data and my entry in the linking list be deleted.
- ☐ **Withdraw optional permissions only.** I will continue taking part, but I withdraw the permission I gave for consent statement number(s) ______________.

I understand that if the dataset has already been locked or a model trained, my raw data will still be deleted and not used further, but models already trained and totals already reported cannot be changed.

Reason (optional): ______________________________________________

How would you like us to confirm that this has been done? ______________________

Participant signature or mark: ______________ Date: ____________

**For researcher use only**

Date received: ________ Participant ID: ________

Actions completed: ☐ raw videos deleted ☐ landmark files deleted (local and online folder) ☐ linking-list entry removed ☐ backup copies deleted ☐ scanned consent form handled as requested

Date confirmed to participant: ________ Researcher signature: ______________
