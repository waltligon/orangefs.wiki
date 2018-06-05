OrangeFS system initialization - PVFS_sys_initialize()

The initialization process establishes many data structures that are
used to manage requests.

The life of a VFS request is managed through process_vfs_requests().

This function executes AFTER the OrangeFS system has been initialized.
The first step is to create a set of "device unexpected" requests. Then,
we run an infinite loop through the processing steps until we are
signalled to stop or an error has occurred. 64 device unexpected
requests are created and initialized, which then lie in wait until a
request from the kernel VFS is initiated.

Setup of a device unexpected request, i.e., dev-unexp system op for a
vfs-request:

vfs_request is allocated, zeroed, and stored in
s_vfs_request_array[] vfs_request->is-dev_unexp = 1.

PINT_sys_dev_unexp(&vfs_request->info BECOMES struct
PINT_dev_unexp_info *info ,&vfs_request->jstat BECOMES
job_status_s *jstat ,&vfs_request->op_id BECOMES
PVFS_sys_op_id *op_id ,vfs_request) BECOMES void *user_ptr

smcb is allocated for PVFS_DEV_UNEXPECTED system operation. A frame is
allocated and pushed onto the frame stack for this smcb. The frame holds
a PINT_client_sm structure NOTE: frames are kept in a stack structure.
We usually refer to a frame as sm_p, the pointer to the
PINT_client_sm. You access this structure through
PINT_sm_frame(smcb,PINT_FRAME_CURRENT), which gives you the
top-of-stack frame for the smcb;

smcb->op == PVFS_DEV_UNEXPECTED smcb->context ==
pint_client_sm_context

sm_p->u.sysdev_unexp.info == &vfs_request->info

Description of how a state machine is executed through the state machine
processor:

smcb is posted to the State Machine system using
PINT_client_state_machine_post()
PINT_client_state_machine_post(smcb BECOMES PINT_smcb *smcb
,op_id BECOMES PVFS_sys_op_id *op_id ,user_ptr) BECOMES void
*user_ptr <== vfs_request

sm_p->hints == smcb->op <== PVFS_DEV_UNEXPECTED sm_p->user_ptr
== user_ptr <== vfs_request

Start the pvfs2_sysdev_unexp_sm: PINT_state_machine_start(smcb
,&js) == local jobs_stats_s variable where return values get stored.
this value is set by the running state machine.

This function executes the first state (which is really a function) of a
state machine. if the function returns COMPLETE or TERMINATE, then
PINT_state_machine_continue() runs and smcb->op_terminate is set to
1 if TERMINATE. If the function returns DEFERRED, then smcb->immediate
== 0 and the start function terminates. NOTE: a state machine is
DEFERRED when a job is called, assumption being that the job will take
some time to complete, such as an I/O, network call, or both. COMPLETE
implies that the state machine function completed and the next state
machine function can be called. TERMINATE indicates that the state
machine is done.

PINT_state_machine_continue(smcb, &js) This function calls
PINT_state_machine_next(smcb,&js) to execute the next state in
pvfs2_sysdev_unexp_sm. PINT_state_machine_next() continues to
execute the subsequent states until a deferment is reached or the
machine terminates. If TERMINATE, then call
PINT_state_machine_terminate(smcb,&js) This function calls
smcb->terminate_fn(smcb,&js), where terminate_fn ==
client_state_machine_terminate.

THE FOLLOWING STEP IS VERY IMPORTANT TO UNDERSTAND!
client_state_machine_terminate() adds the smcb to
s_completion_list[] and sets the smcb->op_completed to 1.

RETURN SM_ACTION_TERMINATE or SM_ACTION_DEFERRED

If SM_ACTION_DEFERRED, smcb->immediate = 0 and RETURN
SM_ACTION_DEFERRED. If SM_ACTION_TERMINATE, RETURN
SM_ACTION_TERMINATE

If smcb completed, i.e., smcb->op_terminate = 1 and
SM_ACTION_TERMINATE then

* op_id = -1 smcb resources are released If SM_ACTION_DEFERRED then
sm_p->sys_op_id is generated.
* op_id == sm_p->sys_op_id

RETURN js.error_code <== js.error_code is set in the state machine
and passed up the state machine stack.

Description of PVFS_DEV_UNEXPECTED machine:

The first state executes job_dev_unexp(), which results in putting
this smcb on the dev_unexp_queue. Remember, this smcb has a frame.
This frame contains a PINT_client_sm structure. The PINT_client_sm
structure has a user_ptr, and this user_ptr identifies the EMPTY
vfs_request structure.

job_dev_unexp(sm_p->u.sysdev_unexp.info BECOMES *dev_unexp_d
,void * smcb BECOMES *user_ptr ,0 BECOMES status_user_tag ,js_p
BECOMES *out_status_p ,&tmpid BECOMES *id (job id)
,JOB_NO_IMMED_COMPLETE BECOMES emum flags ,pint_client_sm_context
BECOMES context_id

create a job descriptor(jd) and generate a job id(jd->job_id)

set jd->type = JOB_DEV_UNEXP jd->job_user_ptr = user_ptr <==
smcb jd->u.dev_unexp.info = dev_unexp_d <== &vfs_request->info
jd->context_id = pint_client_sm_context jd->status_user_tag =
status_user_tag = 0

set *id (output) to jd->job_id add jd to dev_unexp_queue increment
dev_unexp_pending_count

PINT_thread_mgr_dev_unexp_handle(dev_thread_mgr_unexp_handler)
set global variable dev_unexp_fn = dev_thread_mgr_unexp_handler
increment dev_unexp_count RETURN SM_ACTION_DEFERRED

So, this "empty" vfs-request is now in the dev_unexp_queue. The
DEFERRED keeps the request in the queue until it is needed. Once it is
used, then this smcb is terminated (discussed later).

After the 64 device unexpected requests are created, then the next steps
are to check for requests from the kernel and completed requests from
the state machine processor.

PVFS_sys_testany(op_id_array BECOMES *op_id_array ,&op_count
BECOMES *op_count ,vfs_request_array BECOMES \**user_ptr_array
,error_code_array BECOMES *error_code_array
,PVFS2_CLIENT_DEFAULT_TEST_TIMEOUT_MS (default is 10)) BECOMES
timeout_ms

PVFS_sys_testany() calls PINT_client_state_machine_testany().

PINT_client_state_machine_testany(op_id_array BECOMES
*op_id_array ,op_count BECOMES *op_count ,user_ptr_array BECOMES
\**user_ptr_array ,error_code_array BECOMES *error_code_array
,timeout_ms) BECOMES timeout_ms job_count = 256 limit = *op_count =
64

First, check for completed state machines: ret =
completion_list_retrieve_any_completed(op_id_array BECOMES
*op_id_array ,user_ptr_array BECOMES \**user_ptr_array
,error_code_array BECOMES *error_code_array ,limit BECOMES limit
,op_count) BECOMES *out_count

Look in s_completion_list[] for any terminated state machines.
Remember, the terminate step of the state machine causes the smcb to be
put on the s_completion_list[].

For each terminated smcb op_id_array[] = sm_p->sys_op_id
error_code_array[] = sm_p->error_code user_ptr_array[] =
sm_p->user_ptr (remember, this is the vfs_request structure)
s_completion_list[]= NULL Clean up smcb

If we have more than 64 terminated state machines(unlikely), then the
first 64 get processed in the above for-each statement. Any additional
terminated state machines, go into a temporary list, which is then
transformed into s_completion_list[], with
s_completion_list_index holding the new number of terminated state
machines.

if completion_list_retrieve_any_completed() returns any
vfs-requests, i.e., terminated state machines, then we immediately
return to process_vfs_requests() to setup the response to the
vfs-request and pass it on to the kernel.

if completion_list_retrieve_any_completed() does NOT find any
terminated state machines, then we remain in
PINT_client_state_machine_testany() to see if we need to push along
any state machines that were DEFERRED and may now have a completed job
via job_testcontext().

ret = job_testcontext(job_id_array BECOMES *out_id_array_p
,&job_count BECOMES *inout_count_p ,smcb_p_array BECOMES
\**returned_user_ptr_array ,job_status_array BECOMES
*out_status_array_p ,timeout_ms BECOMES timeout_ms
,pint_client_sm_context) BECOMES context_id

job_testcontext() first checks the request scheduler via
do_one_test_cycle_req_sched().

do_one_test_cycle_req_sched() checks up to 5 scheduled requests.
NOTE: in the client-core, we don't use the request scheduler in the same
manner as we do on the server. The request scheduler is used for
queueing incoming requests in the ready_queue, so we can have many
readers and one writer on a specific handle, which only affects the
server side. The request scheduler also handles TIMED jobs, which
populate the timer_queue and are useful on the server as well as the
client. For example, on the client-side, when we have a BMI failure and
need to retry a msgpair, we delay the retry for a small amount of time.
To accomplish this, we call job_req_sched_post_timer(), which puts a
job in the system that will complete after that small amount of time, in
which case, the msgpairarray state machine will THEN send its retry
msgpair.

count = 5 <== ceiling for the number of requests to process.
PINT_req_sched_testworld(&count BECOMES *inout_count_p ,id_array
BECOMES *out_id_array ,user_ptr_array BECOMES
\**returned_user_ptr_array ,error_code_array) BECOMES
*out_status_array Check timer_queue first. For expired requests
remove request from timer_queue out_id_array[] = timer-queue->id
returned_user_ptr_array[] = timer-queue->user_ptr
out_status_array[] = 0

If 5 timer-queue requests were found, then we immediately return to
do_one_test_cycle_req_sched(). If less than 5 were found, then we
check the ready_queue and then we return. Remember, the ready_queue
will always be empty on the client.

for items in the ready_queue delete item from the ready_queue
out_id_array[] = ready_queue->id returned_user_ptr_array[] =
ready_queue->user_ptr out_status_array[] = 0

Now, take each completed request and add to the job-desc completion
array. For each completed scheduled request(from the timer or ready
queue) job_desc = user_ptr_array[]
job_desc->u.req_sched.error_code = error_code_array[]
job_desc->completed_flag = 1

add job_desc to completion_queue_array[job_desc->context_id]

Now, we check the completion_queue_array[] for jobs in the
"pint_client_sm_context" context_id. ret =
completion_query_context(out_id_array_p BECOMES *out_id_array_p
,inout_count_p BECOMES *inout_count_p ,returned_user_ptr_array
BECOMES \**returned_user_ptr_array ,out_status_array_p BECOMES
*out_status_array_p ,context_id) BECOMES context_id
(pint_client_sm_context)

shownext job-desc in completion_queue_array[context_id]

returned_user_ptr_array[] = job-desc->job_user_ptr <=====
remember, this is the smcb out_status_array_p[]->status_user_tag
= job-desc->status_user_tag Other out_status_array_p[] variables
depends on the job-type: What we need from BMI layer ==> JOB_BMI:
out_status_array_p[]->error_code = job-desc->u.bmi.error_code
out_status_array_p[]->actual_size = job-desc->u.bmi.actual_size
remove job-desc from time-bucket. NOTE: BMI jobs are always timed.

What we need from BMI layer ==> JOB_BMI:
out_status_array_p[]->error_code = job-desc->u.bmi.error_code
out_status_array_p[]->actual_size = job-desc->u.bmi.actual_size
remove job-desc from time-bucket. NOTE: BMI jobs are always timed.

JOB_BMI_UNEXP: out_status_array_p[]->error_code =
job-desc->u.bmi_unexp.info->error_code
out_status_array_p[]->actual_size =
job-desc->u.bmi_unexp.info->size

JOB_FLOW: remove job-desc from time-bucket. NOTE: flows are always
timed. out_status_array_p[]->error_code =
job-desc->u.flow.flow_d->error_code
out_status_array_p[]->actual_size =
job-desc->u.flow.flow_d->total_transferred

JOB_REQ_SCHED: out_status_array_p[]->error_code =
job-desc->u.req_sched.error_code

JOB_TROVE: out_status_array_p[]->error_code =
job-desc->u.trove.state out_status_array_p[]->actual_size =
job-desc->u.trove.out_size_p out_status_array_p[]->vtag =
job-desc->u.trove.vtag out_status_array_p[]->coll_id =
job-desc->u.trove.fsid out_status_array_p[]->handle =
job-desc->u.trove.handle out_status_array_p[]->position =
job-desc->u.trove.position out_status_array_p[]->count =
job-desc->u.trove.count out_status_array_p[]->type =
job-desc->u.trove.type

JOB_DEV_UNEXP: out_status_array_p[]->error_code = 0
out_status_array_p[]->actual_size =
job-desc->u.dev_unexp.info->size

JOB_REQ_SCHED_TIMER: out_status_array_p[]->error_code =
job-desc->u.req_sched.error_code

JOB_NULL: out_status_array_p[]->error_code =
job-desc->u.null_info.error_code

JOB_PRECREATE_POOL: out_status_array_p[]->error_code =
job-desc->u.precreate_pool.error_code
out_status_array_p[]->count = job-desc->u.precreate_pool.count
out_status_array_p[]->position =
job-desc->u.precreate_pool.pool_index << 32
out_status_array_p[]->position |=
job-desc->u.precreate_pool.position

out_id_array_p[] = job-desc->job-id remove job-desc from
completion_queue_array[context_id] cleanup job-desc RETURN(1) if we
found completed jobs. RETURN(0) if not.

Then, we walk the sendq, looking for completed sends or we push things
along. up = &user_ptrs[n]. test_sq(sq BECOMES *sq ,&outids[n]
BECOMES *outid ,&errs[n] BECOMES *err ,&sizes[n] BECOMES *size
,up BECOMES \**user_ptr ,complete = 1 if sq is global_bmi_context and
n < 5 0 otherwise.) BECOMES complete

sq.state == SQ_WAITING_USER_TEST and complete Then, the send has
completed, so we return the send's information.

* outid = sq->mop->op_id
* err = 0
* size = sq->buflist.tot_len
* user_ptr = sq->mop->user_ptr (holds &js->bmi_callback_fn)
remove sq from sendq sq.state == SQ_WAITING_BUFFER Issue a
ibv_post_send set state to SQ_WAITING_EAGER_SEND_COMPLETION or
SQ_WAITING_RTS_SEND_COMPLETION sq.state ==
SQ_WAITING_RTS_DONE_BUFFER Issue a ibv_post_send set state to
SQ_WAITING_RTS_DONE_SEND_COMPLETION sq.state == SQ_CANCELLED
and complete
* outid = sq->mop->op_id
* err = -PVFS_ETIMEDOUT
* user_ptr = sq->mop->user_ptr remove sq from sendq Then, we walk
the recvq, also looking for completed recvs or push thing along. If
n is already 5, then all we will be doing is looking to push
requests along. Otherwise, we will look for completed recvs AND push
requests along. up = &user_ptrs[n] test_rq(rq BECOMES *rq
,&outids[n] BECOMES *outid ,&errs[n] BECOMES *err
,&sizes[n] BECOMES *size ,up BECOMES \**user_ptr ,complete)
BECOMES complete rq->state.recv == RQ_EAGER_WAITING_USER_TEST
or RQ_RTS_WAITING_USER_TEST and complete Then, the recv has
finished and we haven't hit the 5 request limit, so return the
recv's information.
* err = 0
* size = rq->actual_len
* outid = rq->mop->mop_id
* user_ptr = rq->mop->user_ptr free(mop) remove recv from recv_q
free(recv) decrement connection refcount close connection, if
necessary

rq->state.recv == RQ_RTS_WAITING_CTS_BUFFER Then, send a CTS via
send_cts(rq). Set rq->state.recv = RQ_RTS_WAITING_RTS_DONE

|                                         |
| --------------------------------------- |
| RQ_RTS_WAITING_CTS_SEND_COMPLETION |
| RQ_RTS_WAITING_USER_TEST.           |

rq->stat.recv == RQ_CANCELLED and complete. Then, the recv was
cancelled and we haven't hit the 5 request limit, so return the recv's
information.

* err = -PVFS_ETIMEDOUT
* outid = rq->mop->op_id
* user_ptr = rq->mop->user_ptr free(mop) remove recv from recv_q
free(rq) decrement connection refcount close_connection, if
necessary If there was no activity on the completion queue AND no
completions on the send or recv queues, then we call
ib_block_for_activity(), where we poll the nic up to 10ms. If any
activity is found within those 10ms, then we go through this entire
process again. Otherwise, we return from BMI_ib_testcontext() with
outcount = the number of completed requests found on the combined
send and recv queues. We RETURN(a zero value) IFF no requests
completed and no activity. Otherwise, we RETURN(a non-zero value).
Upon return to BMI_testcontext, we return to its calling funtion
(bmi_thread_function) with a ZERO return value.

Back to bmi_thread_function(). If any IB requests were completed, then
we call each request's callback function. In the case of BMI recv and
send calls, the callback function is always the same,
bmi_thread_mgr_callback. In the case where BMI recv and send calls
are executed by a FLOW, the callback function varies, a topic for
another day. bmi_thread_mgr_callback(job-desc BECOMES job_desc
*tmp_desc ,size BECOMES actual_size ,error-code) BECOMES error_code
tmp_desc->u.bmi.error_code = error_code
tmp_desc->u.bmi.actual_size = actual_size
tmp_desc->completed_flag = 1 add tmp_desc to
completion_queue_array[tmp_desc->context_id <==
pint_sm_client_context] Return(NULL) to calling function,
PINT_thread_mgr_bmi_push(10). Return back to
do_one_work_cycle_all(10).

In do_one_work_cycle_all(), we have now pushed along BMI sends and
recvs and FLOWS, and any completed BMI calls have been put in the
completion_queue_array[pint_sm_client_context] list. So, now we
check for dev-unexp requests, i.e., requests coming from the kernel VFS:
PINT_thread_mgr_dev_push(10) sets thread_mgr-test_timeout = 10
calls dev_thread_function(NULL) dev_thread_function(void *ptr) ret
= PINT_dev_test_unexpected(incount BECOMES incount ,&outcount
BECOMES *outcount ,stat_dev_unexp_array BECOMES *info_array
,timeout = thread_mgr_test_timeout = 10) BECOMES max_idle_time We
loop until we have reached the incount value or the device is empty: If
we have an idle time, then we call poll on the device with the given
idle time value. Otherwise, we do a direct read on the device.

With max_idle_time value: we re-execute poll (from a loop) IFF poll
finished with EINTR. Otherwise, we only excute poll once, in which case
the return value tells us if there is a waiting request or the device is
empty. If the device is empty, we don't know this until max_idle_time
haspassed.

poll(&pfd, 1, max_idle_time)

If the device is empty, we return to dev_thread_function() with
RETURN(0), if no requests found and RETURN(1) if any requests were
found.

If there is a waiting request but the poll returned an error, then try
again. Otherwise, read the request from the device.

Without max_idle_time value: Read the request into a buffer. Make some
checks. info_array[*outcount].size = # of bytes read
info_array[*outcount].buffer = (void *)buffer from read
info_array[*outcount].tag = tag value from read

If there is a trailer, we issue another read, putting the trailer_buf
and the trailer_size into the buffer from the first read.

increment *outcount. end-loop RETURN(1) if requests found. RETURN(0) if
no requests. end PINT_dev_test_unexpected.

For each request returned from the VFS: call
dev_unexp_fn(&stat_dev_unexp_array[] dev_unexp_fn is defined
in job_dev_unexp() in job.c to be dev_thread_mgr_unexp_handler().

dev_thread_mgr_unexp_handler(struct PINT_dev_unexp_info *unexp)
Get a job_desc from the dev_unexp_queue. if
(job-desc->completed-flag is zero) remove job-desc from
dev_unexp_queue set job-desc->u.dev_unexp.info = *unexp <== this
is the VFS request job-desc->completed-flag is set to 1 add job-desc to
completion_queue_array[job-desc->context_id], where context_id is
pint_sm_client_context.

decrement dev_unexp_count end-for-loop. end dev_thread_function. end
PINT_thread_mgr_dev_push.

If NOTHING was found in BMI or the VFS, then we go to sleep for
idle_time_ms IFF idle_time_ms is > 0. end do-one-work-cycle-all()

At this point, we have checked BMI and the VFS. Now, lets see if
anything completed. ret = completion_query_context(out_id_array_p
BECOMES job_id_t *out_id_array_p ,inout_count_p BECOMES int
*inout_count_p ,returned_user_ptr_array BECOMES void
\**returned_user_ptr_array ,out_status_array_p BECOMES
job_status_s *out_status_array_p ,context_id <==
pint_sm_client_context) BECOMES job_context_id context_id Again,
we check the completion_queue_array[pint_sm_clinet_context] for
completed jobs. We set returned_user_ptr_array[],
out_status_array_p[], out_id_array_[] Remove job-desc from
completion_queue_array clean up job-desc RETURN(1) if any jobs found,
else RETURN(0). end completion_query_context

If we found completed jobs, RETURN(1).

Finally, if we still have not found anything AND haven't exhausted the
timeout_ms value, then recheck BMI and the VFS. Otherwise, RETURN(0)
with *inout_count_p = 0. end job_testcontext.

Since job_testcontext() may have resulted in completed BMI jobs or VFS
requests from the kernel, we must see if we can move along their
corresponding state machines. For each completed job or VFS request the
smcb is the user-ptr from the job-desc, and job-status is the
out-status-array call PINT_state_machine_continue(smcb,
&job_status_array[]) call
PINT_state_machine_next(smcb,job-status) Loop through state machine
until TERMINATE or DEFERRED end PINT_state_machine_next if
(TERMINATE), then call PINT_state_machine_terminate(smcb,r), which
puts the smcb on the s_completion_list[] end
PINT_state_machine_continue() end-for

Now, recheck the s_completion_list[] for terminated state machines.
completion_list_retrieve_any_completed(op_id_array BECOMES
PVFS_sys_op_id *op_id_array ,user_ptr_array BECOMES void
\**user_ptr_array ,error_code_array BECOMES int *error_code_array
,limit BECOMES int limit ,op_count) BECOMES int *out_count For each
smcb in s_completion_list[] op_id_array[] = sm_p->sys_op_id
error_code_array[] = sm_p->error_code user_ptr_array[] =
sm_p->user_ptr <== this pointer contains a reference to a VFS
request. cleanup s_completion_list[] and smcb. end-for set
*out_count to the number of terminated smcbs in the returned arrays.
end completion_list_retrive_any_completed().

Return from PINT_client_state_machine_testany with terminated state
machines, i.e., completed VFS requests. op_id_array[] = Request OP
user_ptr_array[] = VFS request error_code_array[] = status of
the request op_count = # of completed requests end
PINT_client_state_machine_testany

Return from PVFS_sys_testany with op_id_array, user_ptr_array,
error_code_array, and op_count.

For each VFS request returned If vfs-request->is_dev_unexp is true,
then the vfs-request is a NEW request from the kernel. Otherwise, the
vfs-request is a completed request. We handle each case separately.

NEW: handle_unexp_vfs_request(vfs-request) vfs-request->in_upcall =
vfs-request->info.buffer <== remember, this is the data from the read
on the VFS device. ensure that the request is not already on the
s_ops_in_progress_table vfs-request->num_ops = 1
vfs-request->num_incomplete_ops = 1 vfs-request->op_ids = NULL

Depending on the vfs-request->in_upcall.type, we perform different
functions. in_upcall.type is the operation requested by the VFS, for
example, PVFS_VFS_OP_GETATTR is a getattr request. If the function
returns a zero return value, then vfs-request->is_dev_unexp = 0 add
the request to the s_ops_in_progress_table where key is
vfs-request->info.tag. RETURN(0) end handle_unexp_vfs_request

Example of posting PVFS_VFS_OP_GETATTR,
post_getattr_request(*vfs-request): Fill hints from vfs-request
Create/lookup credentials refn hold the filesystem id and handle for
this request and is populated from
vfs-request->in_upcall.req.getattr.refn. call PVFS_isys_getattr(refn
BECOMES PVFS_object_ref ref ,vfs-request->in_upcall.req.getattr.mask
BECOMES uint32_t attrmask ,credential BECOMES const PVFS_credential
*credential ,&vfs-request->response.getattr BECOMES
PVFS_sysresp_getattr *resp_p ,&vfs-request->op_id BECOMES
PVFS_sys_op_id *op_id ,hints BECOMES PVFS_hint hints ,(void
*)vfs-request) BECOMES void *user_ptr vfs-request->op_id becomes
the system generated sm_p->sys_op_id The user-ptr holds a reference
to the vfs-request, which is used to re-access the vfs-request once the
state machine that processes the getattr request terminates. See above.
Goto next request end NEW

COMPLETED: vfs-request->num_incomplete_ops-- remove vfs-request from
s_ops_in_progress_table setup downcall structure, which is returned
to the VFS: package_downcall_members(vfs-request BECOMES *vfs-request
,&error_code_array[]) BECOMES *error_code We call a different
function depending on the in_upcall.type
vfs-request->out_downcall.status = *error_code
vfs-request->out_downcall.type = vfs-request->in_upcall.type
Example: type = PVFS2_VFS_OP_GETATTR, only process if *error_code
IS zero. vfs-request->out_downcall.resp.getattr.attributes =
vfs-request->response.getattr.attr if (symlink)
vfs-request->out_downcall.resp.getattr.link_target =
vfs-request->response.getattr.attr.link_target end COMPLETED

Write the response to the request on the /dev/pvfs2-rq device.
write_downcall(vfs-request) buffer_list[0] =
&vfs_request->out_downcall size_list[0] =
sizeof(pvfs2_downcall_t); list_size = 1 total_size =
sizeof(pvfs2_downcall_t);

write_device_response(buffer_list BECOMES void *buffer_list
,size_list BECOMES int *size_list ,list_size BECOMES int list_size
,total_size BECOMES int total_size ,vfs_request->info.tag BECOMES
PVFS_id_gen_t tag ,&vfs_request->op_id BECOMES job_id_t
*job_id ,&vfs_request->jstat BECOMES job_status_s *jstat
,s_client_dev_context) BECOMES job_context_id context

job_dev_write_list(buffer_list BECOMES void \**buffer_list
,size_list BECOMES int *size_list ,list_size BECOMES int list-count
,total_size BECOMES int total_size ,tag BECOMES PVFS_id_gen_t tag
,PINT_DEV_EXT_ALLOC BECOMES enum PINT_dev_buffer_type buffer_type
,Null BECOMES void *user_ptr ,0 BECOMES job_aint status_user_tag
,jstat BECOMES job_status_s *out_status_p ,job_id BECOMES
job_id_t *id ,context) BECOMES job_context_id context_id

PINT_dev_write_list(buffer_list BECOMES void \**buffer_list
,size_list BECOMES int *size_list ,list_count BECOMES int
list_count ,total_size BECOMES int total_size ,buffer_type BECOMES
enum PINT_dev_buffer_type buffer_type ,tag) BECOMES PVFS_id_gen_t
tag)

Populate struct iovec io_array[5] where io_array[0] is protocol
version io_array[1] is pdev magic number io_array[2] is tag
io_array[3] is buffer_list[0] io_count is 1

writev(pdev_fd ,io_array ,io_count) RETURN(0), if correct number of
bytes were written RETURN(-(PVFS_EIO | PVFS_ERROR_DEV)), otherwise.
end PINT-dev_write_list

RETURN(0): out_status_p->error-code = 0
out_status_p->status_user_tag = status_user_tag
out_status_p->actual_size = total_size

RETURN(!0): out_status_p->error-code = ret
out_status_p->actual_size = total_size

RETURN(1), this code always returns one, indication that the job
completed immediately. end job_dev_write_list

RETURN(1) end write_device_response

RETURN(1) end write_downcall

Now, we repost an initialized vfs-request to the job system.
repost_unexp_vfs_request(vfs_request BECOMES vfs_request_t
*vfs_requst ,"normal_completion") BECOMES char
*completion_handle_desc

PINT-dev_release_unexpected(&vfs_request->info) BECOMES struct
PINT_dev_unexp_info *info frees (info->buffer) initialize info to
all zeros end PINT_dev_release_unexpected

PINT_sys_release(vfs_request->op_id) BECOMES PVFS_sys_op_id
op_id smcb = PINT_id_gen_safe_lookup(op_id) if (NULL) return
Otherwise, unregister the op_id and release smcb resources end
PINT_sys_release

Free hints Initialize vfs_request to zeros vfs-request->is_dev_unexp
= 1

Put vfs-request back in the job system as a PVFS_DEV_UNEXPECTED
operation PINT_sys_dev_unexp(&vfs-request->info
,&vfs-request->jstat ,&vfs_request->op_id ,vfs_request) end
repost_unexp_vfs_request end-for each vfs-request returned from the
job system
