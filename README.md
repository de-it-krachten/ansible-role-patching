[![CI](https://github.com/de-it-krachten/ansible-role-patching/workflows/CI/badge.svg?event=push)](https://github.com/de-it-krachten/ansible-role-patching/actions?query=workflow%3ACI)


# ansible-role-patching

Role for platform agnostic patching



## Dependencies

#### Roles
None

#### Collections
- ansible.windows

## Platforms

Supported platforms

- Red Hat Enterprise Linux 8<sup>1</sup>
- Red Hat Enterprise Linux 9<sup>1</sup>
- Red Hat Enterprise Linux 10<sup>1</sup>
- RockyLinux 8
- RockyLinux 9
- RockyLinux 10
- OracleLinux 8
- OracleLinux 9
- OracleLinux 10
- AlmaLinux 8
- AlmaLinux 9
- AlmaLinux 10
- Debian 12 (Bookworm)
- Debian 13 (Trixie)
- Ubuntu 22.04 LTS
- Ubuntu 24.04 LTS
- Ubuntu 26.04 LTS
- Fedora 43
- Fedora 44<sup>1</sup>

Note:
<sup>1</sup> : no automated testing is performed on these platforms


## Role Variables
### defaults/main.yml
<pre><code>
# Command to execute before patching
patching_pre_command: []

# Command to execute after patching (and the optional reboot)
patching_post_command: []

# Should a reboot be enforced
patching_enforce_reboot: false

# Windows categories to patch
patching_windows_categories:
  - SecurityUpdates
  - CriticalUpdates
  - UpdateRollups
</pre></code>




## Example Playbook
### molecule/default/converge.yml
<pre><code>
- name: sample playbook for role 'patching'
  hosts: all
  become: 'yes'
  tasks:
    - name: Include role 'patching'
      ansible.builtin.include_role:
        name: patching
</pre></code>
