// Branch discovery is configured in Jenkins; skip contribution branches before allocating an agent.
if (!github.isPullRequest() && !(env.BRANCH_NAME ==~ /(?:master|main|v[0-9]+(?:\.(?:[0-9]+|x)){1,2})/)) {
    echo "Skipping branch ${env.BRANCH_NAME}: only pull requests, master/main and version branches are built."
    currentBuild.result = 'NOT_BUILT'
    return
}

pipeline {
	agent {
		kubernetes {
			inheritFrom 'ubuntu-2404'
			yaml """
spec:
  containers:
  - name: jnlp
    resources:
      requests:
        memory: "6Gi"
      limits:
        memory: "6Gi"
"""
		}
	}

	tools {
		maven 'apache-maven-latest'
		jdk 'openjdk-jdk21-latest'
	}
	environment {
	    JACOCO_VERSION = "0.8.15"
	    MVN_QUALITY_PROFILES = '-P full -P test -P rcptt'
	    JACOCO_EXEC_FILE_PATH = '${WORKSPACE}/jacoco.exec'
	}
	stages {
	
		stage('Generate Target Platform') {
	    	steps {        
	        	script {
		        	sh 'mvn clean verify -f releng/plugins/org.polarsys.capella.studio.releng.targets/pom.xml'
	       		}
	     	}
	    }
	    
		stage('Package & Install Capella Studio') {
			steps {
				withEnv(['MAVEN_OPTS=-Xmx3g']) {
					script {		
						def sign = github.isPullRequest() ? '' : '-Psign'
						sh "mvn clean install -P full -P product ${sign} -e"
					}
				}				
			}
		}
		stage('Notarize macOS products') {
			when {
				expression { !github.isPullRequest() }
			}
			options {
				timeout(time: 90, unit: 'MINUTES')
			}
			steps {
				macOsNotarizer(
					"${WORKSPACE}/releng/plugins/org.polarsys.capella.studio.releng.product/target/products",
					[
						'capella-studio-*-macosx.cocoa.x86_64.dmg',
						'capella-studio-*-macosx.cocoa.aarch64.dmg'
					]
				)
			}
		}
		stage('Archive artifacts') {
			steps {
				archiveArtifacts artifacts: 'releng/plugins/org.polarsys.capella.studio.releng.updatesite/target/repository/**'
			}
		}
		stage('Deploy') {
			steps {
				sshagent ( ['projects-storage.eclipse.org-bot-ssh']) {
					script {
						def VERSION = BRANCH_NAME
						if (VERSION.matches("v\\d\\.\\d\\.x")) {
							VERSION = VERSION.substring(1)
						}

						def DEST_UPDATESITE_DIR='/home/data/httpd/download.eclipse.org/capella/studio/updates/nightly/'+VERSION
						def DEST_PRODUCT_DIR='/home/data/httpd/download.eclipse.org/capella/studio/products/nightly/'+VERSION

						sh "echo 'deploy update site'"
						sh "ssh genie.capella@projects-storage.eclipse.org rm -rf ${DEST_UPDATESITE_DIR}"
						sh "ssh genie.capella@projects-storage.eclipse.org mkdir -p ${DEST_UPDATESITE_DIR}"
						sh "scp -r releng/plugins/org.polarsys.capella.studio.releng.updatesite/target/repository/* genie.capella@projects-storage.eclipse.org:${DEST_UPDATESITE_DIR}"

						sh "echo 'deploy product'"
						sh "ssh genie.capella@projects-storage.eclipse.org rm -rf ${DEST_PRODUCT_DIR}"
						sh "ssh genie.capella@projects-storage.eclipse.org mkdir -p ${DEST_PRODUCT_DIR}"
						def productsDirectory = 'releng/plugins/org.polarsys.capella.studio.releng.product/target/products'
						def macOsPattern = github.isPullRequest() ? '*-macosx.*.tar.gz' : '*-macosx.*.dmg'
						sh "scp ${productsDirectory}/*.zip ${productsDirectory}/*-linux.*.tar.gz ${productsDirectory}/${macOsPattern} genie.capella@projects-storage.eclipse.org:${DEST_PRODUCT_DIR}"
					}
				}
			}
		}
		
		stage('Run JUnit Tests') {
			steps {
				wrap([$class: 'Xvnc', takeScreenshot: false, useXauthority: true]) {
					withEnv(['MAVEN_OPTS=-Xmx3g']) {
						script {
							def jacocoPrepareAgent = "-Djacoco.destFile=$JACOCO_EXEC_FILE_PATH -Djacoco.append=true org.jacoco:jacoco-maven-plugin:$JACOCO_VERSION:prepare-agent"											
							sh "mvn -Dmaven.test.failure.ignore=true -Dtycho.localArtifacts=ignore ${jacocoPrepareAgent} verify -P full -P product -P test -e "
						}
					}
				}
			}
		}		
		
		stage('Run RCPTT Tests') {
			steps {
				wrap([$class: 'Xvnc', takeScreenshot: true, useXauthority: true]) {
					withEnv(['MAVEN_OPTS=-Xmx3g']) {
						script {						
							def jacocoPrepareAgent = "-Djacoco.destFile=$JACOCO_EXEC_FILE_PATH -Djacoco.append=true org.jacoco:jacoco-maven-plugin:$JACOCO_VERSION:prepare-agent"						
							sh "mvn -Dmaven.test.failure.ignore=true -Dtycho.localArtifacts=ignore ${jacocoPrepareAgent} verify -P rcptt -e "
						}
					}
				}
			}
		}
		stage('Generate coverage report') {
			steps {
				sh "mvn -Djacoco.dataFile=$JACOCO_EXEC_FILE_PATH org.jacoco:jacoco-maven-plugin:$JACOCO_VERSION:report $MVN_QUALITY_PROFILES -e -f pom.xml"
			}
		}
		stage('Perform Sonar analysis') {
			environment {
			    PROJECT_NAME = 'capella-studio'
			    SONAR_TOKEN = credentials('sonarcloud-token-capella-studio')
			    SONAR_PROJECT_KEY = 'eclipse-capella_capella-studio'
			}
			steps {
				withEnv(['MAVEN_OPTS=-Xmx3g']) {
					script {
						def jacocoParameters = "-Dsonar.coverage.jacoco.xmlReportPaths='target/site/jacoco/jacoco.xml,target/surefire-reports/TEST*.xml' -Dsonar.java.coveragePlugin=jacoco -Dsonar.core.codeCoveragePlugin=jacoco "
						def sonarExclusions = "-Dsonar.exclusions='**/generated/**/*.java,**/src-gen/**/*.java' "
						def javaVersion = "17"
						def sonarCommon = "sonar:sonar -Dsonar.projectKey=$SONAR_PROJECT_KEY -Dsonar.organization=eclipse-capella -Dsonar.host.url=https://sonarcloud.io -Dsonar.skipDesign=true -Dsonar.dynamic=reuseReports -Dsonar.java.source=${javaVersion} -Dsonar.scanner.force-deprecated-java-version=true "
						def sonarBranchAnalysis = "-Dsonar.branch.name=${BRANCH_NAME}"
						def sonarPullRequestAnalysis = ("${BRANCH_NAME}".contains('PR-') ? "-Dsonar.pullrequest.provider=GitHub -Dsonar.pullrequest.github.repository=eclipse/$PROJECT_NAME -Dsonar.pullrequest.key=${CHANGE_ID} -Dsonar.pullrequest.branch=${CHANGE_BRANCH}" : "" )
						def sonar = sonarCommon + jacocoParameters + sonarExclusions + ("${BRANCH_NAME}".contains('PR-') ? sonarPullRequestAnalysis : sonarBranchAnalysis)
						sh "mvn ${sonar} $MVN_QUALITY_PROFILES -e -f pom.xml"
					}
				}
			}
		}
	}
	post {
		always {
			junit allowEmptyResults: true, testResults: '**/target/surefire-reports/TEST-*.xml'
			archiveArtifacts artifacts: '**/*.log,**/*.layout'
		}
	}
}
