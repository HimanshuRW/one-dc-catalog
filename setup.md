## Download the Dockerfile.dev
- Go to Google Drive > [Deployment](https://drive.google.com/drive/folders/1YCQxcSp4WZkDF-pMtJsZvf_wJXw7x35n)
- Download `%2FBackend%2Fcatalog_service%2FDockerfile.dev` and save as <span style="color:salmon">*Dockerfile.dev*</span>. in `catalog`

## Docker-compose-dev.yaml
from `your_service : `
- remove the code : `image: registry.gitlab.com/vs3054637/1dc/catalog_service:dev`
- add the code :
    ```dockerfile
    build:
        context: ./catalog
        dockerfile: Dockerfile.dev
    volumes:
        - ./catalog/catalog_service:/app/catalog_service
        - /app/catalog_service/node_modules  # Prevent overwriting node_modules with local volume
    ```

## make the it all run 
`docker-compose -f docker-compose-dev.yml up --build`
