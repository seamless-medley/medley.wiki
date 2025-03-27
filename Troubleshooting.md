# Troubleshooting

This page is for troubleshooting issues with the Medley. If you have a problem, please check this page first to see if it has already been addressed.

## Table of contents
- [Installation Issues](#installation-issues)



## Installation Issues
### AVX Unavailable Error on MongoDB
If you encounter an error message indicating that AVX is unavailable when trying to run MongoDB, it may be due to your CPU not supporting AVX instructions. This can happen on older CPUs or certain virtual machines.
To resolve this issue, you can try the following steps:

1. **Replace mongo image**: Use modified MongoDB images that do not require AVX instructions: `l33tlamer/mongodb-without-avx`
```yaml
mongo:
    image: l33tlamer/mongodb-without-avx
    restart: always
    environment:
      MONGO_INITDB_ROOT_USERNAME: root
      MONGO_INITDB_ROOT_PASSWORD: example
```

### Cannot use `/medley rescan` command due to `This command is for the owners only`
If you are unable to use the `/medley rescan` command and receive the error message `This command is for the owners only`, it may be due to the fact that you are not an owner of the Medley instance. Only owners have permission to use this command.
To resolve this issue, you can try the following steps:
1. **Check configuration**: Check the configuration file to see if your user ID is listed as an owner.
```yaml
automatons:
  medley:
    # ... other configuration options
    owners:
      - 'YOUR_DISCORD_USER_ID'
