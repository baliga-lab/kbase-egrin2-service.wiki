See [Development Guidelines](Development-Guidelines-for-the-EGRIN2-Service-Module) for general guidelines for maintenance and development of this service.


## The Service Interface

```
  /* Subject to change */
    typedef string job_id;
    typedef structure {
        string name;
        list<string> data;
    } SetEnrichmentSet;

    /*
    The parameters to run an ensemble.
    organism - a KEGG code specifying the organism
    ratios   - gene expressions in tab separated format
    num_runs - number of runs
    */
    typedef structure {
	      string organism;
	      string ratios;
	      int num_runs;
        int min_cols;
        string block_defs;
        string inclusion_block_defs;
        string exclusion_block_defs;
        string pipeline;
        list<SetEnrichmentSet> setenrichment_sets;

        string target_ws;
        string result_name;
    } EnsembleParams;

    funcdef run_ensemble(EnsembleParams params) returns (job_id jobid);
```

The interface is kept as simple as possible - it specifies the organism, the gene expressions as well as configuration information. It returns a job id that can be used within the UserAndJobState interface.

## Dependencies

The EGRIN2 service greatly relies on cmonkey2 and egrin2-tools for its functionality and therefore requires that these tools are installed in the environment that the service is run on.

For further information about these tools and their installation and usage, please refer to their respective repositories:

https://github.com/baliga-lab/cmonkey2

https://github.com/baliga-lab/egrin2-tools

These dependencies are needed on the AWE clients since they will invoke them through the workflow templates

## Usage

Currently, the only piece of data the user is required to submit is the gene expression information
which is submitted as a text string in tab separated CSV.
The additional information tells EGRIN2 how to interpret and run the ensemble and where to place the
information.

The result is stored in an EnsembleResult object with the specified name in the specified target workspace.


## Architecture and Design Concepts

The EGRIN2 Service makes heavy use of the Shock and AWE service infrastructure to offload the mostly very compute-intensive work. The service does this by generating an AWE template on the fly, storing information in Shock and submitting the job and required data to the AWE server.

Input and output data is passed around using the Shock storage system, by specifying Shock references.

Stages:

  1. Split into sub runs
  2. Run the sub runs
  3. Process and combine the sub run results

### Stage 0 - Creating the job:

The service relies on the UserandJobState service to communicate the job status to clients. After creating the initial job, control is delegated to an AWE workflow. 

### Stage 1 - Split into sub runs:

While the user submits a complete gene expression set and organism information to the service, the service is responsible for setting up the entire information to run the ensemble.
The first step in an ensemble run is splitting the input into a fixed, user-defined number of cmonkey2 runs.

### Stage 2 - Run sub runs

The parameterized runs that were defined in Stage 1, are performed on parallel AWE client instances.

### Stage 3 - Process and combine run results

After State 2 has successfully finished, the assembly step processes and combines the run results and stores them into the user's workspace.