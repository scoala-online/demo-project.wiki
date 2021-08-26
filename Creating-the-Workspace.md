# Working with NX

### Creating the Workspace

> If you intend to create the **workspace** within a **repository**, I suggest that you first clone your **empty repository** and navigate to the folder which **contains it** ( *not the root folder of the repo* ).

- Initialize the **workspace**.
  - Run `npx create-nx-workspace@latest <name of workspace ( or name of git repository if you are using one )>`.
    -  > Type: Angular
    -  > App Name: Any name ( *example: test* )
    -  > Default Stylesheet: CSS
    -  > Default Linter: ESLint
    -  > NX Cloud: Yes

- After the **workspace** has been initialized you will be able to work with it.
> You should *cd* into it `cd <repo name>`.

- By initializing the **workspace** with **Angular**, an *Angular** application will automatically be created as well ( *Location: ./apps* ). If you do not intend to use **Angular** at all, you may want to delete this **app**.
> Run `nx g @nrwl/angular:remove <the name of the app-e2e>` -> ex: `nx g @nrwl/angular:remove test-e2e`.\
  Run `nx g @nrwl/angular:remove <the name of the app>` -> ex: `nx g @nrwl/angular:remove 
>> The "-e2e" application is generated for End-to-End Tests.

---

## Creating a React Application

- Install the **NX** schematic for **React**.
  - Run `npm install @nrwl/react`

- Generate a **React** application.
  - Run `nx generate @nrwl/react:application --js true react-app`
  - > Stylesheet: CSS
  - > React router: Yes

> You can verify the app generation by trying to run it.\
  Run `nx serve react-app`

---

## Creating a Java Application

- Install the plugin that allows the generation of a **Java** app.
  - Run `npm install --save-dev @nxrocks/nx-spring-boot`

- Generate a **Java** application.
  - Run `nx g @nxrocks/nx-spring-boot:project java-api`
  - > Select Application
  - > Select *Maven*
  - > Select *Jar*
  - > Select *11*
  - > Select *Jar*
  - > Write your domain
  - >> In our case it is `org.scoala-online`
  - > Write `api`
  - > Write the full package structure
  - >> In our case it is `org.scoala-online.api`
  - > You can skip *description* and *dependencies*

---

### Adjusting the project for CI

- Update the `package.json` **linting** and **testing** scripts.
  - > `"test": "nx run-many --all --target=test",`\
      `"lint": "nx workspace-lint && nx run-many --target=lint --all=true",`\
      You also have to add this: `"test:ci": "nx run-many --all --target=test --skip-nx-cache",` 

- After you have commited your changes, you will need to *chmod* the **mvnw** files of the **Java** application
  - > `git update-index --chmod=+x .\apps\java-api\mvnw`\
      `git update-index --chmod=+x .\apps\java-api\mvnw.cmd`
