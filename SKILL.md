# Kaggle GPU Batch Jobs

## Package the dataset correctly

- Zip the model and weight files so the files sit at the root of the archive, with no extra folder level inside the zip.

- Check the layout after you build the archive by listing its contents and confirming each expected file path appears exactly once.

- Keep a second copy of large weight sets outside Kaggle, so a failed upload never forces a fresh download from scratch.

- Record the dataset version you mounted, because a later run must mount the same version to reproduce the result.

## Dispatch and poll the kernel

- Read the Kaggle API documentation before you dispatch, and use kernel status and output calls to follow the run.

- Treat a dataset mount as slow by default, because observed load times ranged from 23 seconds to over one hour for the same kind of dataset.

- Poll a long running job about every 20 minutes, and keep the polling loop alive for the whole queue plus run time, because a background watcher that times out leaves a running job unobserved.

- Treat a queue wait past about 40 minutes at peak time as a signal to check the fallback, not as proof the job failed.

## Verify the output and fall back

- Read the kernel log for the completion marker and the output file size before you call the job done.

- Check that every processing step wrote its expected file, because a script that reports success without checking its outputs once hid a real failure.

- Compare the output size and dimensions against the input before you deliver it, and rerun the failed step rather than the whole job when only one step failed.

- Fall back to CPU processing only after the Kaggle queue has timed out, and report the queue time, the processing time, and the final output size so the next run can plan around them.

## Alternatives for better results

- Split a large batch into smaller jobs when one job risks hitting the session limit, so a timeout loses only part of the work.

- Run a small smoke job first when the dataset layout changed, because a cheap failure beats a long queue wait.

- Prefer the GPU route for batch generation and keep CPU for single items, because the observed gap between GPU and CPU processing was large.
