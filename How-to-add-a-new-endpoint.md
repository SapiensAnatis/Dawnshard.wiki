## Overview

Endpoints are added via controllers, which handle routes. Let's look at /fort/get_data for an example: https://github.com/SapiensAnatis/DragaliaAPI/blob/develop/DragaliaAPI/Controllers/Dragalia/FortController.cs#L21

1. The class is marked with `[Route("fort")]`. This means that any request paths starting with `/fort/` will be routed here. Most API paths have two components, and it is preferred to have one controller class responsible for one primary component, with methods to handle secondary components.

2. The method is marked with `[HttpPost("fort")]`. This defines an endpoint which you can contact via POST (the game uses this method for virtually all of its requests). The method signature is `public async Task<DragaliaResult>`.
   1. It is async because it has to do a database query, which is an operation that is not instant. 

   2. It returns `DragaliaResult` is a type defined in `GlobalUsings.cs`:

        `global using DragaliaResult = Microsoft.AspNetCore.Mvc.ActionResult<DragaliaAPI.Models.DragaliaResponse<object>>;`
      
      `ActionResult` defines a response that contains a body in ASP.NET. DragaliaResponse is a custom type that wraps the actual content of the response like so:


3. The actual method performs an asynchronous database query via the IFortRepository which it receives via dependency injection. 


## Database queries

These should always be done asynchronously. This is why the GetData method returns a Task<Dragali
