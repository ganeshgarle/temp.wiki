'use strict';

describe('Controller: DashboardCtrl', function () {

  // load the controller's module
  beforeEach(module('myApp'));

  var DashboardCtrl, q, deferred, deferredFields, deferredCourseCatalogue,deferredIndustries,deferredPartners,scope, rootScope, timeout, interval, paginationConfig, successStories, onlineCourses, partners, industries,courseCatalogue, stateParams, modal,enroll;

  // Initialize the controller and a mock scope
  beforeEach(inject(function ($q, $controller, $rootScope, $timeout, $interval, $stateParams,PaginationConfig, OnlineCourses, Partners, Industries, CourseCatalogue, Modal, Enroll) {
    scope = $rootScope.$new(); //{}
    timeout = $timeout;
    interval = $interval;
    q = $q;
   
    stateParams = $stateParams;
    paginationConfig = PaginationConfig;
    onlineCourses = OnlineCourses;
    partners = Partners;
    industries = Industries;
    courseCatalogue = CourseCatalogue;
    modal = Modal;
    enroll = Enroll;
    stateParams.logout = true;
    
    deferred = q.defer();
    spyOn(scope,'$emit'); 
    spyOn(onlineCourses,'get').and.returnValue(deferred.promise);
    
    deferredFields = q.defer(); 
    spyOn(onlineCourses,'getFields').and.returnValue(deferredFields.promise);
    deferredCourseCatalogue = q.defer();
    spyOn(courseCatalogue,'getCoursesByFilter').and.returnValue(deferredCourseCatalogue.promise);;
    
    deferredIndustries = q.defer();
    spyOn(industries,'getJobRoles').and.returnValue(deferredIndustries.promise);
    deferredPartners = q.defer();
    spyOn(partners,'get').and.returnValue(deferredPartners.promise);
    
    spyOn(modal,'info');
      

    DashboardCtrl = $controller('DashboardCtrl', {
      $scope: scope,
      $rootScope: scope,
      $timeout: timeout,
      $interval: interval,
      $stateParams: stateParams,
      PaginationConfig : paginationConfig,
      OnlineCourses : onlineCourses,
      Partners : partners,
      Industries : industries,
      CourseCatalogue : courseCatalogue,
      Enroll : enroll

    });

    scope.drupal = {"homepage-config": {"Top Banner Image":{"src":'test.jpg'}}};
  }));

  it('should ...', function () {
    expect(DashboardCtrl).toBeDefined(); 
    expect(scope.$emit).toHaveBeenCalledWith('my:cleanup');
    scope.open(); 
    //expect(typeof scope.quickViewModal).toBe('object');

  
    //screen.width = 1024;
    scope.updateResolution();
    scope.drupal = {"homepage-config": {"Top Banner Image":{"src":'test.jpg'}}};
     
    expect(scope.bg_url).toBe('test.jpg'); 
    expect(faker.locale).toBe('en_IND');
    expect(scope.language).toBe('en');

    deferred.resolve({data: { count : 10}});
    expect(onlineCourses.get).toHaveBeenCalledWith(); 
    scope.$digest();
    expect(scope.totalCourses).toBe(10);
  
  
    deferredFields.resolve({data: { contents : [
      {courseCount:1,fieldName:'image 1',fieldImageUrl: 'abc.jpg',description:'test image'},
      {courseCount:1,fieldName:'image 1',fieldImageUrl: 'abc.jpg',description:'test image'},
      {courseCount:1,fieldName:'image 1',fieldImageUrl: 'abc.jpg',description:'test image'},
      {courseCount:1,fieldName:'image 1',fieldImageUrl: 'abc.jpg',description:'test image'},
      {courseCount:1,fieldName:'image 1',fieldImageUrl: 'abc.jpg',description:'test image'},
      {courseCount:1,fieldName:'image 1',fieldImageUrl: 'abc.jpg',description:'test image'},
      {courseCount:1,fieldName:'image 1',fieldImageUrl: 'abc.jpg',description:'test image'}
      ]}});

    expect(onlineCourses.getFields).toHaveBeenCalledWith();  
    
   

    deferredIndustries.resolve( {data: {courseCount:1,fullName:'image 1',fieldImageUrl: 'abc.jpg',description:'test image'}});


    deferredPartners.resolve({data:['a','b']});
    scope.$digest();

    expect(scope.fields.length).toBe(4);
    expect(scope.partners.length).toBe(2);
    expect(scope['industries'].length).toBe(2); 
    // deferredIndustries
    // expect(scope.$watch).toHaveBeenCalledWith('my:cleanup');
    
  });
});


'use strict';

angular.module('myApp')
  .controller('DashboardCtrl', function($scope, $timeout, $rootScope, PaginationConfig, OnlineCourses, Partners, Industries, CourseCatalogue, Modal, $stateParams, Enroll) {
    if($stateParams.logout === true){ 
      $rootScope.$emit('my:cleanup');
    }

    let rqCtx = {
      industries: {
        data: [],
        fetchedCount: 0,
        key: 'industries'
      },
      courses: {
        data: [],
        fetchedCount: 0,
        key: 'onlineCourses'
      }
    };
    let requestComplete = (entry, record) => { 
      record && (entry.data.push(record));
      if(++entry.fetchedCount === entry.totalCount){
        $scope[entry.key] = entry.data;
      }
    }
    var getCourseForField = function(field, $scope) {

      CourseCatalogue.getCoursesByFilter({
        fields: field.fieldCode
      }, null, null, {
        limit: 1
      }).then(function(response) {

        var data = response.data.contents[0];

        data && (data.fullName = field.fieldName);
        data.fieldColor = field.fieldColor;
        requestComplete(rqCtx.courses, data);

        /*console.log("getCourseForField");
        console.log($scope.onlineCourses);*/

      },
      function(failed)
      {
        requestComplete(rqCtx.courses);
        //console.log(failed);
      });
    };

    $(window).resize(function() {
      $timeout(function() {
        $scope.updateResolution();
      })

    });

    $scope.open = function(size, quickCourse) {
      // console.log("Pop up open");
      $scope.quickViewModal = Modal.info({
        course: quickCourse,
        enrollCourse: $scope.enrollCourse,
        gotoCourse: $scope.gotoCourse,
        couseTimeMapping : {
            'always_available' : 'Always Available',
            'starting_soon' : 'Starting Soon',
            'ongoing' : 'Ongoing'
        },
        modal: {
          dismissable: true,
          templateUrl: 'app/pages/courseCatalogueInternal/partial/courseQuickView.html'
        },
        gotoCourseDetails: function(id) {
          $scope.quickViewModal.dismiss();
          $scope.quickViewModal = null;
          $state.go('courseDetail', {
            courseId: id
          });
        }
      }, {
        backdrop: 'static',
        size:'lg'
      });
    };


    $scope.updateResolution = function() { 
      if ($rootScope.drupal) {
        if (screen.width >= 1024) {
          if($rootScope.drupal["homepage-config"])
          {
            $rootScope.bg_url = $rootScope.drupal["homepage-config"]["Top Banner Image"].src;
          }

        } else {

          if($rootScope.drupal["homepage-config"])
          {
            $rootScope.bg_url = $rootScope.drupal["homepage-config"]["Mobile Banner Image"].src;
          }
          //console.log($scope.bg_url, "$scope.bg_url")
        }
      }
    };

    $rootScope.$watch('drupal["homepage-config"]', function() {  
      $scope.updateResolution();
    });

    //console.log(faker.fake('{{name.lastName}}, {{name.firstName}} {{name.suffix}}'));

    faker.locale = "en_IND";
    $rootScope.language = "en";

    $scope.config = PaginationConfig;

    OnlineCourses.get().then(function(result) {
      /*console.log("Online Courses");
      console.log(result);*/
      $scope.totalCourses = result.data.count;
    });


    OnlineCourses.getFields().then(function(result) {

      var fields = _.sortBy(result.data.contents, function(o) { return o.courseCount; }).reverse();

      var fieldsForCourses = fields.slice(0, 3);
      var fieldsForJobRoles = fields.slice(0, 2);
      $scope.fields = fields.slice(3, 7);

      rqCtx.courses.totalCount = fieldsForCourses.length;

      _.each(fieldsForCourses, (field) => {
        getCourseForField(field, $scope);
      });

      rqCtx.industries.totalCount = fieldsForJobRoles.length;

      _.each(fieldsForJobRoles, (field) => {
        getJobRoleForField(field, $scope);
      });

    });

    Partners.get().then(function(result) {
      //console.log("Partners");
      //console.log(result);

      $scope.partners = result.data;
    });

   /* Industries.get().then(function(result) {
      //console.log("Industries");
      //console.log(result);

      $scope.industries = result;
    });*/


    var getJobRoleForField = function(field, $scope) {

      //console.log("field : "+field);

      Industries.getJobRoles({

        filter: {
          field: 'industryCode',
          value: field.fieldCode,
          operator: 'eq'

        }

      }).then(function(response) {

        var data = response.data;
        //console.log(data);
        data && (data.fullName = field.fieldName);
        data.fieldImageUrl = field.fieldImageUrl;
        data.description = field.description
        requestComplete(rqCtx.industries, data);

        /*console.log("$scope.industries");
        console.log($scope.industries);*/
      }, function(){
        requestComplete(rqCtx.industries);
      });
    };
    Enroll.checkPostLoginEnrollment();
  });
