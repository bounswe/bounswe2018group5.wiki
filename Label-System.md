If you work on or contribute to some open-source project on a Github repository, Github labels are a must-have for organizing developers’ work. There is no doubt on how strong custom labels can become to identify and differentiate issues among others, considering the default but inadequate labels(_bug, duplicate, enhancement, help wanted, invalid, question, wontfix_) Github provides.

Default labelling system provides no context to other developers about the status or priority of an issue, only type of the issue is offered. This causes no problem if you are the only contributor to the project but with a team of developers, it is much more useful to see the status, type and the priority of an issue at one glance.

To implement this, our team used a plain but efficient labelling system. We have 4 main type of labels which are **status** labels, **priority** labels, **effort** labels and **type** labels. These four main labels will be used as a prefix and a context corresponding to that label will follow, i.e. “**Type: Wiki**” or “**Priority: High**”. Let us start with our **status** labels.

![](https://i.hizliresim.com/dOGyOD.jpg)

These states cover every status, worth to know, an issue may currently be in. The thing is that an issue may be labeled with only one of the labels above since it doesn't really make any sense if an issue is both labeled by "**Status: In Progress**" and "**Status: Completed**". Now we can immidiately see the progress of each issue at a glance. It would also be beneficial to detect the type of issue we are looking at, which is where we use **type** labels.

![](https://i.hizliresim.com/PlrLO5.jpg)

You might notice that we preserved some default labels such as **question** and **bug**. Again, these secondary labels cover every possible kind an issue may be. An issue still can have only one **type** label because it would not be very meaningful for an issue to possess labels "**Type: Bug**" and "**Type: Maintenance**" at the same time.

We have other types of labels, **effort** which have sub-labels _high_, _medium_ and _low_ and **priority** which has the same subtypes as **effort** but with an extra sub-label, _critical_. 

Using this powerful labelling system, we can classifiy and monitor issues a lot better than could we with default labels. We can get considerable amount of information about an issue at a glance. 

Still doesn't make sense after all? Here, have a look below and check it out yourself!
![](https://i.hizliresim.com/rO2lP7.jpg)
# Explanation Of Each Issue Label
 We previously had 4 main type of labels which were **status** labels, **priority** labels, **effort** labels and **type** labels however later on we have decided to include  **platform** labels too.

* ### 1.Effort Labels:
   * **1.1. Effort: High**:  Indicates that the issue requires a lot of effort and is very time consuming .(For issues which takes more than 1 day to be resolved)
   * **1.2. Effort: Medium**:  Indicates that the issue is not so much time demanded but still needs some time to be fixed.(For issues which takes around 1 day to be resolved)
   * **1.3. Effort: Low**:  Indicates that the issue is easy to be fixed.(For issues which takes couple of hours to be resolved)

* ### 2.Platform Labels:
   * **2.1. Platform: Android**:  Indicates that the issue is related to the android development platform .
   * **2.2. Platform: Web**:  Indicates that the issue is related to the web development platform .

* ### 3.Priority Labels:
    * **3.1. Priority: Critical**:  Indicates that the issue requires immediate action and must be completed as soon as possible.Not fixing the issue would be a serious error.
    * **3.2. Priority: High**:  Indicates that the issue is not critial but still is very important.After the critial issues are fixed these issues needs to be fixed afterwards before any other issues
    * **3.3. Priority: Medium**:  Indicates that the issue is not very important but still needs some attantion.
    * **3.4. Priority: Low**:  Indicates that the issue does not play an important role in the project and can be self assigned to anyone who is willing to contribute to the project.

* ### 4.Status Labels:
    * **4.1. Status : Abandoned**:    Indicates that the issue is no longer important to requestor and no one has shown any interest in it so it is left abandoned.
    * **4.2. Status : Accepted**:   Indicates that the issue is assigned to someone.
    * **4.3. Status : Available**:  No one has claimed responsibility for resolving the issue yet.
    * **4.4. Status : Blocked**:  Indicates that there is another issue that needs to be resolved first in order to fix the current issue.
    * **4.5. Status : Completed**: Indicates that nothing more to be done with the issue and it is waiting to be closed down by the requestor or anyone who is a project member.
     * **4.6. Status : In Progress**:Indicates that the issue has assigned to someone and still being worked on.
     * **4.7. Status : On Hold**: Indicates that the issue has been assigned to someone but there is still another issue that needs to be resolved first.
     * **4.8. Status : Review Needed**:The issue has a PR attached to it which needs to be reviewed.Should receive review by others in the project, and at least one member or comitter. 
     * **4.9. Status : Revision Needed** :  Submitter of PR needs to revise the PR related to the issue.
   
* ### 5.Type Labels:
     * **5.1. Type : Bug**: Indicates that the issue is about an inconsistency or issue that will cause a problem for users or implementors.
     * **5.2. Type : Enhancement**: Indicates that the issue will probably ask for further additions and changes.
     * **5.3. Type : Good First Issue**:Issues that new contributers can easily work on.
     * **5.4. Type : Help Wanted**:Indicates that a maintainer wants help on the issue or pull request.
     * **5.5. Type : Maintenance**:Updating phrasing or wording to make things clearer or removing ambiguity, without changing the functionality.
     * **5.5. Type : Question** :  Indicates that an issue or pull request needs more information.
     * **5.5. Type : Wiki** :  Indicates that an issue is about wiki documentation.
     * **5.6. Type : Meta** :  This issue is not directly related to the system, but to the tools related to building the system
     * **5.7. Type : Test** :  Indicates that an issue or PR tests for functionalities






