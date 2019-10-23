Basic procedure looks like:

`RunProcedure(int32 NumIterations, TArray<FTransform>& Transforms)`
`{`
	`TArray<FTransform> ResultTransforms;`

	`for (int32 Index = 0; Index < NumIterations; Index++)`
		`for (FTransform Transf : Transforms)`
		`{`
			`FTransform ProcTransf;`
			`FTransform NewTransf = Transf * ProcTransf;`
			`ResultTransforms.Add(NewTransf);`
		`}`

	`Transforms = ResultTransforms;`
`}`