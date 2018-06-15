* OrangeFS system initialization - PVFS_sys_initialize()

    * The initialization process establishes many data structures that are
      used to manage requests.

* The life of a VFS request is managed through `process_vfs_requests()`.

    * This function executes AFTER the OrangeFS system has been initialized.

* The first step is to create a set of "device unexpected" requests. Then,
we run an infinite loop through the processing steps until we are signaled
to stop or an error has occurred. 64 device unexpected requests are created
and initialized, which then lie in wait until a request from the kernel VFS is
initiated.

**Setup of a device unexpected request, i.e., dev-unexp system op for a vfs-request:**

* `vfs_request` is allocated, zeroed, and stored in `s_vfs_request_array[]`
* `vfs_request->is_dev_unexp = 1`
* `PINT_sys_dev_unexp()` is called:

```no-highlight
PINT_sys_dev_unexp(&vfs_request->info,
                   &vfs_request->jstat,
                   &vfs_request->op_id,
                   vfs_request)
```

| Parameter             | Becomes                             |
| --------------------- | ----------------------------------- |
| `&vfs_request->info`  | `struct PINT_dev_unexp_info *info`  |
| `&vfs_request->jstat` | `job_status_s *jstat`               |
| `&vfs_request->op_id` | `PVFS_sys_op_id *op_id`             |
| `vfs_request`         | `void *user_ptr`                    |

* Within `PINT_sys_dev_unexp()`:
    * `smcb` is allocated for `PVFS_DEV_UNEXPECTED` system operation.
        * A frame is allocated and pushed onto the frame stack for this `smcb`.
          The frame holds a `PINT_client_sm` structure. (NOTE: frames are kept
          in a stack structure.) We usually refer to a frame as `sm_p`, the
          pointer to the `PINT_client_sm`. You access this structure through
          `PINT_sm_frame(smcb, PINT_FRAME_CURRENT)`, which gives you the
          top-of-stack frame for the `smcb`;

        * `smcb->op == PVFS_DEV_UNEXPECTED` and
          `smcb->context == pint_client_sm_context`

        * `sm_p->u.sysdev_unexp.info == &vfs_request->info`

    * Description of how a state machine is executed through the state machine
      processor:

        * `smcb` is posted to the State Machine system using
          `PINT_client_state_machine_post()`:

```no-highlight
PINT_client_state_machine_post(smcb,
                               op_id,
                               user_ptr)
```

| Parameter  | Becomes                          |
| ---------- | -------------------------------- |
| `smcb`     | `PINT_smcb *smcb`                |
| `op_id`    | `PVFS_sys_op_id *op_id`          |
| `user_ptr` | `void *user_ptr <== vfs_request` |

*    *    * Within `PINT_client_state_machine_post()`:

            * `sm_p->hints == smcb->op` <== `PVFS_DEV_UNEXPECTED` and
               `sm_p->user_ptr == user_ptr` <== `vfs_request`

            * Start the `pvfs2_sysdev_unexp_sm`:

                * `PINT_state_machine_start(smcb, &js)` == local `jobs_stats_s`
                   variable where return values get stored. This value is set
                   by the running state machine.

                * This function executes the first state (which is really a
                  function) of a state machine. If the function returns
                  COMPLETE or TERMINATE, then `PINT_state_machine_continue()`
                  runs and `smcb->op_terminate` is set to 1 if TERMINATE.
                  If the function returns DEFERRED, then `smcb->immediate == 0`
                  and the start function terminates. NOTE: a state machine is
                  DEFERRED when a job is called, the assumption being that the
                  job will take some time to complete, such as an I/O, network
                  call, or both. COMPLETE implies that the state machine
                  function completed and the next state machine function can be
                  called. TERMINATE indicates that the state machine is done.

                * `PINT_state_machine_continue(smcb, &js)`:

                    * This function calls `PINT_state_machine_next(smcb,&js)`
                      to execute the next state in `pvfs2_sysdev_unexp_sm`.
                      `PINT_state_machine_next()` continues to execute the
                      subsequent states until a deferment is reached or the
                      machine terminates. If TERMINATE, then call
                      `PINT_state_machine_terminate(smcb, &js)`.

                        * This function calls `smcb->terminate_fn(smcb, &js)`,
                          where
                          `terminate_fn == client_state_machine_terminate`.

                        * THE FOLLOWING STEP IS VERY IMPORTANT TO UNDERSTAND!<br />
                          `client_state_machine_terminate()` adds the smcb to
                          `s_completion_list[]` and sets <br />`smcb->op_completed`
                          to 1.

                    * Return `SM_ACTION_TERMINATE` or `SM_ACTION_DEFERRED`

                * If `SM_ACTION_DEFERRED`, `smcb->immediate = 0` and return
                  `SM_ACTION_DEFERRED`.<br />
                  If `SM_ACTION_TERMINATE`, return `SM_ACTION_TERMINATE`.

            * If smcb completed (i.e., `smcb->op_terminate = 1` and
              `SM_ACTION_TERMINATE`) then:

                * `op_id = -1`,<br />
                  smcb resources are released

            * If `SM_ACTION_DEFERRED`, then:

                * `sm_p->sys_op_id` is generated,<br />
                  `*op_id == sm_p->sys_op_id`

            * Return `js.error_code` <== `js.error_code` is set in the state
              machine and passed up the state machine stack.

        * Description of PVFS_DEV_UNEXPECTED machine:

            * The first state executes `job_dev_unexp()`, which results in
              putting this smcb on the `dev_unexp_queue`. Remember, this smcb
              has a frame. This frame contains a `PINT_client_sm` structure.
              The `PINT_client_sm` structure has a `user_ptr`, and this
              `user_ptr` identifies the EMPTY `vfs_request` structure.

```no-highlight
job_dev_unexp(sm_p->u.sysdev_unexp.info,
              (void *)smcb,
              0,
              js_p,
              &tmpid,
              JOB_NO_IMMED_COMPLETE,
              pint_client_sm_context)
```

| Parameter                   | Becomes           |
| --------------------------- | ----------------- |
| `sm_p->u.sysdev_unexp.info` | `*dev_unexp_d`    |
| `(void *)smcb`              | `*user_ptr`       |
| `0`                         | `status_user_tag` |
| `js_p`                      | `*out_status_p`   |
| `&tmpid`                    | `*id` (job id)    |
| `JOB_NO_IMMED_COMPLETE`     | `enum flags`      |
| `pint_client_sm_context`    | `context_id`      |

*   *   * Within `job_dev_unexp()`:

            * create a job descriptor (`jd`) and generate a job id (`jd->job_id`)

            * set `jd->type = JOB_DEV_UNEXP`,<br />
              `jd->job_user_ptr = user_ptr` <== `smcb`,<br />
              `jd->u.dev_unexp.info = dev_unexp_d` <== `&vfs_request->info`,<br />
              `jd->context_id = pint_client_sm_context`,<br />
              `jd->status_user_tag = status_user_tag = 0`<br />

            * set `*id` (output) to `jd->job_id`,<br />
              add `jd` to `dev_unexp_queue`,<br />
              increment `dev_unexp_pending_count`

            * `PINT_thread_mgr_dev_unexp_handle(dev_thread_mgr_unexp_handler)`:

                * set global variable
                  `dev_unexp_fn = dev_thread_mgr_unexp_handler`,<br />
                  increment `dev_unexp_count`

            * Return `SM_ACTION_DEFERRED`

        * So, this "empty" vfs_request is now in the `dev_unexp_queue`. The
          DEFERRED keeps the request in the queue until it is needed. Once it
          is used, then this smcb is terminated (discussed later).

    * After the 64 device unexpected requests are created, then the next steps
      are to check for requests from the kernel and completed requests from the
      state machine processor.

```no-highlight
PVFS_sys_testany(op_id_array,
                 &op_count,
                 (void *)vfs_request_array,
                 error_code_array,
                 PVFS2_CLIENT_DEFAULT_TEST_TIMEOUT_MS)
````

| Parameter                                              | Becomes             |
| ------------------------------------------------------ | ------------------- |
| `op_id_array`                                          | `*op_id_array`      |
| `&op_count`                                            | `*op_count`         |
| `vfs_request_array`                                    | `**user_ptr_array`  |
| `error_code_array`                                     | `*error_code_array` |
| `PVFS2_CLIENT_DEFAULT_TEST_TIMEOUT_MS` (default is 10) | `timeout_ms`        |

*   * Within `PVFS_sys_testany()`:

        * calls `PINT_client_state_machine_testany()`

```no-highlight
PINT_client_state_machine_testany(op_id_array,
                                  op_count,
                                  user_ptr_array,
                                  error_code_array,
                                  timeout_ms)
````

| Parameter          | Becomes             |
| ------------------ | ------------------- |
| `op_id_array`      | `*op_id_array`      |
| `op_count`         | `*op_count`         |
| `user_ptr_array`   | `**user_ptr_array`  |
| `error_code_array` | `*error_code_array` |
| `timeout_ms`       | `timeout_ms`        |

*   *   * Within `PINT_client_state_machine_testany()`:

            * `job_count = 256`,<br />
              `limit = *op_count = 64`

            * First, check for completed state machines:
              `ret = completion_list_retrieve_any_completed()`

```no-highlight
completion_list_retrieve_any_completed(op_id_array,
                                       user_ptr_array,
                                       error_code_array,
                                       limit,
                                       op_count)
```

| Parameter          | Becomes             |
| ------------------ | ------------------- |
| `op_id_array`      | `*op_id_array`      |
| `user_ptr_array`   | `**user_ptr_array`  |
| `error_code_array` | `*error_code_array` |
| `limit`            | `limit`             |
| `op_count`         | `*out_count`        |

*   *   *   * Within `completion_list_retrieve_any_completed()`:

                * Look in `s_completion_list[]` for any terminated state
                  machines. Remember, the terminate step of the state machine
                  causes the `smcb` to be put on the `s_completion_list[]`.

                * For each terminated `smcb`:

                    * `op_id_array[] = sm_p->sys_op_id`,<br />
                      `error_code_array[] = sm_p->error_code`,<br />
                      `user_ptr_array[] = sm_p->user_ptr` (remember, this is
                      the `vfs_request` structure),<br />
                      `s_completion_list[]= NULL`,<br />
                      clean up `smcb`

                * If we have more than 64 terminated state machines (unlikely),
                  then the first 64 get processed in the above for-each
                  statement. Any additional terminated state machines go into a
                  temporary list, which is then transformed into
                  `s_completion_list[]`, with `s_completion_list_index` holding
                  the new number of terminated state machines.

            * If `completion_list_retrieve_any_completed()` returns any
              vfs_requests, i.e., terminated state machines, then we
              immediately return to `process_vfs_requests()` to setup the
              response to the `vfs_request` and pass it on to the kernel.

            * If `completion_list_retrieve_any_completed()` does NOT find any
              terminated state machines, then we remain in
              `PINT_client_state_machine_testany()` to see if we need to push
              along any state machines that were DEFERRED and may now have a
              completed job via `job_testcontext()`.

```no-highlight
ret = job_testcontext(job_id_array,
                      &job_count,
                      smcb_p_array,
                      job_status_array,
                      timeout_ms,
                      pint_client_sm_context)
```

| Parameter                | Becomes                     |
| ------------------------ | --------------------------- |
| `job_id_array`           | `*out_id_array_p`           |
| `&job_count`             | `*inout_count_p`            |
| `smcb_p_array`           | `**returned_user_ptr_array` |
| `job_status_array`       | `*out_status_array_p`       |
| `timeout_ms`             | `timeout_ms`                |
| `pint_client_sm_context` | `context_id`                |

*   *   *   * Within `job_testcontext()`:

                * First checks the request scheduler via
                  `do_one_test_cycle_req_sched()`.

                    * `do_one_test_cycle_req_sched()` checks up to 5 scheduled
                      requests. NOTE: in the client-core, we don't use the
                      request scheduler in the same manner as we do on the
                      server. The request scheduler is used for queueing
                      incoming requests in the `ready_queue`, so we
                      can have many readers and one writer on a specific handle,
                      which only affects the server side. The request scheduler
                      also handles TIMED jobs, which populate the `timer_queue`
                      and are useful on the server as well as the client. For
                      example, on the client-side, when we have a BMI failure
                      and need to retry a msgpair, we delay the retry for a
                      small amount of time. To accomplish this, we call
                      `job_req_sched_post_timer()`, which puts a job in the
                      system that will complete after that small amount of time,
                      in which case, the msgpairarray state machine will THEN
                      send its retry msgpair.

                        * `count = 5` <== ceiling for the number of requests to
                          process.

                        * Calls `PINT_req_sched_testworld()`:

```no-highlight
PINT_req_sched_testworld(&count,
                         id_array,
                         user_ptr_array,
                         error_code_array)
```

| Parameter          | Becomes                     |
| ------------------ | --------------------------- |
| `&count`           | `*inout_count_p`            |
| `id_array`         | `*out_id_array`             |
| `user_ptr_array`   | `**returned_user_ptr_array` |
| `error_code_array` | `*out_status_array `        |

*   *   *   *   *   *   * Within `PINT_req_sched_testworld()`:

                            * Check `timer_queue` first.

                                * For expired requests, remove request from
                                  `timer_queue`,<br />
                                  `out_id_array[] = timer_queue->id`,<br />
                                  `returned_user_ptr_array[] = timer_queue->user_ptr`,<br />
                                  `out_status_array[] = 0`

                                * If 5 `timer_queue` requests were found, then
                                  we immediately return to
                                  `do_one_test_cycle_req_sched()`. If less than
                                  5 were found, then we check the `ready_queue`
                                  and then we return. Remember, the
                                  `ready_queue` will always be empty on the
                                  client.

                                * For items in the `ready_queue`:

                                    * delete item from the `ready_queue`,<br />
                                      `out_id_array[] = ready_queue->id`,<br />
                                      `returned_user_ptr_array[] = ready_queue->user_ptr`,<br />
                                      `out_status_array[] = 0`

                            * Now, take each completed request and add to the
                              `job_desc` completion array. For each completed
                              scheduled request (from the timer or ready queue):

                                * `job_desc = user_ptr_array[]`,<br />
                                  `job_desc->u.req_sched.error_code = error_code_array[]`,<br />
                                  `job_desc->completed_flag = 1`

                                * add `job_desc` to
                                  `completion_queue_array[job_desc->context_id]`

                        * Now, we check the `completion_queue_array[]` for jobs
                          in the `pint_client_sm_context` context_id:

```no-highlight
ret = completion_query_context(out_id_array_p,
                               inout_count_p,
                               returned_user_ptr_array,
                               out_status_array_p,
                               context_id)
```

| Parameter                 | Becomes                                 |
| ------------------------- | --------------------------------------- |
| `out_id_array_p`          | `*out_id_array_p`                       |
| `inout_count_p`           | `*inout_count_p`                        |
| `returned_user_ptr_array` | `**returned_user_ptr_array`             |
| `out_status_array_p`      | `*out_status_array_p`                   |
| `countex_id`              | `context_id` (`pint_client_sm_context`) |

*   *   *   *   *   *   * Within `completion_query_context()`:

                            * shownext `job_desc` in
                              `completion_queue_array[context_id]`

                            * `returned_user_ptr_array[] = job_desc->job_user_ptr`
                              <===== remember, this is the `smcb`,<br />
                              `out_status_array_p[]->status_user_tag = job_desc->status_user_tag`

                            * Other `out_status_array_p[]` variables depend on
                              the job-type:

                                * What we need from BMI layer ==> JOB_BMI:

                                    * `out_status_array_p[]->error_code = job_desc->u.bmi.error_code`,<br />
                                      `out_status_array_p[]->actual_size = job_desc->u.bmi.actual_size`,<br />
                                      remove `job_desc` from time-bucket (NOTE:
                                      BMI jobs are always timed).

                                    * JOB_BMI_UNEXP:

                                        * `out_status_array_p[]->error_code = job_desc->u.bmi_unexp.info->error_code`,<br />
                                          `out_status_array_p[]->actual_size = job_desc->u.bmi_unexp.info->size`

                                    * JOB_FLOW:

                                        * remove `job_desc` from time-bucket
                                          (NOTE: flows are always timed),<br />
                                          `out_status_array_p[]->error_code = job_desc->u.flow.flow_d->error_code`,<br />
                                          `out_status_array_p[]->actual_size = job_desc->u.flow.flow_d->total_transferred`

                                    * JOB_REQ_SCHED:

                                        * `out_status_array_p[]->error_code = job_desc->u.req_sched.error_code`

                                    * JOB_TROVE:

                                        * `out_status_array_p[]->error_code = job_desc->u.trove.state`,<br />
                                          `out_status_array_p[]->actual_size =job_desc->u.trove.out_size_p`,<br />
                                          `out_status_array_p[]->vtag = job_desc->u.trove.vtag`,<br />
                                          `out_status_array_p[]->coll_id = job_desc->u.trove.fsid`,<br />
                                          `out_status_array_p[]->handle = job_desc->u.trove.handle`,<br />
                                          `out_status_array_p[]->position = job_desc->u.trove.position`,<br />
                                          `out_status_array_p[]->count = job_desc->u.trove.count`,<br />
                                          `out_status_array_p[]->type = job_desc->u.trove.type`

                                    * JOB_DEV_UNEXP:

                                        * `out_status_array_p[]->error_code = 0`,<br />
                                          `out_status_array_p[]->actual_size = job_desc->u.dev_unexp.info->size`

                                    * JOB_REQ_SCHED_TIMER:

                                        * `out_status_array_p[]->error_code = job_desc->u.req_sched.error_code`

                                    * JOB_NULL:

                                        * `out_status_array_p[]->error_code = job_desc->u.null_info.error_code`

                                    * JOB_PRECREATE_POOL:

                                        * `out_status_array_p[]->error_code = job_desc->u.precreate_pool.error_code`,<br />
                                          `out_status_array_p[]->count = job_desc->u.precreate_pool.count`,<br />
                                          `out_status_array_p[]->position = job_desc->u.precreate_pool.pool_index << 32`,<br />
                                          `out_status_array_p[]->position |= job_desc->u.precreate_pool.position`

                                    * `out_id_array_p[] = job_desc->job-id`,<br />
                                      remove `job_desc` from
                                      `completion_queue_array[context_id]`,<br />
                                      cleanup `job_desc`,<br />
                                      Return `1` if we found completed jobs.<br />
                                      Return `0` if not.

                        * Then, we walk the sendq, looking for completed sends
                          or we push things along:

```no-highlight
up = &user_ptrs[n];
test_sq(sq,
        &outids[n],
        &errs[n],
        &sizes[n],
        up,
        complete)
```

| Parameter                                                         | Becomes      |
| ----------------------------------------------------------------- | ------------ |
| `sq`                                                              | `*sq`        |
| `&outids[n]`                                                      | `*outid`     |
| `&errs[n]`                                                        | `*err`       |
| `&sizes[n]`                                                       | `*size`      |
| `up`                                                              | `**user_ptr` |
| `complete` (1 if sq is global_bmi_context and n < 5, 0 otherwise) | `complete`   |

*   *   *   *   *   *   * Within `test_sq()`:

                            * `sq.state == SQ_WAITING_USER_TEST && complete`:

                                * The send has completed, so we return the
                                  send's information.

                                    * `outid = sq->mop->op_id`,<br />
                                      `*err = 0`,<br />
                                      `*size = sq->buflist.tot_len`,<br />
                                      `*user_ptr = sq->mop->user_ptr` (holds
                                      `&js->bmi_callback_fn`),<br />
                                      remove `sq` from sendq

                            * `sq.state == SQ_WAITING_BUFFER`:

                                * Issue an `ibv_post_send`,<br />
                                  set state to `SQ_WAITING_EAGER_SEND_COMPLETION`
                                  or `SQ_WAITING_RTS_SEND_COMPLETION`,

                            * `sq.state == SQ_WAITING_RTS_DONE_BUFFER`:

                                * Issue an `ibv_post_send`,<br />
                                  set state to
                                  `SQ_WAITING_RTS_DONE_SEND_COMPLETION`

                            * `sq.state == SQ_CANCELLED && complete`:

                                * `*outid = sq->mop->op_id`,<br />
                                  `*err = -PVFS_ETIMEDOUT`,<br />
                                  `*user_ptr = sq->mop->user_ptr`,<br />
                                  remove `sq` from sendq

                        * Then, we walk the recvq, also looking for completed
                          recvs or push thing along. If `n` is already 5, then
                          all we will be doing is looking to push requests
                          along. Otherwise, we will look for completed recvs
                          AND push requests along:

```no-highlight
up = &user_ptrs[n];
test_rq(rq,
        &outids[n],
        &errs[n],
        &sizes[n],
        up,
        complete)
```

| Parameter    | Becomes      |
| ------------ | ------------ |
| `rq`         | `*rq`        |
| `&outids[n]` | `*outid`     |
| `&errs[n]`   | `*err`       |
| `&sizes[n]`  | `*size`      |
| `up`         | `**user_ptr` |
| `complete`   | `complete`   |

*   *   *   *   *   *   * Within `test_rq()`:

                            * `rq->state.recv == (RQ_EAGER_WAITING_USER_TEST || RQ_RTS_WAITING_USER_TEST) && complete`:

                                * The recv has finished and we haven't hit the
                                  5 request limit, so return the recv's
                                  information.

                                    * `*err = 0`,<br />
                                      `*size = rq->actual_len`,<br />
                                      `*outid = rq->mop->mop_id`,<br />
                                      `*user_ptr = rq->mop->user_ptr`,<br />
                                      `free(mop)`,<br />
                                      remove recv from recv_q,<br />
                                      `free(recv)`,<br />
                                      decrement connection refcount,<br />
                                      close connection (if necessary)

                            * `rq->state.recv == RQ_RTS_WAITING_CTS_BUFFER`:

                                * Send a CTS via `send_cts(rq)`.

                                * Set `rq->state.recv = RQ_RTS_WAITING_RTS_DONE | RQ_RTS_WAITING_CTS_SEND_COMPLETION | RQ_RTS_WAITING_USER_TEST`

                            * `rq->stat.recv == RQ_CANCELLED && complete`:

                                * The recv was cancelled and we haven't hit the
                                  5 request limit, so return the recv's
                                  information.

                                    * `*err = -PVFS_ETIMEDOUT`,<br />
                                      `*outid = rq->mop->op_id`,<br />
                                      `*user_ptr = rq->mop->user_ptr`,<br />
                                      `free(mop)`,<br />
                                      remove recv from recv_q,<br />
                                      `free(rq)`,<br />
                                      decrement connection refcount,<br />
                                      close_connection (if necessary)

                        * If there was no activity on the completion queue AND
                          no completions on the send or recv queues, then we
                          call `ib_block_for_activity()`, where we poll the nic
                          up to 10ms. If any activity is found within those
                          10ms, then we go through this entire process again.
                          Otherwise, we return from `BMI_ib_testcontext()` with
                          `outcount` = the number of completed requests found on
                          the combined send and recv queues. We return a zero
                          value IFF no requests completed and no activity.
                          Otherwise, we return a non-zero value.

                    * Upon return to `BMI_testcontext`, we return to its calling
                      function (`bmi_thread_function`) with a ZERO return value.

                        * Back to `bmi_thread_function()`. If any IB requests
                          were completed, then we call each request's callback
                          function. In the case of BMI recv and send calls, the
                          callback function is always the same,
                          `bmi_thread_mgr_callback`. In the case where BMI recv
                          and send calls are executed by a FLOW, the callback
                          function varies, a topic for another day.

```no-highlight
bmi_thread_mgr_callback(job_desc,
                        size,
                        error_code)
```

| Parameter    | Becomes              |
| ------------ | -------------------- |
| `job_desc`   | `job_desc *tmp_desc` |
| `size`       | `actual_size`        |
| `error_code` | `error_code`         |

*   *   *   *   *   *   * Within `bmi_thread_mgr_callback()`:

                            * `tmp_desc->u.bmi.error_code = error_code`,<br />
                              `tmp_desc->u.bmi.actual_size = actual_size`,<br />
                              `tmp_desc->completed_flag = 1`,<br />
                              add `tmp_desc` to
                              `completion_queue_array[tmp_desc->context_id`
                              <== `pint_sm_client_context]`

                        * Return `NULL` to calling function,
                          `PINT_thread_mgr_bmi_push(10)`<br />
                          Return back to `do_one_work_cycle_all(10)`.

                        * In `do_one_work_cycle_all()`, we have now pushed along
                          BMI sends and recvs and FLOWS, and any completed BMI
                          calls have been put in the
                          `completion_queue_array[pint_sm_client_context]` list.
                          So, now we check for dev-unexp requests, i.e.,
                          requests coming from the kernel VFS:

                            * `PINT_thread_mgr_dev_push(10)`:

                                * sets `thread_mgr_test_timeout = 10`,<br />
                                  calls `dev_thread_function(NULL)`

                                * `dev_thread_function(void *ptr)`:

                                    * calls `PINT_dev_test_unexpected()`:

```no-highlight
ret = PINT_dev_test_unexpected(incount,
                               &outcount,
                               stat_dev_unexp_array,
                               timeout)
```

| Parameter                                | Becomes         |
| ---------------------------------------- | --------------- |
| `incount`                                | `incount`       |
| `&outcount`                              | `*outcount`     |
| `stat_dev_unexp_array`                   | `*info_array`   |
| `timeout = thread_mgr_test_timeout = 10` | `max_idle_time` |

*   *   *   *   *   *   *   *   *   * Within `PINT_dev_test_unexpected()`:

                                        * We loop until we have reached the
                                          `incount` value or the device is
                                          empty:

                                            * If we have an idle time, then we
                                              call poll on the device with the
                                              given idle time value. Otherwise,
                                              we do a direct read on the device.

                                            * With `max_idle_time` value:

                                                * We re-execute poll (from a
                                                  loop) IFF poll finished with
                                                  EINTR. Otherwise, we only
                                                  excute poll once, in which
                                                  case the return value tells us
                                                  if there is a waiting request
                                                  or the device is empty. If the
                                                  device is empty, we don't know
                                                  this until `max_idle_time` has
                                                  passed.

                                                    * `poll(&pfd, 1, max_idle_time)`

                                                * If the device is empty, we
                                                  return to
                                                  `dev_thread_function()` with
                                                  return `0`, if no requests
                                                  found and return `1` if any
                                                  requests were found.

                                                * If there is a waiting request
                                                  but the poll returned an
                                                  error, then try again.
                                                  Otherwise, read the request
                                                  from the device.

                                            * Without `max_idle_time value`:

                                                * Read the request into a
                                                  buffer. Make some checks.

                                                * `info_array[*outcount].size` =
                                                  \# of bytes read,
                                                  `info_array[*outcount].buffer`
                                                  = `(void *)buffer` from read,
                                                  `info_array[*outcount].tag` =
                                                  tag value from read

                                                * If there is a trailer, we
                                                  issue another read, putting
                                                  the `trailer_buf` and the
                                                  `trailer_size` into the buffer
                                                  from the first read.

                                                * increment `*outcount`

                                        * end-loop, return `1` if requests
                                          found.<br />
                                          return `0` if no requests.

                                    * end `PINT_dev_test_unexpected`.

                                    * For each request returned from the VFS:

                                        * Call
                                          `dev_unexp_fn(&stat_dev_unexp_array[])`

                                            * `dev_unexp_fn` is defined in
                                              `job_dev_unexp()` in job.c to be
                                              `dev_thread_mgr_unexp_handler()`.

                                            * `dev_thread_mgr_unexp_handler(struct PINT_dev_unexp_info *unexp)`

                                                * Get a `job_desc` from the
                                                  `dev_unexp_queue`.

                                                * If `job_desc->completed_flag`
                                                  is zero:

                                                    * remove `job_desc` from
                                                      `dev_unexp_queue`,<br />
                                                      set
                                                      `job_desc->u.dev_unexp.info = *unexp`
                                                      <== this is the VFS
                                                      request,<br />
                                                      `job_desc->completed_flag`
                                                      is set to 1,<br />
                                                      add `job_desc` to
                                                      `completion_queue_array[job_desc->context_id]`,
                                                       where `context_id` is
                                                       `pint_sm_client_context`.

                                        * Decrement `dev_unexp_count`

                                    * end-for-loop.

                                * end `dev_thread_function`.

                            * end `PINT_thread_mgr_dev_push`.

                            * If NOTHING was found in BMI or the VFS, then we
                              go to sleep for `idle_time_ms` IFF `idle_time_ms`
                              is > 0.

                        * end `do-one-work-cycle-all()`

                        * At this point, we have checked BMI and the VFS. Now,
                          let's see if anything completed.

```no-highlight
ret = completion_query_context(out_id_array_p,
                               inout_count_p,
                               returned_user_ptr_array,
                               out_status_array_p,
                               context_id)
```

| Parameter                                 | Becomes                            |
| ----------------------------------------- | ---------------------------------- |
| `out_id_array_p`                          | `job_id_t *out_id_array_p`         |
| `inout_count_p`                           | `int *inout_count_p`               |
| `returned_user_ptr_array`                 | `void **returned_user_ptr_array`   |
| `out_status_array_p`                      | `job_status_s *out_status_array_p` |
| `context_id` <== `pint_sm_client_context` | `job_context_id context_id`        |

*   *   *   *   *   *   * Within `completion_query_context()`:

                            * Again, we check the
                              `completion_queue_array[pint_sm_clinet_context]`
                              for completed jobs. We set
                              `returned_user_ptr_array[]`,
                              `out_status_array_p[]`, `out_id_array_[]`

                            * Remove `job_desc` from `completion_queue_array`,<br />
                              clean up `job_desc`,<br />
                              return `1` if any jobs found,<br />
                              else return `0`.

                        * end completion_query_context

                        * If we found completed jobs, return `1`.

                        * Finally, if we still have not found anything AND
                          haven't exhausted the `timeout_ms` value, then recheck
                          BMI and the VFS. Otherwise, return `0` with
                          `*inout_count_p = 0`.

            * end `job_testcontext()`.

            * Since `job_testcontext()` may have resulted in completed BMI jobs
              or VFS requests from the kernel, we must see if we can move along
              their corresponding state machines.

            * For each completed job or VFS request:

                * The `smcb` is the `user_ptr` from the `job_desc`,
                  and `job_status` is the `out_status_array`

                * Call `PINT_state_machine_continue(smcb, &job_status_array[])`

                    * Call `PINT_state_machine_next(smcb, job_status)`

                        * Loop through state machine until `TERMINATE` or
                          `DEFERRED`

                    * end `PINT_state_machine_next`

                    * If `TERMINATE`, then call
                      `PINT_state_machine_terminate(smcb, r)`,
                      which puts the `smcb` on the `s_completion_list[]`

                * end `PINT_state_machine_continue()`

            * end-for

            * Now, recheck the `s_completion_list[]` for terminated state
              machines:

```no-highlight
completion_list_retrieve_any_completed(op_id_array,
                                       user_ptr_array,
                                       error_code_array,
                                       limit,
                                       op_count)
```

| Parameter          | Becomes                       |
| ------------------ | ----------------------------- |
| `op_id_array`      | `PVFS_sys_op_id *op_id_array` |
| `user_ptr_array`   | `void **user_ptr_array`       |
| `error_code_array` | `int *error_code_array`       |
| `limit`            | `int limit`                   |
| `op_count`         | `int *out_count`              |

*   *   *   * Within `completion_list_retrieve_any_completed()`:

                * For each `smcb` in `s_completion_list[]`:

                    * `op_id_array[] = sm_p->sys_op_id`,<br />
                      `error_code_array[] = sm_p->error_code`,<br />
                      `user_ptr_array[] = sm_p->user_ptr` <== this pointer
                      contains a reference to a VFS request,<br />
                      cleanup `s_completion_list[]` and `smcb`.

                * end-for

                * Set `*out_count` to the number of terminated smcbs in the
                  returned arrays.

            * end `completion_list_retrieve_any_completed()`.

            * Return from `PINT_client_state_machine_testany` with terminated
              state machines, i.e., completed VFS requests.

                * `op_id_array[]` = Request OP,<br />
                  `user_ptr_array[]` = VFS request,<br />
                  `error_code_array[]` = status of the request,<br />
                  `op_count` = # of completed requests

        * end `PINT_client_state_machine_testany`

        * Return from `PVFS_sys_testany` with `op_id_array`, `user_ptr_array`,
          `error_code_array`, and `op_count`.

        * For each VFS request returned:

            * If `vfs_request->is_dev_unexp` is true, then the `vfs_request` is
              a NEW request from the kernel. Otherwise, the `vfs_request` is a
              completed request. We handle each case separately.

            * NEW:

                * `handle_unexp_vfs_request(vfs-request)`:

                    * `vfs_request->in_upcall = vfs_request->info.buffer` <==
                      remember, this is the data from the read on the VFS
                      device. Ensure that the request is not already on the
                      `s_ops_in_progress_table`,<br />
                      `vfs_request->num_ops = 1`,<br />
                      `vfs_request->num_incomplete_ops = 1`,<br />
                      `vfs-request->op_ids = NULL`

                    * Depending on the `vfs_request->in_upcall.type`, we perform
                      different functions. `in_upcall.type` is the operation
                      requested by the VFS, for example, `PVFS_VFS_OP_GETATTR`
                      is a getattr request. If the function returns a zero
                      return value:

                        * `vfs_request->is_dev_unexp = 0`,<br />
                          add the request to the `s_ops_in_progress_table`,
                          where key is `vfs_request->info.tag`.

                    * Return `0`

                * end `handle_unexp_vfs_request`

                * Example of posting `PVFS_VFS_OP_GETATTR`,
                  `post_getattr_request(*vfs_request)`:

                    * Fill hints from `vfs_request`,<br />
                      Create/lookup credentials refn hold the filesystem id and
                      handle for this request and is populated from
                      `vfs_request->in_upcall.req.getattr.refn`.

                    * Call `PVFS_isys_getattr()`:

```no-highlight
PVFS_isys_getattr(refn,
                  vfs_request->in_upcall.req.getattr.mask,
                  credential,
                  &vfs_request->response.getattr,
                  &vfs_request->op_id,
                  hints,
                  (void *)vfs_request)
```

| Parameter                                 | Becomes                             |
| ----------------------------------------- | ----------------------------------- |
| `refn`                                    | `PVFS_object_ref ref`               |
| `vfs_request->in_upcall.req.getattr.mask` | `uint32_t attrmask`                 |
| `credential`                              | `const PVFS_credential *credential` |
| `&vfs_request->response.getattr`          | `PVFS_sysresp_getattr *resp_p`      |
| `&vfs_request->op_id`                     | `PVFS_sys_op_id *op_id`             |
| `hints`                                   | `PVFS_hint hints`                   |
| `(void *)vfs_request`                     | `void *user_ptr`                    |

*   *   *   *   *   * Within `PVFS_isys_getattr()`:

                        * `vfs_request->op_id` becomes the system-generated
                          `sm_p->sys_op_id`,<br />
                          The `user_ptr` holds a reference to the `vfs_request`,<br />
                          which is used to re-access the `vfs_request` once the
                          state machine that processes the getattr request
                          terminates. See above.

                * Goto next request

            * end NEW

            * COMPLETED:

                * `vfs_request->num_incomplete_ops--`,<br />
                  remove `vfs_request` from `s_ops_in_progress_table`,<br />
                  setup downcall structure, which is returned to the VFS:

```no-highlight
package_downcall_members(vfs_request,
                         &error_code_array[])
```

| Parameter             | Becomes        |
| --------------------- | -------------- |
| `vfs_request`         | `*vfs_request` |
| `&error_code_array[]` | `*error_code`  |

*   *   *   *   * Within `package_downcall_members()`:

                    * We call a different function depending on the
                      `in_upcall.type`,<br />
                      `vfs_request->out_downcall.status = *error_code`,<br />
                      `vfs_request->out_downcall.type = vfs_request->in_upcall.type`,<br />
                      Example:

                        * `type = PVFS2_VFS_OP_GETATTR`, only process if
                          `*error_code` IS zero.<br />
                          `vfs_request->out_downcall.resp.getattr.attributes = vfs_request->response.getattr.attr`,<br />
                          if (symlink):

                            * `vfs_request->out_downcall.resp.getattr.link_target = vfs_request->response.getattr.attr.link_target`

            * end COMPLETED

            * Write the response to the request on the `/dev/pvfs2-rq` device.

                * `write_downcall(vfs_request)`

                    * `buffer_list[0] = &vfs_request->out_downcall`,<br />
                      `size_list[0] = sizeof(pvfs2_downcall_t)`,<br />
                      `list_size = 1,`<br />
                      `total_size = sizeof(pvfs2_downcall_t)`<br />

                    * Call `write_device_response()`:

```no-highlight
write_device_response(buffer_list,
                      size_list,
                      list_size,
                      total_size,
                      vfs_request->info.tag,
                      &vfs_request->op_id,
                      &vfs_request->jstat,
                      s_client_dev_context)
```

| Parameter               | Becomes                  |
| ----------------------- | ------------------------ |
| `buffer_list`           | `void *buffer_list`      |
| `size_list`             | `int *size_list`         |
| `list_size`             | `int list_size`          |
| `total_size`            | `int total_size`         |
| `vfs_request->info.tag` | `PVFS_id_gen_t tag`      |
| `&vfs_request->op_id`   | `job_id_t *job_id`       |
| `&vfs_request->jstat`   | `job_status_s *jstat`    |
| `s_client_dev_context`  | `job_context_id context` |

*   *   *   *   *   * Within `write_device_response()`:

                        * Call `job_dev_write_list()`:

```no-highlight
job_dev_write_list(buffer_list,
                   size_list,
                   list_size,
                   total_size,
                   tag,
                   PINT_DEV_EXT_ALLOC,
                   NULL,
                   0,
                   jstat,
                   job_id,
                   context)
```

| Parameter            | Becomes                                 |
| -------------------- | --------------------------------------- |
| `buffer_list`        | `void **buffer_list`                    |
| `size_list`          | `int *size_list`                        |
| `list_size`          | `int list_count`                        |
| `total_size`         | `int total_size`                        |
| `tag`                | `PVFS_id_gen_t tag`                     |
| `PINT_DEV_EXT_ALLOC` | `enum PINT_dev_buffer_type buffer_type` |
| `NULL`               | `void *user_ptr`                        |
| `0`                  | `job_aint status_user_tag`              |
| `jstat`              | `job_status_s *out_status_p`            |
| `job_id`             | `job_id_t *id`                          |
| `context`            | `job_context_id context_id`             |

*   *   *   *   *   *   * Within `job_dev_write_list()`:

                            * Call `PINT_dev_write_list()`:

```no-highlight
PINT_dev_write_list(buffer_list,
                    size_list,
                    list_count,
                    total_size,
                    buffer_type,
                    tag)
```

| Parameter     | Becomes                                 |
| ------------- | --------------------------------------- |
| `buffer_list` | `void **buffer_list`                    |
| `size_list`   | `int *size_list`                        |
| `list_count`  | `int list_count`                        |
| `total_size`  | `int total_size`                        |
| `buffer_type` | `enum PINT_dev_buffer_type buffer_type` |
| `tag`         | `PVFS_id_gen_t tag`                     |

*   *   *   *   *   *   *   * Within `PINT_dev_write_list()`:

                                * Populate `struct iovec io_array[5]` where:<br />
                                  `io_array[0]` is protocol version,<br />
                                  `io_array[1]` is pdev magic number,<br />
                                  `io_array[2]` is tag,<br />
                                  `io_array[3]` is `buffer_list[0]`

                                * `io_count` is 1

                                * `writev(pdev_fd ,io_array ,io_count)`

                                * Return `0`, if correct number of bytes were
                                  written

                                * Return `-(PVFS_EIO | PVFS_ERROR_DEV)`,
                                  otherwise.

                            * end `PINT-dev_write_list()`

                            * Return `0`:<br />
                              `out_status_p->error-code = 0`,<br />
                              `out_status_p->status_user_tag = status_user_tag`,<br />
                              `out_status_p->actual_size = total_size`

                            * Return `!0`:<br />
                              `out_status_p->error-code = ret`,<br />
                              `out_status_p->actual_size = total_size`

                            * Return `1`:<br />
                              This code always returns one, indication that
                              the job completed immediately.

                        * end `job_dev_write_list()`

                        * Return `1`

                    * end `write_device_response()`

                    * Return `1`

                * end `write_downcall()`

                * Now, we repost an initialized `vfs_request` to the job system:

```no-highlight
repost_unexp_vfs_request(vfs_request,
                         "normal_completion")
```

| Parameter             | Becomes                        |
| --------------------- | ------------------------------ |
| `vfs_request`         | `vfs_request_t *vfs_requets`   |
| `"normal completion"` | `char *completion_handle_desc` |

*   *   *   *   * Within `repost_unexp_vfs_request()`:

                    * Call `PINT_dev_release_unexpected()`:

```no-highlight
PINT_dev_release_unexpected(&vfs_request->info)
```

| Parameter            | Becomes                            |
| -------------------- | ---------------------------------- |
| `&vfs_request->info` | `struct PINT_dev_unexp_info *info` |

*   *   *   *   *   * Within `PINT_dev_release_unexpected()`:

                        * frees `info->buffer`,
                          initialize `info` to all zeros

                    * end `PINT_dev_release_unexpected()`

                    * Call `PINT_sys_release()`:

```no-highlight
PINT_sys_release(vfs_request->op_id)
```

| Parameter            | Becomes                |
| -------------------- | ---------------------- |
| `vfs_request->op_id` | `PVFS_sys_op_id op_id` |

*   *   *   *   *   * Within `PINT_sys_release()`:

                        * `smcb = PINT_id_gen_safe_lookup(op_id)`,<br />
                          if `NULL` return,<br />
                          Otherwise, unregister the `op_id` and release `smcb`
                          resources

                    * end `PINT_sys_release()`

                    * Free `hints`,<br />
                      Initialize `vfs_request` to zeros,<br />
                      `vfs_request->is_dev_unexp = 1`

                    * Put `vfs_request` back in the job system as a
                      `PVFS_DEV_UNEXPECTED` operation:

```no-highlight
PINT_sys_dev_unexp(&vfs_request->info,
                   &vfs-request->jstat,
                   &vfs_request->op_id,
                   vfs_request)
```

*   *   *   *   * end `repost_unexp_vfs_request()`

        * end-for each `vfs_request` returned from the job system
