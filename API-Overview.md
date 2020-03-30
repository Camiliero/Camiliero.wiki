## Endpoint Reciever Profile
`/reciever:
    get:
      description: Information about existing recievers from the GPP-Database
      parameters:
        - name: bodyLimit
          in: query
          description: Amount of recievers returnes
          schema:
            type: integer
            minimum: 10
            maximum: 15
            example: 12
        - name: pageLimit
          in: query
          description: Pages to return employees info
          schema:
            type: integer
            minimum: 1
            maximum: 5
            example: 2
      responses:
        200:
          description: Successfull-response pull of reciever info
          content:
            application/json:
              schema:
                $ref:'#/components/schemas/Recievers'
    post:
      description: Creates a new employee in database
      requestBody:
        reuired: true
        content:
          application/json:
            schema:
              type: object
              $ref:'#/components/schemas/Reciever'
      responses:
        200:
          description: Successfully created a new reciever`
