Welcome to the RestAssured-Test wiki!
package com.qa.restapi;

import static io.restassured.RestAssured.*;
import static org.hamcrest.Matchers.*;


import org.testng.annotations.Test;

public class GetCallRestBDD {

	@Test
	
	public void GetWeatherDetail()
	{
	given().
	when().log().all().get("http://restapi.demoqa.com/utilities/weather/city/Ambala").
	then().
	assertThat().body("City",equalTo("Ambala"));
	}
	
	@Test

	public void GetWeatherDetailsComplete()
	
	{
		given().baseUri("http://restapi.demoqa.com/utilities/weather/city").
		when().log().all().get("/Delhi").print();
		//then().
		//extract();
			
	}
	
	@Test
	
	public void GetStatusCode()
	{
		given().baseUri("http://restapi.demoqa.com/utilities/weather/city").
		when().log().all().get("/Delhi").
		then().
		assertThat().statusCode(200).toString();
		
	}
	
	@Test
	
	public void GetStatuscodeviaExpect()
	{
		expect().statusCode(200).given().baseUri("http://restapi.demoqa.com/utilities/weather/city").when().get("/Ambala");
	}
	
	
	@Test
	
	public void ExpectforBodyString()
	
	{
		expect().body(containsString("City")).and().statusCode(200).given().baseUri("http://restapi.demoqa.com/utilities/weather/city").when().get("/Ambala");
	}
	
	@Test
	
	public void UsingWith()
	
	{
		with().
		param("City","Delhi").
		
		expect().
		body(containsString("City")).and().statusCode(200).
		
		given().
		baseUri("http://restapi.demoqa.com/utilities/weather/city").
		
		when().
		get("/Delhi");
	}
}
	