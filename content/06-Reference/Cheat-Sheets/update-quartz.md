# Updating Quartz

Quartz can be updated using its built-in upgrade command.

## Update procedure

1. Navigate to the Quartz repository:
   ```bash
   cd /path/to/quartz
   ```

2. Check for uncommitted changes:
   ```bash
   git status
   ```

3. Commit or back up your current changes before upgrading.

4. Run the upgrade command:
   ```bash
   npx quartz upgrade
   ```

5. Install updated dependencies if necessary:
   ```bash
   npm install
   ```

6. Test the updated website locally:
   ```bash
   npx quartz build --serve
   ```

7. If everything works, commit and push the changes:
   ```bash
   git add .
   git commit -m "Update Quartz"
   git push
   ```

