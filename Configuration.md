## init

You can customize the structure of your projects by defining it into `clencli` config.

```
init:
  types:
    - type: basic # clencli will always execute basic init
      name: default # name of initialization, allow user to name different configs, will always execute init with name default
      enabled: true # allow to keep the configuration but disable it in any moment
      files: 
        - file:
            path: docs
            state: directory # to create a directory
        - file:
            path: a/b/c/d/e/f/g/h # to create nested directories
            state: directory
        - file: 
            src: /tmp/CODE_OF_CONDUCT.md # to copy a file locally
            dest: CODE_OF_CONDUCT.md
            state: file
        - file:
            src: https://raw.githubusercontent.com/valter-silva-au/company-master-template/main/LICENSE # to copy a file remotelly
            dest: LICENSE
            state: file
        - file:
            src: https://raw.githubusercontent.com/valter-silva-au/company-master-template/919a814bc44fa86a72a004fa99f2319a84838790/readme.tmpl # possible to use versioning capabilities such as commits, or tags
            dest: clencli/readme.tmpl
            state: file
        - file:
            src: https://raw.githubusercontent.com/valter-silva-au/company-master-template/ec22acd40123b413e05751b92c07d8fc244ea282/readme.yaml
            dest: clencli/readme.yaml
            state: file
```

You can combine different project types into `init` definition:

```
init:
  types:
    - type: terraform # https://www.hashicorp.com/resources/a-practitioner-s-guide-to-using-hashicorp-terraform-cloud-with-github
      name: default
      enabled: true
      files:
        - file:
            src: https://raw.githubusercontent.com/hashicorp/learn-terraform-modules/master/main.tf
            dest: main.tf
            state: file
        - file:
            src: https://raw.githubusercontent.com/hashicorp/learn-terraform-modules/master/outputs.tf
            dest: outputs.tf
            state: file
        - file:
            src: https://raw.githubusercontent.com/hashicorp/learn-terraform-modules/master/variables.tf
            dest: variables.tf
            state: file
        - file:
            src: https://raw.githubusercontent.com/hashicorp/learn-terraform-modules/master/.gitignore
            dest: .gitignore
            state: file
```

## unsplash

1. Register as a developer at [unsplash][https://unsplash.com/documentation#creating-a-developer-account]
2. Create a new application as `demo`

Copy `Access key` and `Secret key` into your `clencli` config, usually at `$HOME/.clencli.yaml`:

```
unsplash:
  access_key: "XXX"
  secret_key: "XXX"
```

Now, commands can use `unsplash` to download photos, such as `clencli unsplash` or `clencli render` for example.