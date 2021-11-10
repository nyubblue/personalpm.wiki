👍 1:  Create interface define annotation
@Target(ElementType.PARAMETER)
@Retention(RetentionPolicy.RUNTIME)
public @interface MyProject {
	Class<?> value();
}

👍 2: Create class extends RequestResponseBodyMethodProcessor.class and override the methods of super class.

👍 3: Config web mvc:
@EnableWebMvc
@Configuration
public class WebMvcConfig implements WebMvcConfigurer {
	private final ApplicationContext applicationContext;
	private final EntityManager entityManager;

	@Autowired
	public WebMvcConfig(ApplicationContext applicationContext, EntityManager entityManager) {
		this.applicationContext = applicationContext;
		this.entityManager = entityManager;
	}
	
	@Override
	public void addArgumentResolvers(List<HandlerMethodArgumentResolver> resolvers) {
		WebMvcConfigurer.super.addArgumentResolvers(resolvers);
		List<HttpMessageConverter<?>> converters = new ArrayList<HttpMessageConverter<?>>();
		converters.add(new MappingJackson2HttpMessageConverter());
		resolvers.add(new ProjectDTOModelMapper(converters, entityManager));
	}
}
