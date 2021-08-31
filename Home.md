===========================================================================================================
package com.rno.rnoapi;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

/**
* @author nkatta3
*
*

@SpringBootApplication(exclude = {
       DataSourceAutoConfiguration.class, 
       DataSourceTransactionManagerAutoConfiguration.class, 
       HibernateJpaAutoConfiguration.class,
       org.springframework.boot.autoconfigure.security.servlet.SecurityAutoConfiguration.class
   })

**/

@SpringBootApplication
public class RnoModelAPIApplication {

   public static void main(String[] args) {
      SpringApplication.run(RnoModelAPIApplication.class, args);
   }
}
===================================================================================================

package com.rno.rnoapi.controllers;

import java.util.List;

import com.rno.rnoapi.model.ReportModel;
import com.rno.rnoapi.services.ReportModelService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseBody;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.bind.annotation.*;

import javax.validation.Valid;
import javax.validation.constraints.NotNull;

/*
  Declare your endpoint and use this endpoint in
  Postman to execute your payload to be created
  into java attributes within your Pojo.
 */
@RequestMapping("rno/ReportModel")
@RestController
public class ReportModelController {

   private final ReportModelService reportModelService;

   @Autowired
   public ReportModelController(ReportModelService reportModelService){
      this.reportModelService = reportModelService;
   }

   /*
       In Postman we have the following

        Postman Values
                        {
                           "id" : "1926352"
                           "name": "Doctor Zues"
                         }
          The values are declared in the BODY of the Postman field as attributes.  Therefore
          I want to take the payload from the Postman Body used in Json and in my POJO
          take @RequestBody annotation and move the payload and put it into ReportModel
    */
   @PostMapping
   public void addReport(@RequestBody ReportModel reportModel){
      reportModelService.addReport(reportModel);
   }


   @GetMapping
   public List<ReportModel> getAllReports(){
      return reportModelService.getAllReports();
   }


   @RequestMapping("/getReportList")
   public @ResponseBody List<ReportModel> greeting() {
      return reportModelService.getReportList();
   }


   @GetMapping(path ="{id}")
   public ReportModel getReportById(@PathVariable("id") Long id){
      return reportModelService.getReportById(id).orElse(null);
   }


   @DeleteMapping(path ="{id}")
   public void deleteReportById(@PathVariable("id") Long id){
      reportModelService.deleteReport(id);
   }


   @PutMapping(path ="{id}")
   public void updateReportById(@PathVariable("id") Long id, @Valid @NotNull @RequestBody ReportModel reportModelToUpdate){
      reportModelService.updateReportModel(id, reportModelToUpdate);
   }

   @PutMapping(path ="{id}")
   public void updateReportModel(@PathVariable("id") Long id,@Valid @NotNull @RequestBody ReportModel reportModelToUpdate){
      reportModelService.updateReportModel(id, reportModelToUpdate);

   }

}
=========================================================================================================================================

import java.util.List;
import java.util.Optional;

/**
 * @author: nkatta3
 * ReportListRepository is used to provide a mechanism for save, search, update and retrieval operations on dbo.reports_list table
 *
 * Updated Revised
 * @author: Benjamin C Hardin Sr.
 *
 */


@Repository
public interface ReportModelDAO extends JpaRepository<ReportModel, Long> {

   /*
    * getReportList method retrieves the report list from reports_list table  
    */

   //@Query("FROM ReportList ORDER BY id DESC")
   //List<ReportList> getReportList();
   //List<ReportList> findByAlertlistdefinitionid();

   default Long getIdFrominsertReport(Long id){
      Long insertVal = id;
      return insertVal;
   }

   //This method allows the application to insert and Id into the ReportModel as an arguement
   int insertReport(Long id, ReportModel reportModel);

   //This method allows the application to be submit without an id as an arguement
   default int insertReport(ReportModel reportModel){
      ReportModel getVal = new ReportModel();
      Long id = getVal.getId();
      System.out.println("This is Id in ReportDAO " + id);
      if(id == null){
         System.out.println("Here in the AddReport Method / File ReportDAO.java\n");
         System.out.println("id is null and this is the display of null ->\n  " + id + "\n");
         throw new NullPointerException(id.toString());
      }else{
         return insertReport(id, reportModel);
      }
   }

   List<ReportModel> selectAllReports();


   Optional<ReportModel> selectReportById(Long id);


   int deleteReportById(Long id);


   int updateReportById(Long id, ReportModel report);
===============================================================================================================================

package com.rno.rnoapi.model;

import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.Table;
import javax.validation.constraints.NotBlank;

import com.fasterxml.jackson.annotation.JsonProperty;
import io.swagger.annotations.ApiModel;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

/**
 * @author nkatta3
 * 
 * ReportList holds all the information of reports like Id, report name from the dbo.reports_list table
 */

@Entity
@Data
//@AllArgsConstructor
//@NoArgsConstructor
@Table(name = "report_list")
@ApiModel(description = "RNO reports")
public class ReportModel {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @NotBlank
    private String reportName;

    /**************************************************
     * Set all constructors and set one constructors   *
     * without the ID.  The Database will generate its *
     * own ID.                                         *
     **************************************************/
    //Default Contructor
    public ReportModel(){
    }

    //Constructor without ID atrribute
    public ReportModel(String reportName) {

        this.reportName = reportName;
    }

    /*
      These attributes must be defined in our POJO as it is aligned in POSTMAN

      private Long id;
      private String reportName;

      The @JsonProperty("id") && @JsonProperty("reportName") must match what is being used in
      postman in order to get an output. The vars declared must mimik that which is being used
      in postman.  I am using POST and the declaration of my Json Values in Postman are as follows:

                        Postman Values
                        {
                           "id" : "1926352"
                           "name": "Doctor Zues"
                         }

        I want to send the above Json Payload to the server using the endpoint and taking these
        properties and converting it over to a java class

        [ ENDPOINT ]: localhost:8080/rno/demo/reportmodel
     */
    public ReportModel(@JsonProperty("id") Long id, @JsonProperty("reportName") String reportName) {
        this.id = id;
        this.reportName = reportName;
    }

    /**************************************************
     *            Set all Setters and Getters         *
     **************************************************/
    public Long getId() {

        return id;
    }

    public void setId(Long id) {

        this.id = id;
    }

    public String getReportName() {

        return reportName;
    }

    public void setReportName(String reportName) {

        this.reportName = reportName;
    }

}//end of class
==========================================================================================================================

package com.rno.rnoapi.services;

import com.rno.rnoapi.dao.ReportModelDAO;
import com.rno.rnoapi.model.ReportModel;
import org.springframework.data.domain.Example;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;
import org.springframework.stereotype.Repository;

import java.util.ArrayList;
import java.util.List;
import java.util.Optional;

@Repository("DisquishDAOInterface")
public class ReportModelDataAccessService implements ReportModelDAO {

    private static List<ReportModel> DB = new ArrayList<>();

    @Override //already here #1
    public int insertReport(Long id, ReportModel reportModel) {
        DB.add(new ReportModel(id, reportModel.getReportName()));
        return 1;
    }

    @Override //already here #2
    public List<ReportModel> selectAllReports() {
        return DB;
    }

    @Override //already here #3
    public Optional<ReportModel> selectReportById(Long id) {
        return DB.stream().filter(reportModel -> reportModel.getId().equals(id)).findFirst();
    }

    @Override //already here #4
    public int deleteReportById(Long id) {
        Optional<ReportModel> reportModelExists = selectReportById(id);
        if(reportModelExists.isEmpty()) {

            return 0;
        }
        DB.remove(reportModelExists.get());
        return 1;
    }

    @Override //already here #5
    public int updateReportById(Long id, ReportModel reportModelUpdate) {
        return selectReportById(id)
                   .map(p->{
                            int indexOfReportToUpdate = DB.indexOf(reportModelUpdate);
                            if(indexOfReportToUpdate >= 0){
                                DB.set(indexOfReportToUpdate, new ReportModel(id, reportModelUpdate.getReportName()));
                                return 1;
                            }
                            return 0;
            })
            .orElse(0);
    }

    //=======================================================

    @Override
    public List<ReportModel> findAll() {
        return null;
    }

    @Override
    public List<ReportModel> findAll(Sort sort) {
        return null;
    }

    @Override
    public Page<ReportModel> findAll(Pageable pageable) {
        return null;
    }

    @Override
    public List<ReportModel> findAllById(Iterable<Long> iterable) {
        return null;
    }

    @Override
    public long count() {
        return 0;
    }

    @Override
    public void deleteById(Long aLong) {

    }

    @Override
    public void delete(ReportModel reportModel) {

    }

    @Override
    public void deleteAll(Iterable<? extends ReportModel> iterable) {

    }

    @Override
    public void deleteAll() {

    }

    @Override
    public <S extends ReportModel> S save(S s) {
        return null;
    }

    @Override
    public <S extends ReportModel> List<S> saveAll(Iterable<S> iterable) {
        return null;
    }

    @Override
    public Optional<ReportModel> findById(Long aLong) {
        return Optional.empty();
    }

    @Override
    public boolean existsById(Long aLong) {
        return false;
    }

    @Override
    public void flush() {

    }

    @Override
    public <S extends ReportModel> S saveAndFlush(S s) {
        return null;
    }

    @Override
    public void deleteInBatch(Iterable<ReportModel> iterable) {

    }

    @Override
    public void deleteAllInBatch() {

    }

    @Override
    public ReportModel getOne(Long aLong) {
        return null;
    }

    @Override
    public <S extends ReportModel> Optional<S> findOne(Example<S> example) {
        return Optional.empty();
    }

    @Override
    public <S extends ReportModel> List<S> findAll(Example<S> example) {
        return null;
    }

    @Override
    public <S extends ReportModel> List<S> findAll(Example<S> example, Sort sort) {
        return null;
    }

    @Override
    public <S extends ReportModel> Page<S> findAll(Example<S> example, Pageable pageable) {
        return null;
    }

    @Override
    public <S extends ReportModel> long count(Example<S> example) {
        return 0;
    }

    @Override
    public <S extends ReportModel> boolean exists(Example<S> example) {
        return false;
    }
}
===================================================================================================================

package com.rno.rnoapi.services;

import java.util.List;
import java.util.Optional;

import com.rno.rnoapi.model.ReportModel;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.stereotype.Service;
import com.rno.rnoapi.dao.ReportModelDAO;
import org.springframework.transaction.annotation.Transactional;

@Service
@Transactional
public class ReportModelService {

   private final ReportModelDAO reportDAO;

   @Autowired
   /*******************************************************************
   Dependency injection into the actual constructor of the interface
    @Qualifier is used to disquish between multiple implementations of
    an interface in this case ReportDAO.  Therefore when using @Qualifier
    this must be implemented in the ReportDataAccessService.java by using

        @Repository("DisquishDAOInterface")
          public class ReportDataAccessService implements ReportDAO {
          }
   ***********************************************************************/
   public ReportModelService(@Qualifier("DisquishDAOInterface") ReportModelDAO reportDAO) {
      this.reportDAO = reportDAO;
   }

   /*
    * @Autowired private ListDetailRepository listDetailRepository;
    */
   public int addReport(ReportModel reportmodel){
         return reportDAO.insertReport(reportmodel);
   }


   public List<ReportModel> getAllReports() {
      return reportDAO.selectAllReports();
   }


   public List<ReportModel> getReportList() {

      return reportDAO.findAll();
   }


   public Optional<ReportModel> getReportById(Long id){

      return reportDAO.selectReportById(id);
   }


   public int deleteReport(Long id){

      return reportDAO.deleteReportById(id);
   }


   public int updateReportModel(Long id, ReportModel reportModel){

      return reportDAO.updateReportById(id, reportModel);
   }


   public void save(ReportModel product) {

      reportDAO.save(product);
   }


   public ReportModel get(long id) {

      return reportDAO.findById(id).get();
   }


   public void delete(long id) {

      reportDAO.deleteById(id);
   }

}

