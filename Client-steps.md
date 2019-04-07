1. GET `/operate/current` and save returned data as `operate`
2. GET `/compare/:id`, id = `operate[output][refCompare]` and save returned data as `compare`
3. GET `/normal/:id`, id = `compare[_id]`