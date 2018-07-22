
***
  
# Welcome to IDiff Project

During the software life cycle, artifacts change in response to both corrective and evolutive demands. These changes frequently entail source-code refactorings. Refactoring focuses on improving the software quality attributes (i.e., non-functional requirements) without changing its behavior (i.e., functional requirements). However, conventional diff algorithms do not precisely capture such type of change due to missing or inefficient detection of moving blocks of code within and among files. This work introduces an approach designed to support understanding how two software versions differ, even if refactoring-related changes were performed. It analyzes different granularities in order to precisely detect block moves without requiring expressive computational power. The experimental results show that IDIFF provides precise results for any granularity (i.e., line, word, and character) and good recall when the line granularity is used. 

## Motivation
Refactorings are a usual practice during software development At the physical level, refactorings imply file renames and moves and code snippets moves across files However, current generic diff tools detect lines additions and deletions within files

## Our Goal
Conceive a generic diff algorithm that precisely identify refactoring-related changes

### Main Contributions
IDiff provides results with higher precision if compared to a generic Diff tool, without drastic reduction of recall IDiff employs efficient algorithms for detecting the optimal content-based similarity amongst files Different visualizations(pairwise and multiple) and according to different perspectives(similarities and differences). The use of iterative granularity reduction to conciliate precision and efficiency

***

