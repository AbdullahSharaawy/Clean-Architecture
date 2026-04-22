# Clean-Architecture
This project follows a 5-layer Clean Architecture approach to ensure a clean, maintainable, and scalable codebase.

<img width="888" height="433" alt="image" src="https://github.com/user-attachments/assets/7d4045fe-9a62-4de0-ba82-8096861f7243" />
<br>
This diagram illustrates a 5-Layer Clean Architecture design for an ASP.NET Core Web API. Each layer has a specific responsibility, and the flow of data is strictly managed to ensure separation of concerns.
<br>
<br>
<table>
  <thead>
    <tr>
      <th>Layer</th>
      <th>Primary Responsibilities</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Api Layer</strong></td>
      <td>Entry point for incoming HTTP requests (Controllers). Handles routing and initial request parsing.</td>
    </tr>
    <tr>
      <td><strong>Core</strong></td>
      <td>Acts as the mediator between the API and Services. Handles request delegation and object mapping (e.g., using AutoMapper) to transform Entities to DTOs.</td>
    </tr>
    <tr>
      <td><strong>Service</strong></td>
      <td>Contains business logic. It does not manipulate the database directly; instead, it orchestrates operations based on the Repositories.</td>
    </tr>
    <tr>
      <td><strong>Infrastructure</strong></td>
      <td>Handles the "plumbing" of the application, including Entity Framework Migrations, DbContext configuration, and the implementation of Repositories for data access.</td>
    </tr>
    <tr>
      <td><strong>Data</strong></td>
      <td>Represents the Domain layer, containing the raw database entities.</td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th>Flow Stage</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="4"><strong>Request Flow</strong></td>
      <td>The Api Layer receives a request and passes it to the Core.</td>
    </tr>
    <tr>
      <td>The Core determines which Service is required to handle the operation.</td>
    </tr>
    <tr>
      <td>The Service performs the business logic and requests data through the Infrastructure layer.</td>
    </tr>
    <tr>
      <td>The Infrastructure interacts with the Data layer to fetch or update entities.</td>
    </tr>
    <tr>
      <td rowspan="4"><strong>Response Flow</strong></td>
      <td>Data flows back from the Data layer to the Infrastructure.</td>
    </tr>
    <tr>
      <td>The Infrastructure returns the response to the Service.</td>
    </tr>
    <tr>
      <td>The Service returns the necessary information to the Core.</td>
    </tr>
    <tr>
      <td>The Core maps the internal entities to Data Transfer Objects (DTOs) and returns the final response to the Api Layer to be sent back to the client.</td>
    </tr>
  </tbody>
</table>
