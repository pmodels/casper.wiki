<p style="margin-bottom:1px"><strong><span style="color: #4d7508;font-size: 13pt">Getting Started</span></strong></p>
<div style="padding-top:5px;border-top:3px solid #4d7508">
<ol>
<li><strong>Installation</strong>
<pre style="border:1px solid gray;padding:5 5 5 5px">
./configure --prefix="your installation dir" CC="your mpicc"
make
make install
</pre>
</li>

<li><strong>Link with MPI Program</strong>
[Example]
<pre style="border:1px solid gray;padding:5 5 5 5px">
mpicc -o test test.c -lcasper
</pre>

<p style="margin-bottom:1px">Or you can set LD_PRELOAD to dynamically load Casper in front of MPI.</p>
<pre style="border:1px solid gray;padding:5 5 5 5px">
mpicc -o test test.c
export LD_PRELOAD="Your Casper installation dir"/lib/libcasper.so
</pre>
</li>

<li><strong>Execution</strong>
<p>You can set the number of ghost processes per node through the environment variable CSP_NG, it is set to 1 by default.</p>
<p style="margin-bottom:1px">[Example 1]
Running on 2 node, 2 ghost processes and 6 user processes on eacn node.</p>
<pre style="border:1px solid gray;padding:5 5 5 5px">
export CSP_NG=2
mpiexec -np 16 -ppn 8 ./test
</pre>

<p style="margin-bottom:1px">[Example 2]
Running on 4 node, 4 ghost processes and 20 user processes on eacn node.</p>
<pre style="border:1px solid gray;padding:5 5 5 5px">
export CSP_NG=4
mpiexec -np 96 -ppn 24 ./test
</pre>
</li>
</ol>
</div>
&nbsp;