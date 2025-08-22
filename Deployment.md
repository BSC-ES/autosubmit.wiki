Migrated from GitLab, https://earth.bsc.es/gitlab/es/autosubmit/-/wikis/Deployment

**New version**

* Write the changelog.

* Tag a commit in https://earth.bsc.es/gitlab/es/autosubmit/-/tags with a version number (following vX.Y.Z).

* Pypi: 

  * git clone autosubmit, switch to vX.Y.Z tag. cd to autosubmit root folder.

  * python3 setup.py sdist bdist_wheel

  * twine upload dist/*

* In bsceshub02.bsc.es:

  * ssh eadmin@bsceshub02.bsc.es (contact Albert to add your public key)

  * cd /shared/earth/ComputationalES/eadmin/easybuild-hub ( You should be there already )

  * vim ./prepare_autosubmit4.sh, modify version 

  * vim autosubmit-4.X-foss-2021b-Python-3.9.6.eb, modify version

  * ./prepare_autosubmit4.sh

  * module load autosubmit/4.1.X-foss-2021b-Python-3.9.6

* In climate-dt: 
 
  * ssh climate-dt # you must have access to the project and autosubmit_install perms. 
 
  * Upload this to the climate-dt ( change the AS_TAG according to the current version ): 

```python
module purge
AS_TAG="4.1.9"
cd /appl/AS
python3.9 -m venv /appl/AS/$AS_TAG
cd $AS_TAG
git clone -b v$AS_TAG https://earth.bsc.es/gitlab/es/autosubmit.git $AS_TAG
source bin/activate
cd $AS_TAG
python setup.py install
## lua
cd /appl/AS/modules/autosubmit
cp default $AS_TAG.lua
rm latest
rm latest.lua
ln -s $AS_TAG.lua latest
pip install numpy==1.26.4
chmod 755 -R /appl/AS/$AS_TAG
chmod 755 -R /appl/AS/modules/autosubmit/$AS_TAG.lua
```

 * Test that everything is okay with a dummy:
  
   * autosubmit -v
   
   * autosubmit expid -dm -H "local" -d "Test new version"
   
   * autosubmit run $expid
  
 * Make the default version: 
 
    * cd /appl/AS/modules/autosubmit
    
    * rm default
   
    * ln -s $AS_TAG.lua default

 * module load autosubmit 


**Hubs troubleshoot**

Modules are listed here: 

cd /shared/earth/easybuild/rocky/8.4/x86_64/software/autosubmit/

Remove your faulty module; if there are issues, they should be located in setup.py or requirements.txt 

**autosubmit machines** # Ignore this if you're uploading AS 4

* In bscearth000.int.bsc.es: 

  * ssh eadmin@bscearth000.int.bsc.es (contact Kim to add your public key)

  * cd /shared/earth/ComputationalES/eadmin/easybuild ( You should be there already)

  * Change the **VERSION** in __prepare_autosubmit.sh__ 
  * ./prepare_autosubmit.sh

  * module load autosubmit/X.Y.Z-foss-2015a-Python-2.7.9