## API Endpoints


### Garage
  - GET /api/garage/:garage_id

### Blueprint

  - GET /api/garage/:garage_id/blueprints
    
  - POST /api/blueprints
    
  - PUT/PATCH /api/blueprints/:id
    
  - DELETE /api/blueprints/:id

### Category

  - GET /api/blueprints/:blueprint_id/categories

  - POST /api/categories

  - PUT/PATCH /api/categories/:id

  - DELETE /api/categories/:id

### Spec

  - GET /api/:category_id/specs

  - POST /api/specs

  - PUT/PATCH /api/specs/:id

  - DELETE /api/specs/:id

### Project

  - GET /api/:category_id/projects

  - POST /api/projects

  - PUT/PATCH /api/projects/:id

  - DELETE /api/projects/:id
    
 ### Step
 
  - GET /api/projects/:project_id/steps

  - POST /api/steps

  - PUT/PATCH /api/steps/:id

  - DELETE /api/steps/:id