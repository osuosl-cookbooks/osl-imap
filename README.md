osl-imap Cookbook
=================
A wrapper cookbook providing IMAP capabilities for the Open Source Lab.

Requirements
------------

#### Platforms
- AlmaLinux 8
- AlmaLinux 9
- AlmaLinux 10

## TLS logging

Dovecot's login lines in the mail log include the TLS version and cipher of the
connection (`login_log_format_elements` includes `%k`).

## Resources

- [osl_imap_dovecot](documentation/osl_imap_dovecot.md)

Contributing
------------

1. Fork the repository on Github
2. Create a named feature branch (like `username/add_component_x`)
3. Write tests for your change
4. Write your change
5. Run the tests, ensuring they all pass
6. Submit a Pull Request using Github

License and Authors
-------------------
- Author:: Oregon State University <chef@osuosl.org>

```text
Copyright:: 2018, Oregon State University

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
