## The Service Interface

```
  /* Subject to change*/
  typedef structure {
    string organism;
    string ratios;
    int num_runs;
    string config;
  } EnsembleParams;

  funcdef run_ensemble(EnsembleParams params) returns (job_id jobid);
```

The interface is kept as simple as possible - it specifies the organism, the gene expressions as well as configuration information. It returns a job id that can be used within the UserAndJobState interface.

