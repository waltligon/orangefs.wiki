OrangeFS system initialization - PVFS\_sys\_initialize()

The initialization process establishes many data structures that are
used to manage requests.

The life of a VFS request is managed through process\_vfs\_requests().

This function executes AFTER the OrangeFS system has been initialized.
The first step is to create a set of "device unexpected" requests. Then,
we run an infinite loop through the processing steps until we are
signalled to stop or an error has occurred. 64 device unexpected
requests are created and initialized, which then lie in wait until a
request from the kernel VFS is initiated.

Setup of a device unexpected request, i.e., dev-unexp system op for a
vfs-request:

vfs\_request is allocated, zeroed, and stored in
s\_vfs\_request\_array\[\] vfs\_request-\>is-dev\_unexp = 1.

PINT\_sys\_dev\_unexp(\&vfs\_request-\>info BECOMES struct
PINT\_dev\_unexp\_info \*info ,\&vfs\_request-\>jstat BECOMES
job\_status\_s \*jstat ,\&vfs\_request-\>op\_id BECOMES
PVFS\_sys\_op\_id \*op\_id ,vfs\_request) BECOMES void \*user\_ptr

smcb is allocated for PVFS\_DEV\_UNEXPECTED system operation. A frame is
allocated and pushed onto the frame stack for this smcb. The frame holds
a PINT\_client\_sm structure NOTE: frames are kept in a stack structure.
We usually refer to a frame as sm\_p, the pointer to the
PINT\_client\_sm. You access this structure through
PINT\_sm\_frame(smcb,PINT\_FRAME\_CURRENT), which gives you the
top-of-stack frame for the smcb;

smcb-\>op == PVFS\_DEV\_UNEXPECTED smcb-\>context ==
pint\_client\_sm\_context

sm\_p-\>u.sysdev\_unexp.info == \&vfs\_request-\>info

Description of how a state machine is executed through the state machine
processor:

smcb is posted to the State Machine system using
PINT\_client\_state\_machine\_post()
PINT\_client\_state\_machine\_post(smcb BECOMES PINT\_smcb \*smcb
,op\_id BECOMES PVFS\_sys\_op\_id \*op\_id ,user\_ptr) BECOMES void
\*user\_ptr \<== vfs\_request

sm\_p-\>hints == smcb-\>op \<== PVFS\_DEV\_UNEXPECTED sm\_p-\>user\_ptr
== user\_ptr \<== vfs\_request

Start the pvfs2\_sysdev\_unexp\_sm: PINT\_state\_machine\_start(smcb
,\&js) == local jobs\_stats\_s variable where return values get stored.
this value is set by the running state machine.

This function executes the first state (which is really a function) of a
state machine. if the function returns COMPLETE or TERMINATE, then
PINT\_state\_machine\_continue() runs and smcb-\>op\_terminate is set to
1 if TERMINATE. If the function returns DEFERRED, then smcb-\>immediate
== 0 and the start function terminates. NOTE: a state machine is
DEFERRED when a job is called, assumption being that the job will take
some time to complete, such as an I/O, network call, or both. COMPLETE
implies that the state machine function completed and the next state
machine function can be called. TERMINATE indicates that the state
machine is done.

PINT\_state\_machine\_continue(smcb, \&js) This function calls
PINT\_state\_machine\_next(smcb,\&js) to execute the next state in
pvfs2\_sysdev\_unexp\_sm. PINT\_state\_machine\_next() continues to
execute the subsequent states until a deferment is reached or the
machine terminates. If TERMINATE, then call
PINT\_state\_machine\_terminate(smcb,\&js) This function calls
smcb-\>terminate\_fn(smcb,\&js), where terminate\_fn ==
client\_state\_machine\_terminate.

THE FOLLOWING STEP IS VERY IMPORTANT TO UNDERSTAND\!
client\_state\_machine\_terminate() adds the smcb to
s\_completion\_list\[\] and sets the smcb-\>op\_completed to 1.

RETURN SM\_ACTION\_TERMINATE or SM\_ACTION\_DEFERRED

If SM\_ACTION\_DEFERRED, smcb-\>immediate = 0 and RETURN
SM\_ACTION\_DEFERRED. If SM\_ACTION\_TERMINATE, RETURN
SM\_ACTION\_TERMINATE

If smcb completed, i.e., smcb-\>op\_terminate = 1 and
SM\_ACTION\_TERMINATE then

  - op\_id = -1 smcb resources are released If SM\_ACTION\_DEFERRED then
    sm\_p-\>sys\_op\_id is generated.
  - op\_id == sm\_p-\>sys\_op\_id

RETURN js.error\_code \<== js.error\_code is set in the state machine
and passed up the state machine stack.

Description of PVFS\_DEV\_UNEXPECTED machine:

The first state executes job\_dev\_unexp(), which results in putting
this smcb on the dev\_unexp\_queue. Remember, this smcb has a frame.
This frame contains a PINT\_client\_sm structure. The PINT\_client\_sm
structure has a user\_ptr, and this user\_ptr identifies the EMPTY
vfs\_request structure.

job\_dev\_unexp(sm\_p-\>u.sysdev\_unexp.info BECOMES \*dev\_unexp\_d
,void \* smcb BECOMES \*user\_ptr ,0 BECOMES status\_user\_tag ,js\_p
BECOMES \*out\_status\_p ,\&tmpid BECOMES \*id (job id)
,JOB\_NO\_IMMED\_COMPLETE BECOMES emum flags ,pint\_client\_sm\_context
BECOMES context\_id

create a job descriptor(jd) and generate a job id(jd-\>job\_id)

set jd-\>type = JOB\_DEV\_UNEXP jd-\>job\_user\_ptr = user\_ptr \<==
smcb jd-\>u.dev\_unexp.info = dev\_unexp\_d \<== \&vfs\_request-\>info
jd-\>context\_id = pint\_client\_sm\_context jd-\>status\_user\_tag =
status\_user\_tag = 0

set \*id (output) to jd-\>job\_id add jd to dev\_unexp\_queue increment
dev\_unexp\_pending\_count

PINT\_thread\_mgr\_dev\_unexp\_handle(dev\_thread\_mgr\_unexp\_handler)
set global variable dev\_unexp\_fn = dev\_thread\_mgr\_unexp\_handler
increment dev\_unexp\_count RETURN SM\_ACTION\_DEFERRED

So, this "empty" vfs-request is now in the dev\_unexp\_queue. The
DEFERRED keeps the request in the queue until it is needed. Once it is
used, then this smcb is terminated (discussed later).

After the 64 device unexpected requests are created, then the next steps
are to check for requests from the kernel and completed requests from
the state machine processor.

PVFS\_sys\_testany(op\_id\_array BECOMES \*op\_id\_array ,\&op\_count
BECOMES \*op\_count ,vfs\_request\_array BECOMES **user\_ptr\_array
,error\_code\_array BECOMES \*error\_code\_array
,PVFS2\_CLIENT\_DEFAULT\_TEST\_TIMEOUT\_MS (default is 10)) BECOMES
timeout\_ms**

PVFS\_sys\_testany() calls PINT\_client\_state\_machine\_testany().

PINT\_client\_state\_machine\_testany(op\_id\_array BECOMES
\*op\_id\_array ,op\_count BECOMES \*op\_count ,user\_ptr\_array BECOMES
**user\_ptr\_array ,error\_code\_array BECOMES \*error\_code\_array
,timeout\_ms) BECOMES timeout\_ms job\_count = 256 limit = \*op\_count =
64**

First, check for completed state machines: ret =
completion\_list\_retrieve\_any\_completed(op\_id\_array BECOMES
\*op\_id\_array ,user\_ptr\_array BECOMES **user\_ptr\_array
,error\_code\_array BECOMES \*error\_code\_array ,limit BECOMES limit
,op\_count) BECOMES \*out\_count**

Look in s\_completion\_list\[\] for any terminated state machines.
Remember, the terminate step of the state machine causes the smcb to be
put on the s\_completion\_list\[\].

For each terminated smcb op\_id\_array\[\] = sm\_p-\>sys\_op\_id
error\_code\_array\[\] = sm\_p-\>error\_code user\_ptr\_array\[\] =
sm\_p-\>user\_ptr (remember, this is the vfs\_request structure)
s\_completion\_list\[\]= NULL Clean up smcb

If we have more than 64 terminated state machines(unlikely), then the
first 64 get processed in the above for-each statement. Any additional
terminated state machines, go into a temporary list, which is then
transformed into s\_completion\_list\[\], with
s\_completion\_list\_index holding the new number of terminated state
machines.

if completion\_list\_retrieve\_any\_completed() returns any
vfs-requests, i.e., terminated state machines, then we immediately
return to process\_vfs\_requests() to setup the response to the
vfs-request and pass it on to the kernel.

if completion\_list\_retrieve\_any\_completed() does NOT find any
terminated state machines, then we remain in
PINT\_client\_state\_machine\_testany() to see if we need to push along
any state machines that were DEFERRED and may now have a completed job
via job\_testcontext().

ret = job\_testcontext(job\_id\_array BECOMES \*out\_id\_array\_p
,\&job\_count BECOMES \*inout\_count\_p ,smcb\_p\_array BECOMES
**returned\_user\_ptr\_array ,job\_status\_array BECOMES
\*out\_status\_array\_p ,timeout\_ms BECOMES timeout\_ms
,pint\_client\_sm\_context) BECOMES context\_id**

job\_testcontext() first checks the request scheduler via
do\_one\_test\_cycle\_req\_sched().

do\_one\_test\_cycle\_req\_sched() checks up to 5 scheduled requests.
NOTE: in the client-core, we don't use the request scheduler in the same
manner as we do on the server. The request scheduler is used for
queueing incoming requests in the ready\_queue, so we can have many
readers and one writer on a specific handle, which only affects the
server side. The request scheduler also handles TIMED jobs, which
populate the timer\_queue and are useful on the server as well as the
client. For example, on the client-side, when we have a BMI failure and
need to retry a msgpair, we delay the retry for a small amount of time.
To accomplish this, we call job\_req\_sched\_post\_timer(), which puts a
job in the system that will complete after that small amount of time, in
which case, the msgpairarray state machine will THEN send its retry
msgpair.

count = 5 \<== ceiling for the number of requests to process.
PINT\_req\_sched\_testworld(\&count BECOMES \*inout\_count\_p ,id\_array
BECOMES \*out\_id\_array ,user\_ptr\_array BECOMES
**returned\_user\_ptr\_array ,error\_code\_array) BECOMES
\*out\_status\_array Check timer\_queue first. For expired requests
remove request from timer\_queue out\_id\_array\[\] = timer-queue-\>id
returned\_user\_ptr\_array\[\] = timer-queue-\>user\_ptr
out\_status\_array\[\] = 0**

If 5 timer-queue requests were found, then we immediately return to
do\_one\_test\_cycle\_req\_sched(). If less than 5 were found, then we
check the ready\_queue and then we return. Remember, the ready\_queue
will always be empty on the client.

for items in the ready\_queue delete item from the ready\_queue
out\_id\_array\[\] = ready\_queue-\>id returned\_user\_ptr\_array\[\] =
ready\_queue-\>user\_ptr out\_status\_array\[\] = 0

Now, take each completed request and add to the job-desc completion
array. For each completed scheduled request(from the timer or ready
queue) job\_desc = user\_ptr\_array\[\]
job\_desc-\>u.req\_sched.error\_code = error\_code\_array\[\]
job\_desc-\>completed\_flag = 1

add job\_desc to completion\_queue\_array\[job\_desc-\>context\_id\]

Now, we check the completion\_queue\_array\[\] for jobs in the
"pint\_client\_sm\_context" context\_id. ret =
completion\_query\_context(out\_id\_array\_p BECOMES \*out\_id\_array\_p
,inout\_count\_p BECOMES \*inout\_count\_p ,returned\_user\_ptr\_array
BECOMES **returned\_user\_ptr\_array ,out\_status\_array\_p BECOMES
\*out\_status\_array\_p ,context\_id) BECOMES context\_id
(pint\_client\_sm\_context)**

shownext job-desc in completion\_queue\_array\[context\_id\]

returned\_user\_ptr\_array\[\] = job-desc-\>job\_user\_ptr \<=====
remember, this is the smcb out\_status\_array\_p\[\]-\>status\_user\_tag
= job-desc-\>status\_user\_tag Other out\_status\_array\_p\[\] variables
depends on the job-type: What we need from BMI layer ==\> JOB\_BMI:
out\_status\_array\_p\[\]-\>error\_code = job-desc-\>u.bmi.error\_code
out\_status\_array\_p\[\]-\>actual\_size = job-desc-\>u.bmi.actual\_size
remove job-desc from time-bucket. NOTE: BMI jobs are always timed.

What we need from BMI layer ==\> JOB\_BMI:
out\_status\_array\_p\[\]-\>error\_code = job-desc-\>u.bmi.error\_code
out\_status\_array\_p\[\]-\>actual\_size = job-desc-\>u.bmi.actual\_size
remove job-desc from time-bucket. NOTE: BMI jobs are always timed.

JOB\_BMI\_UNEXP: out\_status\_array\_p\[\]-\>error\_code =
job-desc-\>u.bmi\_unexp.info-\>error\_code
out\_status\_array\_p\[\]-\>actual\_size =
job-desc-\>u.bmi\_unexp.info-\>size

JOB\_FLOW: remove job-desc from time-bucket. NOTE: flows are always
timed. out\_status\_array\_p\[\]-\>error\_code =
job-desc-\>u.flow.flow\_d-\>error\_code
out\_status\_array\_p\[\]-\>actual\_size =
job-desc-\>u.flow.flow\_d-\>total\_transferred

JOB\_REQ\_SCHED: out\_status\_array\_p\[\]-\>error\_code =
job-desc-\>u.req\_sched.error\_code

JOB\_TROVE: out\_status\_array\_p\[\]-\>error\_code =
job-desc-\>u.trove.state out\_status\_array\_p\[\]-\>actual\_size =
job-desc-\>u.trove.out\_size\_p out\_status\_array\_p\[\]-\>vtag =
job-desc-\>u.trove.vtag out\_status\_array\_p\[\]-\>coll\_id =
job-desc-\>u.trove.fsid out\_status\_array\_p\[\]-\>handle =
job-desc-\>u.trove.handle out\_status\_array\_p\[\]-\>position =
job-desc-\>u.trove.position out\_status\_array\_p\[\]-\>count =
job-desc-\>u.trove.count out\_status\_array\_p\[\]-\>type =
job-desc-\>u.trove.type

JOB\_DEV\_UNEXP: out\_status\_array\_p\[\]-\>error\_code = 0
out\_status\_array\_p\[\]-\>actual\_size =
job-desc-\>u.dev\_unexp.info-\>size

JOB\_REQ\_SCHED\_TIMER: out\_status\_array\_p\[\]-\>error\_code =
job-desc-\>u.req\_sched.error\_code

JOB\_NULL: out\_status\_array\_p\[\]-\>error\_code =
job-desc-\>u.null\_info.error\_code

JOB\_PRECREATE\_POOL: out\_status\_array\_p\[\]-\>error\_code =
job-desc-\>u.precreate\_pool.error\_code
out\_status\_array\_p\[\]-\>count = job-desc-\>u.precreate\_pool.count
out\_status\_array\_p\[\]-\>position =
job-desc-\>u.precreate\_pool.pool\_index \<\< 32
out\_status\_array\_p\[\]-\>position |=
job-desc-\>u.precreate\_pool.position

out\_id\_array\_p\[\] = job-desc-\>job-id remove job-desc from
completion\_queue\_array\[context\_id\] cleanup job-desc RETURN(1) if we
found completed jobs. RETURN(0) if not.

Then, we walk the sendq, looking for completed sends or we push things
along. up = \&user\_ptrs\[n\]. test\_sq(sq BECOMES \*sq ,\&outids\[n\]
BECOMES \*outid ,\&errs\[n\] BECOMES \*err ,\&sizes\[n\] BECOMES \*size
,up BECOMES **user\_ptr ,complete = 1 if sq is global\_bmi\_context and
n \< 5 0 otherwise.) BECOMES complete**

sq.state == SQ\_WAITING\_USER\_TEST and complete Then, the send has
completed, so we return the send's information.

  - outid = sq-\>mop-\>op\_id
  - err = 0
  - size = sq-\>buflist.tot\_len
  - user\_ptr = sq-\>mop-\>user\_ptr (holds \&js-\>bmi\_callback\_fn)
    remove sq from sendq sq.state == SQ\_WAITING\_BUFFER Issue a
    ibv\_post\_send set state to SQ\_WAITING\_EAGER\_SEND\_COMPLETION or
    SQ\_WAITING\_RTS\_SEND\_COMPLETION sq.state ==
    SQ\_WAITING\_RTS\_DONE\_BUFFER Issue a ibv\_post\_send set state to
    SQ\_WAITING\_RTS\_DONE\_SEND\_COMPLETION sq.state == SQ\_CANCELLED
    and complete
  - outid = sq-\>mop-\>op\_id
  - err = -PVFS\_ETIMEDOUT
  - user\_ptr = sq-\>mop-\>user\_ptr remove sq from sendq Then, we walk
    the recvq, also looking for completed recvs or push thing along. If
    n is already 5, then all we will be doing is looking to push
    requests along. Otherwise, we will look for completed recvs AND push
    requests along. up = \&user\_ptrs\[n\] test\_rq(rq BECOMES \*rq
    ,\&outids\[n\] BECOMES \*outid ,\&errs\[n\] BECOMES \*err
    ,\&sizes\[n\] BECOMES \*size ,up BECOMES **user\_ptr ,complete)
    BECOMES complete rq-\>state.recv == RQ\_EAGER\_WAITING\_USER\_TEST
    or RQ\_RTS\_WAITING\_USER\_TEST and complete Then, the recv has
    finished and we haven't hit the 5 request limit, so return the
    recv's information.**
  - err = 0
  - size = rq-\>actual\_len
  - outid = rq-\>mop-\>mop\_id
  - user\_ptr = rq-\>mop-\>user\_ptr free(mop) remove recv from recv\_q
    free(recv) decrement connection refcount close connection, if
    necessary

rq-\>state.recv == RQ\_RTS\_WAITING\_CTS\_BUFFER Then, send a CTS via
send\_cts(rq). Set rq-\>state.recv = RQ\_RTS\_WAITING\_RTS\_DONE

|                                         |
| --------------------------------------- |
| RQ\_RTS\_WAITING\_CTS\_SEND\_COMPLETION |
| RQ\_RTS\_WAITING\_USER\_TEST.           |

rq-\>stat.recv == RQ\_CANCELLED and complete. Then, the recv was
cancelled and we haven't hit the 5 request limit, so return the recv's
information.

  - err = -PVFS\_ETIMEDOUT
  - outid = rq-\>mop-\>op\_id
  - user\_ptr = rq-\>mop-\>user\_ptr free(mop) remove recv from recv\_q
    free(rq) decrement connection refcount close\_connection, if
    necessary If there was no activity on the completion queue AND no
    completions on the send or recv queues, then we call
    ib\_block\_for\_activity(), where we poll the nic up to 10ms. If any
    activity is found within those 10ms, then we go through this entire
    process again. Otherwise, we return from BMI\_ib\_testcontext() with
    outcount = the number of completed requests found on the combined
    send and recv queues. We RETURN(a zero value) IFF no requests
    completed and no activity. Otherwise, we RETURN(a non-zero value).
    Upon return to BMI\_testcontext, we return to its calling funtion
    (bmi\_thread\_function) with a ZERO return value.

Back to bmi\_thread\_function(). If any IB requests were completed, then
we call each request's callback function. In the case of BMI recv and
send calls, the callback function is always the same,
bmi\_thread\_mgr\_callback. In the case where BMI recv and send calls
are executed by a FLOW, the callback function varies, a topic for
another day. bmi\_thread\_mgr\_callback(job-desc BECOMES job\_desc
\*tmp\_desc ,size BECOMES actual\_size ,error-code) BECOMES error\_code
tmp\_desc-\>u.bmi.error\_code = error\_code
tmp\_desc-\>u.bmi.actual\_size = actual\_size
tmp\_desc-\>completed\_flag = 1 add tmp\_desc to
completion\_queue\_array\[tmp\_desc-\>context\_id \<==
pint\_sm\_client\_context\] Return(NULL) to calling function,
PINT\_thread\_mgr\_bmi\_push(10). Return back to
do\_one\_work\_cycle\_all(10).

In do\_one\_work\_cycle\_all(), we have now pushed along BMI sends and
recvs and FLOWS, and any completed BMI calls have been put in the
completion\_queue\_array\[pint\_sm\_client\_context\] list. So, now we
check for dev-unexp requests, i.e., requests coming from the kernel VFS:
PINT\_thread\_mgr\_dev\_push(10) sets thread\_mgr-test\_timeout = 10
calls dev\_thread\_function(NULL) dev\_thread\_function(void \*ptr) ret
= PINT\_dev\_test\_unexpected(incount BECOMES incount ,\&outcount
BECOMES \*outcount ,stat\_dev\_unexp\_array BECOMES \*info\_array
,timeout = thread\_mgr\_test\_timeout = 10) BECOMES max\_idle\_time We
loop until we have reached the incount value or the device is empty: If
we have an idle time, then we call poll on the device with the given
idle time value. Otherwise, we do a direct read on the device.

With max\_idle\_time value: we re-execute poll (from a loop) IFF poll
finished with EINTR. Otherwise, we only excute poll once, in which case
the return value tells us if there is a waiting request or the device is
empty. If the device is empty, we don't know this until max\_idle\_time
haspassed.

poll(\&pfd, 1, max\_idle\_time)

If the device is empty, we return to dev\_thread\_function() with
RETURN(0), if no requests found and RETURN(1) if any requests were
found.

If there is a waiting request but the poll returned an error, then try
again. Otherwise, read the request from the device.

Without max\_idle\_time value: Read the request into a buffer. Make some
checks. info\_array\[\*outcount\].size = \# of bytes read
info\_array\[\*outcount\].buffer = (void \*)buffer from read
info\_array\[\*outcount\].tag = tag value from read

If there is a trailer, we issue another read, putting the trailer\_buf
and the trailer\_size into the buffer from the first read.

increment \*outcount. end-loop RETURN(1) if requests found. RETURN(0) if
no requests. end PINT\_dev\_test\_unexpected.

For each request returned from the VFS: call
dev\_unexp\_fn(\&stat\_dev\_unexp\_array\[\] dev\_unexp\_fn is defined
in job\_dev\_unexp() in job.c to be dev\_thread\_mgr\_unexp\_handler().

dev\_thread\_mgr\_unexp\_handler(struct PINT\_dev\_unexp\_info \*unexp)
Get a job\_desc from the dev\_unexp\_queue. if
(job-desc-\>completed-flag is zero) remove job-desc from
dev\_unexp\_queue set job-desc-\>u.dev\_unexp.info = \*unexp \<== this
is the VFS request job-desc-\>completed-flag is set to 1 add job-desc to
completion\_queue\_array\[job-desc-\>context\_id\], where context\_id is
pint\_sm\_client\_context.

decrement dev\_unexp\_count end-for-loop. end dev\_thread\_function. end
PINT\_thread\_mgr\_dev\_push.

If NOTHING was found in BMI or the VFS, then we go to sleep for
idle\_time\_ms IFF idle\_time\_ms is \> 0. end do-one-work-cycle-all()

At this point, we have checked BMI and the VFS. Now, lets see if
anything completed. ret = completion\_query\_context(out\_id\_array\_p
BECOMES job\_id\_t \*out\_id\_array\_p ,inout\_count\_p BECOMES int
\*inout\_count\_p ,returned\_user\_ptr\_array BECOMES void
**returned\_user\_ptr\_array ,out\_status\_array\_p BECOMES
job\_status\_s \*out\_status\_array\_p ,context\_id \<==
pint\_sm\_client\_context) BECOMES job\_context\_id context\_id Again,
we check the completion\_queue\_array\[pint\_sm\_clinet\_context\] for
completed jobs. We set returned\_user\_ptr\_array\[\],
out\_status\_array\_p\[\], out\_id\_array\_\[\] Remove job-desc from
completion\_queue\_array clean up job-desc RETURN(1) if any jobs found,
else RETURN(0). end completion\_query\_context**

If we found completed jobs, RETURN(1).

Finally, if we still have not found anything AND haven't exhausted the
timeout\_ms value, then recheck BMI and the VFS. Otherwise, RETURN(0)
with \*inout\_count\_p = 0. end job\_testcontext.

Since job\_testcontext() may have resulted in completed BMI jobs or VFS
requests from the kernel, we must see if we can move along their
corresponding state machines. For each completed job or VFS request the
smcb is the user-ptr from the job-desc, and job-status is the
out-status-array call PINT\_state\_machine\_continue(smcb,
\&job\_status\_array\[\]) call
PINT\_state\_machine\_next(smcb,job-status) Loop through state machine
until TERMINATE or DEFERRED end PINT\_state\_machine\_next if
(TERMINATE), then call PINT\_state\_machine\_terminate(smcb,r), which
puts the smcb on the s\_completion\_list\[\] end
PINT\_state\_machine\_continue() end-for

Now, recheck the s\_completion\_list\[\] for terminated state machines.
completion\_list\_retrieve\_any\_completed(op\_id\_array BECOMES
PVFS\_sys\_op\_id \*op\_id\_array ,user\_ptr\_array BECOMES void
**user\_ptr\_array ,error\_code\_array BECOMES int \*error\_code\_array
,limit BECOMES int limit ,op\_count) BECOMES int \*out\_count For each
smcb in s\_completion\_list\[\] op\_id\_array\[\] = sm\_p-\>sys\_op\_id
error\_code\_array\[\] = sm\_p-\>error\_code user\_ptr\_array\[\] =
sm\_p-\>user\_ptr \<== this pointer contains a reference to a VFS
request. cleanup s\_completion\_list\[\] and smcb. end-for set
\*out\_count to the number of terminated smcbs in the returned arrays.
end completion\_list\_retrive\_any\_completed().**

Return from PINT\_client\_state\_machine\_testany with terminated state
machines, i.e., completed VFS requests. op\_id\_array\[\] = Request OP
user\_ptr\_array\[\] = VFS request error\_code\_array\[\] = status of
the request op\_count = \# of completed requests end
PINT\_client\_state\_machine\_testany

Return from PVFS\_sys\_testany with op\_id\_array, user\_ptr\_array,
error\_code\_array, and op\_count.

For each VFS request returned If vfs-request-\>is\_dev\_unexp is true,
then the vfs-request is a NEW request from the kernel. Otherwise, the
vfs-request is a completed request. We handle each case separately.

NEW: handle\_unexp\_vfs\_request(vfs-request) vfs-request-\>in\_upcall =
vfs-request-\>info.buffer \<== remember, this is the data from the read
on the VFS device. ensure that the request is not already on the
s\_ops\_in\_progress\_table vfs-request-\>num\_ops = 1
vfs-request-\>num\_incomplete\_ops = 1 vfs-request-\>op\_ids = NULL

Depending on the vfs-request-\>in\_upcall.type, we perform different
functions. in\_upcall.type is the operation requested by the VFS, for
example, PVFS\_VFS\_OP\_GETATTR is a getattr request. If the function
returns a zero return value, then vfs-request-\>is\_dev\_unexp = 0 add
the request to the s\_ops\_in\_progress\_table where key is
vfs-request-\>info.tag. RETURN(0) end handle\_unexp\_vfs\_request

Example of posting PVFS\_VFS\_OP\_GETATTR,
post\_getattr\_request(\*vfs-request): Fill hints from vfs-request
Create/lookup credentials refn hold the filesystem id and handle for
this request and is populated from
vfs-request-\>in\_upcall.req.getattr.refn. call PVFS\_isys\_getattr(refn
BECOMES PVFS\_object\_ref ref ,vfs-request-\>in\_upcall.req.getattr.mask
BECOMES uint32\_t attrmask ,credential BECOMES const PVFS\_credential
\*credential ,\&vfs-request-\>response.getattr BECOMES
PVFS\_sysresp\_getattr \*resp\_p ,\&vfs-request-\>op\_id BECOMES
PVFS\_sys\_op\_id \*op\_id ,hints BECOMES PVFS\_hint hints ,(void
\*)vfs-request) BECOMES void \*user\_ptr vfs-request-\>op\_id becomes
the system generated sm\_p-\>sys\_op\_id The user-ptr holds a reference
to the vfs-request, which is used to re-access the vfs-request once the
state machine that processes the getattr request terminates. See above.
Goto next request end NEW

COMPLETED: vfs-request-\>num\_incomplete\_ops-- remove vfs-request from
s\_ops\_in\_progress\_table setup downcall structure, which is returned
to the VFS: package\_downcall\_members(vfs-request BECOMES \*vfs-request
,\&error\_code\_array\[\]) BECOMES \*error\_code We call a different
function depending on the in\_upcall.type
vfs-request-\>out\_downcall.status = \*error\_code
vfs-request-\>out\_downcall.type = vfs-request-\>in\_upcall.type
Example: type = PVFS2\_VFS\_OP\_GETATTR, only process if \*error\_code
IS zero. vfs-request-\>out\_downcall.resp.getattr.attributes =
vfs-request-\>response.getattr.attr if (symlink)
vfs-request-\>out\_downcall.resp.getattr.link\_target =
vfs-request-\>response.getattr.attr.link\_target end COMPLETED

Write the response to the request on the /dev/pvfs2-rq device.
write\_downcall(vfs-request) buffer\_list\[0\] =
\&vfs\_request-\>out\_downcall size\_list\[0\] =
sizeof(pvfs2\_downcall\_t); list\_size = 1 total\_size =
sizeof(pvfs2\_downcall\_t);

write\_device\_response(buffer\_list BECOMES void \*buffer\_list
,size\_list BECOMES int \*size\_list ,list\_size BECOMES int list\_size
,total\_size BECOMES int total\_size ,vfs\_request-\>info.tag BECOMES
PVFS\_id\_gen\_t tag ,\&vfs\_request-\>op\_id BECOMES job\_id\_t
\*job\_id ,\&vfs\_request-\>jstat BECOMES job\_status\_s \*jstat
,s\_client\_dev\_context) BECOMES job\_context\_id context

job\_dev\_write\_list(buffer\_list BECOMES void **buffer\_list
,size\_list BECOMES int \*size\_list ,list\_size BECOMES int list-count
,total\_size BECOMES int total\_size ,tag BECOMES PVFS\_id\_gen\_t tag
,PINT\_DEV\_EXT\_ALLOC BECOMES enum PINT\_dev\_buffer\_type buffer\_type
,Null BECOMES void \*user\_ptr ,0 BECOMES job\_aint status\_user\_tag
,jstat BECOMES job\_status\_s \*out\_status\_p ,job\_id BECOMES
job\_id\_t \*id ,context) BECOMES job\_context\_id context\_id**

PINT\_dev\_write\_list(buffer\_list BECOMES void **buffer\_list
,size\_list BECOMES int \*size\_list ,list\_count BECOMES int
list\_count ,total\_size BECOMES int total\_size ,buffer\_type BECOMES
enum PINT\_dev\_buffer\_type buffer\_type ,tag) BECOMES PVFS\_id\_gen\_t
tag)**

Populate struct iovec io\_array\[5\] where io\_array\[0\] is protocol
version io\_array\[1\] is pdev magic number io\_array\[2\] is tag
io\_array\[3\] is buffer\_list\[0\] io\_count is 1

writev(pdev\_fd ,io\_array ,io\_count) RETURN(0), if correct number of
bytes were written RETURN(-(PVFS\_EIO | PVFS\_ERROR\_DEV)), otherwise.
end PINT-dev\_write\_list

RETURN(0): out\_status\_p-\>error-code = 0
out\_status\_p-\>status\_user\_tag = status\_user\_tag
out\_status\_p-\>actual\_size = total\_size

RETURN(\!0): out\_status\_p-\>error-code = ret
out\_status\_p-\>actual\_size = total\_size

RETURN(1), this code always returns one, indication that the job
completed immediately. end job\_dev\_write\_list

RETURN(1) end write\_device\_response

RETURN(1) end write\_downcall

Now, we repost an initialized vfs-request to the job system.
repost\_unexp\_vfs\_request(vfs\_request BECOMES vfs\_request\_t
\*vfs\_requst ,"normal\_completion") BECOMES char
\*completion\_handle\_desc

PINT-dev\_release\_unexpected(\&vfs\_request-\>info) BECOMES struct
PINT\_dev\_unexp\_info \*info frees (info-\>buffer) initialize info to
all zeros end PINT\_dev\_release\_unexpected

PINT\_sys\_release(vfs\_request-\>op\_id) BECOMES PVFS\_sys\_op\_id
op\_id smcb = PINT\_id\_gen\_safe\_lookup(op\_id) if (NULL) return
Otherwise, unregister the op\_id and release smcb resources end
PINT\_sys\_release

Free hints Initialize vfs\_request to zeros vfs-request-\>is\_dev\_unexp
= 1

Put vfs-request back in the job system as a PVFS\_DEV\_UNEXPECTED
operation PINT\_sys\_dev\_unexp(\&vfs-request-\>info
,\&vfs-request-\>jstat ,\&vfs\_request-\>op\_id ,vfs\_request) end
repost\_unexp\_vfs\_request end-for each vfs-request returned from the
job system
