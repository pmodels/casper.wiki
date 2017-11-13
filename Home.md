<p style="margin-bottom:1px"><strong><span style="color: #4d7508;font-size: 13pt">About Casper</span></strong></p>
<div style="padding-top:5px;border-top:3px solid #4d7508">
<p>Although one-sided communication semantics can asynchronously handle communication progress, the MPI standard does not guarantee it to be truly asynchronous. In most network interfaces, complex one-sided communication operations such as noncontiguous accumulate are not natively supported. MPI implementations still require the target process to make MPI calls in order to ensure completion of such operations.
</p>
<p>Casper is a process-based asynchronous progress model for MPI RMA communication on multicore and many-core architectures. The central idea of Casper is to keep aside a small, user-specified number of cores on a multicore or many-core environment as “ghost processes,” which are dedicated to help asynchronous progress for user processes through appropriate memory mapping from those user processes.
</p>
<p>More information of Casper can be found at the project homepage: <a href="http://www.mcs.anl.gov/project/casper" target="_blank"><strong>http://www.mcs.anl.gov/project/casper</strong></a>
</p>
</div>

<p style="margin-bottom:1px"><strong><span style="color: #4d7508;font-size: 13pt">Test Status</span></strong></p>
<div style="padding-top:5px;border-top:3px solid #4d7508">
<a href="https://travis-ci.org/pmodels/casper" target="_blank">Travis Build</a> with [MPICH v3.3a2 | OpenMPI v3.0, OSX | Ubuntu] 
<a href="https://travis-ci.org/pmodels/casper" target="_blank"><img src="https://travis-ci.org/pmodels/casper.svg?branch=master" alt="Travis Build Status"></a>

<a href="https://jenkins.mpich.org/view/casper/" target="_blank">Jenkins Build</a> with [MPICH v3.2.1, Casper test suite |  ARMCI-MPI test suite | MPICH test suite] 
</div>

<p style="margin-bottom:1px"><strong><span style="color: #4d7508;font-size: 13pt">Support and Bug Reporting</span></strong></p>
<div style="padding-top:5px;border-top:3px solid #4d7508">
If you have problems that need any assistance about the Casper installation and usage, or you have found a bug in Casper, please contact <a href="mailto:casper-users@lists.mpich.org"><strong>casper-users@lists.mpich.org</strong></a> mailing list. In order to avoid spam, we request you to <a href="https://lists.mpich.org/mailman/listinfo/casper-users" target="_blank"><strong>subscribe</strong></a> to this list before sending an email.
</div>