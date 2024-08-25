# GSoC Project Wrap-up
## During my GSoC project, I focused on three major milestones: generating new content, adding a new editor for Matplotlib, numpy, scypy, pandas and developing a new editor for LTK that supports running LTK library.

1. Generating New Content: I successfully created and integrated new educational content, enhancing the overall learning experience for users.
2. Adding a New Editor for NumPy, Pandas, Matplotlib, and SciPy: I implemented a new editor specifically designed for NumPy, Pandas, Matplotlib, and SciPy, allowing users to perform advanced data analysis and visualization seamlessly within the platform.
3. Developing an LTK Editor: I introduced a new editor that can run the LTK library, enabling users to interact with and explore LTK/UI concepts in an interactive environment.

I successfully completed most of the proposed tasks, and I plan to continue working on additional implementations beyond the GSoC period to further refine and expand the project.

### What Was Done and What Can Be Done Later

**What Was Done:**

- **Generating New Content:** I successfully created and integrated a variety of new educational materials to enhance the learning experience.
  
- **Adding a New Editor for NumPy, Pandas, Matplotlib, and SciPy:** During the midterm evaluation, the initial editor that was implemented in collaboration with the other collaborator was slower than expected, which impacted the user experience. To address this, I developed a new, faster, and more dynamic editor that loads only once, improving performance and efficiency. This new approach not only enhanced the speed but also provided a smoother and more responsive interface for users.

- **Developing an LTK Editor:** I introduced an editor capable of running LTK library, offering an interactive environment for exploring LTK concepts.

**What Can Be Done Later:**

- **Incorporating the Editor as a Built-In Component:** Moving forward, I plan to make the newly developed editor an inbuilt component within Runestone's framework. This will ensure seamless integration and allow users to take full advantage of its enhanced capabilities without additional setup. This work will continue after the GSoC period to further refine and solidify the editor's role within the platform.> 
***

## PRs I Made

| PR Name                                   | PR Link                                               | PR Status |
|-------------------------------------------|-------------------------------------------------------|-----------|
| Fixed MVC                               | https://github.com/PyAr/PyZombis/pull/302             | Open      |
| Fixed Docker Compatibility              | https://github.com/PyAr/PyZombis/pull/300             | Merged    |
| Fixed macOS Compatibility               | https://github.com/PyAr/PyZombis/pull/318             | Merged    |
| Added Polls to Chapter                  | https://github.com/PyAr/PyZombis/pull/315             | Merged    |
| Fixed Reddit API                        | https://github.com/PyAr/PyZombis/pull/320             | Merged    |
| Refactored UI Chapter                   | https://github.com/PyAr/PyZombis/pull/329             | Open      |
| Open PoC for Editor                     | https://github.com/PyAr/PyZombis/pull/362             | Open      |
| Data Manipulation Lessons               | https://github.com/PyAr/PyZombis/pull/365             | Open      |
| LTK Editor Standalone Editor            | https://github.com/PyAr/PyZombis/pull/368             | Open      |

## PRs in Runestone Repo

| PR Name                                | PR Link                                               | PR Status |
|----------------------------------------|-------------------------------------------------------|-----------|
| Add SymPy, Text Area, and Plot Area   | https://github.com/PyAr/RunestoneComponents/pull/4    | Merged    |

## PRs in Runestone Repo

| PR Name                                | PR Link                                               | PR Status |
|----------------------------------------|-------------------------------------------------------|-----------|
| Add SymPy, Text Area, and Plot Area   | https://github.com/PyAr/RunestoneComponents/pull/4    | Merged    |


## Works Links

| Description                            | Link                                                   |
|----------------------------------------|--------------------------------------------------------|
| New and Improved PyScript LTK Editor   | https://dev.python.org.ar/PyZombis/371/lectures/TWP67/TWP67_1_en.html |


## Additional Contributions

To see more of my contributions before GSoC, including proof of concepts and issues raised, please look at this [link](https://summerofcode.withgoogle.com/media/user/071dd2bc59d5/proposal/gAAAAABmywgmJsW4WPuDIKRtEgXXk5-QAZmryA5MncsH9r_Fa_pOf0fpx6qcRHHD8SxTA8h1zhHLGr31OvEy68f8D-DBGoAdgzHZW-q4MGBs82KVVro1o5c=.pdf).



## Post-GSoC Plans
The current improved editor could not be integrated into ActiveCode as initially planned due to some last-minute enhancements. I intend to continue working on this and aim to integrate it into the Runestone repository. Once this is accomplished, we can transition to using the new editor for lessons to leverage its improved functionality.