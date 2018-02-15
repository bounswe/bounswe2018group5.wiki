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