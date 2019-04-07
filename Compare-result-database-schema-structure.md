```js
{
        normalInsTakenTime: {
            type: Number,
            required: true
        },
        computerControledInsTakenTime: {
            type: Number,
            required: true
        },
        refCIns: {
            type: String,
            required: true
        },
        refResult: String,
        time: {
            left: {
                type: Number,
                required: true,
                minimum: 1
            },
            straight: {
                type: Number,
                required: true,
                minimum: 1
            },
            right: {
                type: Number,
                required: true,
                minimum: 1
            },
            car: {
                type: Number,
                required: true,
                minimum: 1
            },
            lights: {
                horizontal: {
                    left: {
                        type: Number,
                        required: true,
                        minimum: 1
                    },
                    straight: {
                        type: Number,
                        required: true,
                        minimum: 1
                    },
                    right: {
                        type: Number,
                        required: true,
                        minimum: 1
                    }
                },
                verticle: {
                    left: {
                        type: Number,
                        required: true,
                        minimum: 1
                    },
                    straight: {
                        type: Number,
                        required: true,
                        minimum: 1
                    },
                    right: {
                        type: Number,
                        required: true,
                        minimum: 1
                    }
                }
            }
        }
}
```