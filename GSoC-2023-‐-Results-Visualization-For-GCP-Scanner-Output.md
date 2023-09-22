# Results Visualization For GCP Scanner Output

<div align='center' display='flex'>
<img src="https://upload.wikimedia.org/wikipedia/commons/0/08/GSoC_logo.svg">
<img src="https://raw.githubusercontent.com/google/gcp_scanner/main/misc/gcp_scanner_logo.png">
</div>

## Project Information

- **Name** - Yahia ([@yahia3200](https://github.com/yahia3200))
- **Organisation** - [GCP Scanner](https://summerofcode.withgoogle.com/programs/2023/organizations/gcp-scanner)
- **Mentors** - Carl Svensson ([@ZetaTwo](https://github.com/ZetaTwo)) Maksim Shudrak ([@mshudrak](https://github.com/mshudrak))
- **Project** - Results Visualization For GCP Scanner Output
- **Proposal** - [link to proposal](https://summerofcode.withgoogle.com/programs/2023/projects/yNwMCgJJ)

## Introduction

This project aims to implement a web single-page application to visualize the output of the GCP scanner tool. The app should help the users visualize the GCP scanner results in a user-friendly way while also providing the ability to filter and search the results based on their needs. The app should also integrate easily with the GCP scanner package and add little to no new dependencies.

## My Contribution

My contributions can be summarized as follows:

1. Design UI for the visualization tool.
2. Parse the output of the GCP scanner with typescript.
3. Implement the visualization tool UI using React.
4. Integrate the visualization tool with the GCP scanner package.

## Final Output

You can find the final output of the visualization tool through the following link:

- [Visualization Tool Technical Documentation](https://github.com/google/gcp_scanner/blob/main/visualization_tool/docs/DOC.md)
- [Visualization Tool Usage Guide](https://github.com/google/gcp_scanner/blob/main/visualization_tool/docs/USAGE.md)

## PR List

| PR                                                               | Description                                               |
| -----------------------------------------------------------------| --------------------------------------------------------- |
| [`#187`](https://github.com/google/gcp_scanner/pull/187)         | Hello World from GCP Scanner Visualizer                   |
| [`#197`](https://github.com/google/gcp_scanner/pull/197)         | feat: Add Layout for Resources Page                       |
| [`#236`](https://github.com/google/gcp_scanner/pull/236)         | Adding initial Typescript types for resources             |
| [`#244`](https://github.com/google/gcp_scanner/pull/244)         | feat: adding and removing output files to viz tool        |
| [`#251`](https://github.com/google/gcp_scanner/pull/251)         | fix: use MANIFEST.in for controlling files in the distribution |
| [`#252`](https://github.com/google/gcp_scanner/pull/252)         | feat: Add search through resources functionality               |
| [`#262`](https://github.com/google/gcp_scanner/pull/262)         | feat: Extend parser to parse most of resources                 |
| [`#263`](https://github.com/google/gcp_scanner/pull/263)         | feat: add sort and search functionalities                      |
| [`#264`](https://github.com/google/gcp_scanner/pull/264)         | feat: Add Details Drawer to Resources Cards                    |
| [`#270`](https://github.com/google/gcp_scanner/pull/270)         | feat: Add Parsing and Visualizing IAM Policy Roles             |
| [`#274`](https://github.com/google/gcp_scanner/pull/274)         | feat: Add Searching in IAM roles using email                         |
| [`#275`](https://github.com/google/gcp_scanner/pull/275)         | feat: Filter resources and IAM roles using projects            |
| [`#280`](https://github.com/google/gcp_scanner/pull/280)         | chore: Replace flask with http.server python module for serving visualization tool |
| [`#281`](https://github.com/google/gcp_scanner/pull/281)         | docs: Add visualization tool usage in readme                         |
| [`#282`](https://github.com/google/gcp_scanner/pull/282)         | feat: Add results visualization tool for GCP scanner        |
| [`#285`](https://github.com/google/gcp_scanner/pull/285)         | fix: Handle new output file format                 |
| [`#286`](https://github.com/google/gcp_scanner/pull/286)         | docs: Adding documentation for visualization tool       |
| [`#288`](https://github.com/google/gcp_scanner/pull/288)         |feat: Easier flow for uploading files to the visualizer       |
| [`#289`](https://github.com/google/gcp_scanner/pull/289)         | feat: Edits to the resource's and role's UI |

## Future Work

Here are some ideas for future work on the visualization tool:

- Add more resources to the visualization tool.
- Add more filters and search options.
- Add a testing framework for the visualization tool.