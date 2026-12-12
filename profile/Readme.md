# Open Cluster Scheduler

We are pleased to announce that we will continue the development of the Univa Open Core Grid Engine, which in
turn is based on the open source Sun Grid Engine originally published by Sun Microsystems. Renamed
"Open Cluster Scheduler", this project will remain open source under the SISSL v2 licence, with the source code
available here. The new features will be released under the Apache Licence v2.0.

In addition to maintaining the open source version, we will introduce advanced features under the name "Gridware Cluster Scheduler".
This iteration will be offered with commercial support and consulting services from HPC-Gridware GmbH. Pre-built binaries for
both the free Open Cluster Scheduler and the fully supported Gridware Cluster Scheduler can be downloaded
[here](https://hpc-gridware.com/download-main/).

For a quick single-node test or development setup on a fresh VM / container consider to run:

```bash
curl -s https://raw.githubusercontent.com/hpc-gridware/quickinstall/refs/heads/main/ocs.sh | OCS_VERSION=9.1.5 sh  
```

## Code Repository

Our main code repository for the Open Cluster Scheduler and the corresponding test environment are hosted
on GitHub and can be accessed here:

- [Open Cluster Scheduler Code](https://github.com/hpc-gridware/clusterscheduler)
- [Open Cluster Scheduler Testsuite](https://github.com/hpc-gridware/testsuite)

Additional repositories are:

- [Gridware slurm-shim for running SLURM commands on OCS/GCS](https://github.com/hpc-gridware/slurm-shim)
- [Go API wrapper](https://github.com/hpc-gridware/go-clusterscheduler)
- [Java DRMAA](https://github.com/hpc-gridware/drmaa-java)
- [Quick install for testing in VMs and containers](https://github.com/hpc-gridware/quickinstall)
- [Go JSV - Job Submission Verifier](https://github.com/dgruber/jsv)
- [Go DRMAA](https://github.com/dgruber/drmaa)

## Choosing the Code Base

After careful consideration, we have selected the Univa code base as our foundation. Despite the availability of
alternatives like Open Grid Scheduler and Some/Son of Grid Engine, the Univa version aligns best with our goal of
making significant codebase improvements. Our inaugural release — version 9.0.0 — will mark a modernization effort,
aligned with the ongoing growth in HPC and AI workloads which demand faster, more flexible computing clusters.

Technological advancements in CPU and GPU design necessitate advanced decision-making algorithms for schedulers.
We aim to tackle these challenges, ensuring the Cluster Scheduler codebase can effectively support modern
multi-core CPUs, GPUs, NPUs, and FPGAs.

## Join the Conversations

We would be delighted if you would join us in this exciting project! Please let us know if you have any questions
or suggestions, or if you are interested in participating in this project. Click here for the latest discussions.

- [Discussions](https://github.com/hpc-gridware/clusterscheduler/discussions)
  
## Explore Our Enhanced Offerings

If you're ready to explore the Gridware Cluster Scheduler, which comes with enhanced features and rigorously tested
releases across a broad spectrum of platforms, then get in touch! We also offer comprehensive long-term support and
tailored upgrade strategies. We look forward to hearing from you!

- sales@hpc-gridware.com
- [HPC-Gridware](https://hpc-gridware.com/)

## Other Documents

- [Build Instructions](https://github.com/hpc-gridware/clusterscheduler/blob/master/doc/markdown/manual/development-guide/01_prepare_dev_env.md)
- [Installation Guide](https://github.com/hpc-gridware/clusterscheduler/blob/master/doc/markdown/manual/installation-guide/01_planning_the_installation.md)
- [Awesome Cluster Scheduler](https://github.com/hpc-gridware/awesome-clusterscheduler) - A curated list of links to integrated software packages.

## Cluster Scheduler Related Blog-Posts of HPC-Gridware

- [Open Cluster Scheduler and Gridware Cluster Scheduler 9.1.8: Live Cluster State in Qontrol, TLS with OpenSSL 4, and Memory Limits That Mean What They Say](https://hpc-gridware.com/open-cluster-scheduler-and-gridware-cluster-scheduler-9-1-8-live-cluster-state-in-qontrol-tls-with-openssl-4-and-memory-limits-that-mean-what-they-say/)
- [Test-Time Compute Orchestration: Applying Business Policies to AI Agents](https://hpc-gridware.com/test-time-compute-orchestration-applying-business-policies-to-ai-agents/)
- [Open Cluster Scheduler and Gridware Cluster Scheduler 9.1.7: Slurm Compatibility Out of the Box, Hosts That Join on Their Own, and Configuration Snapshots in Qontrol](https://hpc-gridware.com/open-cluster-scheduler-and-gridware-cluster-scheduler-9-1-7-slurm-compatibility-out-of-the-box-hosts-that-join-on-their-own-and-configuration-snapshots-in-qontrol/)
- [Gridware Cluster Scheduler 9.1.6: Smarter GPU Selection, Enterprise Login for Qontrol, and a Quickstart for Agents](https://hpc-gridware.com/gridware-cluster-scheduler-9-1-6-smarter-gpu-selection-enterprise-login-for-qontrol-and-a-quickstart-for-agents/)
- [Open Cluster Scheduler and Gridware Cluster Scheduler 9.1.5: Device Isolation for Accelerators, Multi-Cluster Qontrol, and Scalable Per-Job Telemetry](https://hpc-gridware.com/open-cluster-scheduler-and-gridware-cluster-scheduler-9-1-5-device-isolation-for-accelerators-multi-cluster-qontrol-and-scalable-per-job-telemetry/)
- [Open Cluster Scheduler and Gridware Cluster Scheduler 9.1.3: PostgreSQL Spooling, a Smoother Qontrol, and Sharper Reliability](https://hpc-gridware.com/open-cluster-scheduler-and-gridware-cluster-scheduler-9-1-3-postgresql-spooling-a-smoother-qontrol-and-sharper-reliability/)
- [Bringing Posit Workbench to Gridware Cluster Scheduler](https://hpc-gridware.com/bringing-posit-workbench-to-gridware-cluster-scheduler/)
- [Gridware Cluster Scheduler 9.1.1 Released](https://hpc-gridware.com/gridware-cluster-scheduler-9-1-1-released/)
- [HPC Gridware Releases Gridware Cluster Scheduler 9.1.0 and Open Cluster Scheduler 9.1.0](https://hpc-gridware.com/hpc-gridware-releases-gridware-cluster-scheduler-9-1-0-and-open-cluster-scheduler-9-1-0/)
- [Don’t Panic! Running Containers in Gridware and Open Cluster Scheduler](https://hpc-gridware.com/dont-panic-running-containers-in-gridware-and-open-cluster-scheduler/)
- [Professional Workload Management for NVIDIA DGX SPARK: Desktop and Edge to Datacenter Scalability](https://hpc-gridware.com/professional-workload-management-for-nvidia-dgx-spark-desktop-and-edge-to-datacenter-scalability/)
- [Gridware Cluster Scheduler 9.0.9: Smarter License Management and Enhanced Debugging](https://hpc-gridware.com/gridware-cluster-scheduler-9-0-9/)
- [Introducing Qontrol: Modern Web UI for Gridware Cluster Scheduler](https://hpc-gridware.com/introducing-qontrol-modern-web-ui-for-gridware-cluster-scheduler/)
- [Maximize Your Software License Investment with Gridware Cluster Scheduler](https://hpc-gridware.com/maximize-your-software-license-investment-with-gridware-cluster-scheduler/)
- [Understanding Multi-Node Jobs in Gridware Cluster Scheduler and Open Cluster Scheduler](https://hpc-gridware.com/understanding-multi-node-jobs-in-gridware-cluster-scheduler-and-open-cluster-scheduler/)
- [Leveraging Systemd Integration with Gridware Cluster Scheduler](https://hpc-gridware.com/leveraging-systemd-integration-with-gridware-cluster-scheduler/)
- [Understanding Job Priority Configuration in Gridware Cluster Scheduler](https://hpc-gridware.com/understanding-job-priority-configuration-in-gridware-cluster-scheduler/)
- [Unleashing the Full Power of NVIDIA GPUs with Gridware Cluster Scheduler: Transforming HPC and AI Workflows](https://hpc-gridware.com/unleashing-the-full-power-of-nvidia-gpus-with-gridware-cluster-scheduler-transforming-hpc-and-ai-workflows/)
- [Announcing Gridware Cluster Scheduler 9.0.0 Release](https://hpc-gridware.com/announcing-gridware-cluster-scheduler-9-0-0-release/)
- [Announcing Open Cluster Scheduler 9.0.0 Release](https://hpc-gridware.com/announcing-open-cluster-scheduler-9-0-0-release/)
- [Running Nextflow Pipelines on Gridware Cluster Scheduler: An RNA Sequencing Example using Apptainer](https://hpc-gridware.com/running-nextflow-pipelines-on-gridware-cluster-scheduler-an-rna-sequencing-example-using-apptainer/)
- [Efficiently Managing GPUs with Open Cluster Scheduler’s RSMAP Resource Type](https://hpc-gridware.com/efficiently-managing-gpus-with-open-cluster-schedulers-rsmap-resource-type/)
- [Open Cluster Scheduler: The Future of Open Source Workload Management](https://hpc-gridware.com/announcing-open-cluster-scheduler-next-generation-open-source-workload-management/)
- [Preparations for the first version of Cluster Scheduler](https://hpc-gridware.com/preparations-for-the-first-version-of-cluster-scheduler/)
- [One product, three people and a handful of companies](https://hpc-gridware.com/one-product-three-people-and-a-handful-of-companies/)

## License

The original files contributed by Sun Microsystems are licensed under

- [Sun Industry Standards Source License v1.2](https://github.com/hpc-gridware/clusterscheduler/blob/master/License_SISSL_v1-2.txt)

Newer contributions from HPC-Gridware GmbH (and others like Univa Inc. or individual contributors) are licensed under

- [Apache License v2.0](https://github.com/hpc-gridware/clusterscheduler/blob/master/License_APACHE_v2-0.txt)

Distribution packages might contain support for 3rd-party tools and libraries. License Information for corresponding
components is available under

- [3rd Party License Information](https://github.com/hpc-gridware/clusterscheduler/blob/master/source/dist/3rd_party/3rd_party_licscopyrights.md)

There is NO WARRANTY, to the extent permitted by law.
