See [Development Guidelines](Development-Guidelines-for-the-EGRIN2-Service-Module) for general guidelines for maintenance and development of this service.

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

## Architecture and Design Concepts

The EGRIN2 Service makes heavy use of the Shock and AWE service infrastructure to offload the mostly very compute-intensive work.

Stages:

  1. Split into sub runs
  2. Run the sub runs
  3. Process the sub results
  4. Combine the sub results

### Stage 0 - Creating the job:

The service relies on the UserandJobState service to communicate the job status to clients. After creating the initial job, control is delegated to an AWE workflow. The service does this by generating an AWE template, storing information in Shock and submitting the job and required data to the AWE server.

### State 1 - Split into sub runs:

While the user submits a complete gene expression set and organism information to the service, the service is responsible for setting up the entire information to run the ensemble.
One of the most important steps is 


