Official site: https://junit.org/junit5/

### CINEMA CLASS:

`public class Cinema {`

    `String filmName;`
    `float priceTicket;`
    `String cinemaName;`
    `boolean freeTicket;`

    `public Cinema(String filmName, float priceTicket, String cinemaName, boolean freeTicket) {`
        `this.filmName = filmName;`
        `this.priceTicket = priceTicket;`
        `this.cinemaName = cinemaName;`
        `this.freeTicket = freeTicket;`
    `}`
`}`

**CINEMATEST CLASS: **

`class CinemaTest {`

    `Cinema cinema = new Cinema("Lord of the Rings", 25, "Balada", false);`

    `@Test`
    `void nameTest() {`
        `assertEquals(cinema.filmName, "Lord of the Rings");`
    `}`

`//    @Test`
`//    void freeTicketTest() {`
`//        assertTrue(cinema.freeTicket, "false");`
`//    }`

`}`

--------------------------

### STUDENT CLASS: 

`public class Student {`
    `String name;`
    `Integer age;`
    `Boolean blocked;`
    `String birthdate;`

    `public Student(String name, Integer age, Boolean blocked, String birthdate) {`
        `this.name = name;`
        `this.age = age;`
        `this.blocked = blocked;`
        `this.birthdate = birthdate;`
    `}`

    `public String getName() {`
        `return name;`
    `}`

    `public void setName(String name) {`
        `this.name = name;`
    `}`

    `public Integer getAge() {`
        `return age;`
    `}`

    `public void setAge(Integer age) {`
        `this.age = age;`
    `}`

    `public Boolean getBlocked() {`
        `return blocked;`
    `}`

    `public void setBlocked(Boolean blocked) {`
        `this.blocked = blocked;`
    `}`

    `public String getBirthdate() {`
        `return birthdate;`
    `}`

    `public void setBirthdate(String birthdate) {`
        `this.birthdate = birthdate;`
    `}`

    `@Override`
    `public String toString() {`
        `final StringBuilder sb = new StringBuilder("Student{");`
        `sb.append("name='").append(name).append('\'');`
        `sb.append(", age=").append(age);`
        `sb.append(", blocked=").append(blocked);`
        `sb.append(", birthdate=").append(birthdate);`
        `sb.append('}');`
        `return sb.toString();`
    `}`
`}`

### STUDENTTEST CLASS: 

`//@Tag("unitest") OR @Tags(...) - this is for understanding what some tests are`
`class StudentTest {`

    `Student student;`

    `//if I put BeforeAll or AfterAll we need to use static at Student student and the 2 methods`

    `@BeforeEach`
    `void setup(){`
        `student = new Student("Emilian", 24, false, "1998");`
        `System.out.println("Setup was called");`
    `}`

    `@AfterEach`
    `void cleanup(){`
        `student = null;`
        `System.out.println("Cleanup was called");`
    `}`

    `@Test`
    `@DisplayName("Student should be at least 18")`
    `void studentShouldBeAtLeast18Test(){`
`//        assertTrue(student.age >= 18);`
        `Assertions.assertThat(student.age).isGreaterThanOrEqualTo(18);`
    `}`

    `@Test`
    `void studentNameTest(){`
`//        assertEquals(student.name, "Emilian");`
        `Assertions.assertThat(student.name).isEqualTo("Emilian");`
    `}`

    `@Test`
    `void studentNameStartWithTest(){`
        `Assertions.assertThat(student.name).startsWith("Emi");`
    `}`

    `@Test`
    `void studentBlockedTest(){`
        `Assertions.assertThat(student.blocked)`
                `.as("Student %s should be blocked", student.name)`
                `.isFalse();`
    `}`

    `@Test`
    `void jsonAssertTest(){`
        `JsonAssertions.assertThatJson(student)`
                `.isEqualTo("{\"name\":\"Emilian\",\"age\":24,\"blocked\":false,\"birthdate\":\"1998\"}");`
    `}`

    `@Test`
    `void XMLAssertTest(){`
        `XmlAssert.assertThat("<a><b attr=\"abc\"></b></a>").nodesByXPath("//a/b/@attr").exist();`
    `}`

    `@ParameterizedTest`
    `@ValueSource(ints = {21, 31, 41})`
    `void allFriendsShouldBeAtLeast18(int age){`
        `Assertions.assertThat(age).isGreaterThanOrEqualTo(18);`
    `}`

    `@ParameterizedTest`
    `//@EnumSource - for enums`
    `@CsvFileSource(resources = "/friends.csv", numLinesToSkip = 1)`
    `void allFriendsShouldBeAtLeast18(String name,int age){`
        `Assertions.assertThat(age).isGreaterThanOrEqualTo(18);`
    `}`
`}`
