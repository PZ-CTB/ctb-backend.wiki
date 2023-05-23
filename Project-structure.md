# Structure of directories:
![Project structure](https://user-images.githubusercontent.com/55256488/229650473-e900ed35-f78f-42ab-ad59-aedd6ad38eba.png)

# Directory content
```
.                           # Main directory
├── res                     # Resources of application
│   ├── datasets            # Initial model training data
│   └── schemas             # Json-Schema's of queries
├── src                     # Source code
│   ├── model               # Source code of model modules
│   │   └── datasets        # Submodule for data loading
│   └── server              # Source code of server modules
│       ├── auth            # Submodule for authorization
│       ├── database        # Submodule for database
│       ├── static          # Static files
│       ├── stock_market    # Submodule for charts
│       └── wallet          # Submodule for wallet
└── tests                   # Source code of tests
    └── server              # Module with tests         
```

# Source files dependencies:  
![Python sources structure](https://github.com/PZ-CTB/ctb-backend/assets/57150661/0ac1f743-cc23-4142-b031-c5328f984bfa)
