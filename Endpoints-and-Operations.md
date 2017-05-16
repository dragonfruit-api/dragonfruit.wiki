Dragonfruit's API endpoints follow the pattern of `/type/{id}/subtype/{sub_id}/subtype2/{subtype2_id}...`.  The root type and endpoint route is specified when the command line is run, while subtypes are named after the field in the sample data they come from.  That sounds confusing so here's an example:

Sample data:
`
{
    "id":123,
    "branch":[

    ]
}
`
