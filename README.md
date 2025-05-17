<h2>Threat Modeling Strategy Designing</h2>

<p><strong>Ask as many questions as possible about stakeholder/developer systems.</strong> Here are a few questions to consider:</p>

<table>
  <thead>
    <tr>
      <th>Area</th>
      <th>Questions</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>System description</td>
      <td>
        What does the system do?<br>
        What are the business processes handled by the service?<br>
        Are they clearly defined?
      </td>
    </tr>
    <tr>
      <td>System environment</td>
      <td>
        Will the system be built on the cloud or on-premise?<br>
        On which OS will it be built?<br>
        Will containers be used?<br>
        Is the system an application, service, or something entirely different?
      </td>
    </tr>
    <tr>
      <td>Scenarios</td>
      <td>
        How will the system be used?<br>
        How will it not be used?
      </td>
    </tr>
    <tr>
      <td>Permissions</td>
      <td>
        Does the system have script-execution, data, or hardware-access requirements?<br>
        If so, what are they?
      </td>
    </tr>
    <tr>
      <td>Cloud provider</td>
      <td>
        Which cloud provider will the system use?<br>
        What default security configuration options does it provide?<br>
        How do these options affect the system security requirements?
      </td>
    </tr>
    <tr>
      <td>Operating system</td>
      <td>
        Which Operating System will the system use?<br>
        What default security configuration options does it offer?<br>
        How do these options affect the system security requirements?
      </td>
    </tr>
    <tr>
      <td>First- and third-party</td>
      <td>
        Which first- and third-party services will the system use?<br>
        What default security configuration options do they offer?<br>
        How do these options affect the system security requirements?
      </td>
    </tr>
    <tr>
      <td>Accounts</td>
      <td>
        What are the account types that will be used in the system, like users and administrators?<br>
        Will these accounts be local or cloud-enabled?<br>
        What access do they need and why?
      </td>
    </tr>
    <tr>
      <td>Identity & access control</td>
      <td>
        How will the system help secure those accounts?<br>
        Will it rely on Microsoft Entra ID?<br>
        Will it use features like Access Control Lists (ACL), multi-factor authentication (MFA), and Session control?
      </td>
    </tr>
    <tr>
      <td>Tokens & sessions</td>
      <td>
        Will the system process requests like SOAP or REST APIs?<br>
        How will it handle different sessions?
      </td>
    </tr>
    <tr>
      <td>Bypass</td>
      <td>
        Will the system use or require back doors?<br>
        If so, how will it work?
      </td>
    </tr>
    <tr>
      <td>Logging, monitoring and backing up</td>
      <td>
        What are the mechanisms the system uses to log security events, monitor for anomalies, and back up system data?<br>
        Which event types will it capture?
      </td>
    </tr>
    <tr>
      <td>Network</td>
      <td>
        What are all the intrusion, detection, and protection systems that will be used?<br>
        How will communication be encrypted?
      </td>
    </tr>
    <tr>
      <td>Data</td>
      <td>
        What type of data will the system create or handle?<br>
        What will the data classification type be?<br>
        How will the system trust data sources?<br>
        How will it parse data?<br>
        What will be the expected input and output behaviors?<br>
        How will validation be handled?<br>
        How will data be encrypted across all states?
      </td>
    </tr>
    <tr>
      <td>Secrets management</td>
      <td>
        How will the system handle keys, certificates, and credentials?
      </td>
    </tr>
  </tbody>
</table>

<blockquote>
  <strong>########## If you have a dedicated security team, schedule a whiteboarding session with them to go over the initial design. It will save you a considerable amount of time. ##########</strong>
</blockquote>
