# Datasource Resource Handler

The following endpoints are available;
    // Health??
    {Method: "GET", Fn: Health, Pattern: MustCompile(`^/$`)},

    // Projects API
    {Method: "GET", Fn: handler.ListProjects, Pattern: MustCompile(`^_$`)},
    {Method: "GET", Fn: handler.GetProject, Pattern: MustCompile(`^(` + projectRegexName + `)$`)},
    {Method: "PUT", Fn: handler.UpdateProject, Pattern: MustCompile(`^(` + projectRegexName + `)$`)},
    {Method: "DELETE", Fn: handler.DeleteProject, Pattern: MustCompile(`^(` + projectRegexName + `)$`)},
    {Method: "POST", Fn: handler.RenameProject, Pattern: MustCompile(`^(` + projectRegexName + `)$`)},

    // Subsystems API
    {Method: "GET", Fn: handler.ListSubsystems, Pattern: MustCompile(`^(` + projectRegexName + `)/_$`)},
    {Method: "GET", Fn: handler.GetSubsystem, Pattern: MustCompile(`^(` + projectRegexName + `)/(` + subsystemRegexName + `)$`)},
    {Method: "PUT", Fn: handler.UpdateSubsystem, Pattern: MustCompile(`^(` + projectRegexName + `)/(` + subsystemRegexName + `)$`)},
    {Method: "DELETE", Fn: handler.DeleteSubsystem, Pattern: MustCompile(`^(` + projectRegexName + `)/(` + subsystemRegexName + `)$`)},
    {Method: "POST", Fn: handler.RenameSubsystem, Pattern: MustCompile(`^(` + projectRegexName + `)/(` + subsystemRegexName + `)$`)},

    // Datapoint API
    {Method: "GET", Fn: handler.ListDatapoints, Pattern: MustCompile(`^(` + projectRegexName + `)/(` + subsystemRegexName + `)/_$`)},
    {Method: "GET", Fn: handler.GetDatapoint, Pattern: MustCompile(`^(` + projectRegexName + `)/(` + subsystemRegexName + `)/(` + datapointRegexName + `)$`)},
    {Method: "PUT", Fn: handler.UpdateDatapoint, Pattern: MustCompile(`^(` + projectRegexName + `)/(` + subsystemRegexName + `)/(` + datapointRegexName + `)$`)},
    {Method: "DELETE", Fn: handler.DeleteDatapoint, Pattern: MustCompile(`^(` + projectRegexName + `)/(` + subsystemRegexName + `)/(` + datapointRegexName + `)$`)},
    {Method: "POST", Fn: handler.RenameDatapoint, Pattern: MustCompile(`^(` + projectRegexName + `)/(` + subsystemRegexName + `)/(` + datapointRegexName + `)$`)},

    // Import API
    {Method: "POST", Fn: handler.ImportLink2WebFvc1, Pattern: MustCompile(`^/_import/fvc1$`)},
    {Method: "POST", Fn: handler.ImportTtnv3App, Pattern: MustCompile(`^/_import/ttnv3$`)},

    // Limits API
    {Method: "GET", Fn: handler.CurrentLimits, Pattern: MustCompile(`^_limits/current$`)},

    // Plans API
    {Method: "GET", Fn: handler.ListPlans, Pattern: MustCompile(`^_plans$`)},
    {Method: "POST", Fn: handler.CheckOut, Pattern: MustCompile(`^_plans/checkout$`)},
    {Method: "POST", Fn: handler.CheckOutSuccess, Pattern: MustCompile(`^_checkout/success$`)},
    {Method: "POST", Fn: handler.CheckOutCancelled, Pattern: MustCompile(`^_checkout/cancelled$`)},

    // Organizations API
    {Method: "GET", Fn: handler.GetOrganization, Pattern: MustCompile(`^_organization$`)},

## Timeseries Update API
Method: "PUT"
URL: _timeseries/[projectName]/[subsystemName]/[datapointName]
Body: { "ts": "20220723T14:15:16.012Z", "value": 123.45 }
