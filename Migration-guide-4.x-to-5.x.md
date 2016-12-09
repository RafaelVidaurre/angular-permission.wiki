Below is written down minimal set of action that has be taken to migrate from 4.x version:

### redirectTo property

Enabled property `redirectTo` inheritance that removes the need to duplicate redirection rules in child states. In most cases the changes won't be compatibility breaking, but see the [State redirection inheritance](Usage-in-ui-router-states#state-redirection-inheritance) section to familiarize with applied inheritance rules.