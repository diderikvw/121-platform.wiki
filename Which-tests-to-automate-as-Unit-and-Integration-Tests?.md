This page lists some considerations when deciding which Unit Test and Integration Tests to create for automatically testing newly added or updated functionality. These considerations focus on the 121 Service.

1. Deciding which automated tests to create is more of an art than a science. Hence, these considerations should not be see as hard rules.

1. Write automated tests that are valuable. In that: the value of an automated test should outweigh the costs of writing and maintaining them.

    1. The idea is that automated tests will catch defects early, as to lower the costs of reporting, finding and fixing these defects, and to mitigate the negative consequences a late defect can have in production.

    1. The costs of writing and maintaining an automated test should be lower than the risk of not having this automated test. The risk being: the chance of defects going undetected times the impact of these defects.

    1. We are not going to take the effort into calculating monetary numbers with the value and costs, as that effort will be too high. Another reason why this is more an art than a science.