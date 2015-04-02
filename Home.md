Original vision

ReCiter is a system for disambiguating author names in publication metadata. The algorithm is described in Johnson et al (2014), attached. The first functioning version of the algorithm was implemented by Steve Johnson in object-oriented perl, was designed to operate on raw Medline data, and wrote text files as output. The purpose of this project is to engineer an updated version of ReCiter, which will ingest data, assign scores to indicate the likelihood a given publication was authored by a person, and allow users to maintain accurate publication lists. The scoring method will employ the same basic approach as described in the 2014 paper, but will be generalized to operate on any bibliographic database; will read and write to database files; and will leverage institution data in novel ways to boost the system's accuracy.

* Input and output – Publication data are input from Scopus and Medline. At a minimum, ReCiter requires as input the target author's last name and first initial. Additional data elements may increase the accuracy of system output; these include current and past institutional affiliation, co-author names, and one or more seed publications. ReCiter outputs a list of article unique IDs belonging to the target author. The system outputs data to VIVO, to VIVO dashboard, and to the InfoEd grants tool.
* Frequency of use –  ReCiter will be used weekly to identify publications for newly hired faculty, and to suggest assignment of newly identified publications to individual VIVO profiles.
* Publication management module, for WCMC authors –  The user will be presented with a list of publications, or (alternatively) an empty list if no publications have yet been identified for the target researcher. Checkboxes will allow the user to select specific publications, which will in turn enable options to confirm or reject the selected publications. The user will also be offered the opportunity to add one or more publications by entering a list of article unique IDs.
* Administrative module, for VIVO data administrators –  The user will be presented with an option to review incoming publication matches or to run ReCiter for a new author.
* Review of incoming publication matches –  The system will present a list of new publications, along with suggested CWID(s) for each publication and a match confidence level. The information will be presented in summary form, with the option to click for details. A checkbox will default to yes (checked) for each author, and the user will uncheck the checkboxes for incorrect matches.
* The system will present a screen with a search box that will allow the user to enter ReCiter input for an author or list of authors. If the search is expected to take 30 seconds or less, a progress bar will display the time remaining. Otherwise, a popup message box will indicate the expected time remaining and will inform the user that an e-mail will be sent when the search is complete.

Institutionally sourced ReCiter input data: formats and examples
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th class="tg-031e">Data</th>
    <th class="tg-031e">Source(s)</th>
    <th class="tg-031e">Format</th>
    <th class="tg-031e">Example</th>
    <th class="tg-031e">Notes</th>
  </tr>
  <tr>
    <td class="tg-031e">Institutional affiliation</td>
    <td class="tg-031e">WOOFA</td>
    <td class="tg-031e">Bag of words</td>
    <td class="tg-031e">Epidemiology, School of Public Health, University of Minnesota, person@umn.edu, 55105; Centers for Disease Control and Prevention; United States</td>
    <td class="tg-031e">May include e-mail address, department, institution name, and mailing address including ZIP code</td>
  </tr>
  <tr>
    <td class="tg-031e">Relationship</td>
    <td class="tg-031e">?</td>
    <td class="tg-031e">Relationship type and person</td>
    <td class="tg-031e">Stephen Johnson, mentor; Stephen Johnson, patent application co-author</td>
    <td class="tg-031e">Relationship types include co-investigators, mentor/mentee, and patent co-author. May be currently or previously existing.</td>
  </tr>
  <tr>
    <td class="tg-031e">Department</td>
    <td class="tg-031e">WOOFA</td>
    <td class="tg-031e">Bag of words</td>
    <td class="tg-031e">ITS/Library</td>
    <td class="tg-031e">May include primary and secondary departments</td>
  </tr>
  <tr>
    <td class="tg-031e">Confirmed published paper</td>
    <td class="tg-031e">PubAdmin tool (asserted by author)</td>
    <td class="tg-031e">Scopus document ID</td>
    <td class="tg-031e">77956065203</td>
    <td class="tg-031e">Author has asserted or confirmed a specific publication</td>
  </tr>
  <tr>
    <td class="tg-031e">Track or area of excellence</td>
    <td class="tg-031e">?</td>
    <td class="tg-031e">?</td>
    <td class="tg-031e">?</td>
    <td class="tg-031e">People on some tracks publish more than people on other tracks</td>
  </tr>
  <tr>
    <td class="tg-031e">Name variants</td>
    <td class="tg-031e">?</td>
    <td class="tg-031e">Delimited name variant list</td>
    <td class="tg-031e">Bales ME; Bales M</td>
    <td class="tg-031e"></td>
  </tr>
  <tr>
    <td class="tg-031e">Year of terminal degree</td>
    <td class="tg-031e">?</td>
    <td class="tg-031e">Year</td>
    <td class="tg-031e">2008</td>
    <td class="tg-031e"></td>
  </tr>
</table>

Performance
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th class="tg-031e">e</th>
    <th class="tg-031e">Source(s)</th>
    <th class="tg-031e">Format</th>
    <th class="tg-031e">Example</th>
    <th class="tg-031e">Notes</th>
  </tr>
  <tr>
    <td class="tg-031e">Institutional affiliation</td>
    <td class="tg-031e">WOOFA</td>
    <td class="tg-031e">Bag of words</td>
    <td class="tg-031e">Epidemiology, School of Public Health, University of Minnesota, person@umn.edu, 55105; Centers for Disease Control and Prevention; United States</td>
    <td class="tg-031e">May include e-mail address, department, institution name, and mailing address including ZIP code</td>
  </tr>
  <tr>
    <td class="tg-031e">Relationship</td>
    <td class="tg-031e">?</td>
    <td class="tg-031e">Relationship type and person</td>
    <td class="tg-031e">Stephen Johnson, mentor; Stephen Johnson, patent application co-author</td>
    <td class="tg-031e">Relationship types include co-investigators, mentor/mentee, and patent co-author. May be currently or previously existing.</td>
  </tr>
  <tr>
    <td class="tg-031e">Department</td>
    <td class="tg-031e">WOOFA</td>
    <td class="tg-031e">Bag of words</td>
    <td class="tg-031e">ITS/Library</td>
    <td class="tg-031e">May include primary and secondary departments</td>
  </tr>
  <tr>
    <td class="tg-031e">Confirmed published paper</td>
    <td class="tg-031e">PubAdmin tool (asserted by author)</td>
    <td class="tg-031e">Scopus document ID</td>
    <td class="tg-031e">77956065203</td>
    <td class="tg-031e">Author has asserted or confirmed a specific publication</td>
  </tr>
  <tr>
    <td class="tg-031e">Track or area of excellence</td>
    <td class="tg-031e">?</td>
    <td class="tg-031e">?</td>
    <td class="tg-031e">?</td>
    <td class="tg-031e">People on some tracks publish more than people on other tracks</td>
  </tr>
  <tr>
    <td class="tg-031e">Name variants</td>
    <td class="tg-031e">?</td>
    <td class="tg-031e">Delimited name variant list</td>
    <td class="tg-031e">Bales ME; Bales M</td>
    <td class="tg-031e"></td>
  </tr>
  <tr>
    <td class="tg-031e">Year of terminal degree</td>
    <td class="tg-031e">?</td>
    <td class="tg-031e">Year</td>
    <td class="tg-031e">2008</td>
    <td class="tg-031e"></td>
  </tr>
</table>