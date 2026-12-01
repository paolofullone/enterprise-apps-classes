Esse projeto base depois virou o FakeFlix.

Para o setup local usei o node v18.20.0 com o nvm.
O yarn deu erro na devbox, instalei tudo via npm.

pra rodar sobe o docker compose
npx prisma generate
npm install --package-lock-only
npm run test:e2e

toda vez que alterar a estrutura das tabelas, para atualizar o prisma, precisa rodar o comando:
npx prisma generate
e o comando:
npx prisma db push
serve para atualizar o banco de dados com as alterações do schema.prisma, mas não é recomendado usar em produção, apenas em desenvolvimento.

para criar o banco de teste usado pelo typeorm
docker exec fakeflix-db psql -U postgres -c "CREATE DATABASE fakeflix_test;"

Para instalar pacotes legados do yarn usando npm (nao tem o yarn na devbox)

```bash
npm install --legacy-peer-deps
```

E para comitar, precisa rodar o comando:
```bash
git checkout -- yarn.lock
Remove-Item package-lock.json
```

o git checkout -- yarn.lock serve para descartar as alterações no arquivo yarn.lock, e o Remove-Item package-lock.json serve para remover o arquivo package-lock.json, que é gerado pelo npm e não é necessário quando se usa o yarn.

-------------------------------


c2-s1
# c2-s1 - Separando lógica de negócio - Services e Use Cases
Nesta parte começamos a decompor o código anterior e olhar para conceitos que nos permitem centralizar lógica de negócio e criar uma comunicação entre camadas utilizando services e use cases.

Link para o código:

https://github.com/tech-leads-club/enterprise-apps-classes/tree/c2-s1

Vai fazer o caminho mais complexo, usar arquitetura mais completa e depois vai desfazer e analisar os tradeoffs de cada escolha.

Agora começa como se fosse um DDD, Clean Arch e depois vai retirando.

Na controller por ex tem metadados e upload de video direto no banco.

Colocou o schema do prisma na pasta Database, alterou o package.json para refletir.

Criou uma pasta __test__ e jogou 'video.e2e-spec.ts' foi pra lá.

Criou a pasta 'core' e essa é a pasta que vai ter as entidades de dominio e serviços que alteram as entidades.

Criou um serviço content-management-service.ts, ele tem uma interface CreateContentData que é um DTO, interface como dto.

O método async createContent cria o vídeo, tirou da controller a responsabilidade de criar o vídeo.

Criou a pasta http - rest e colocou a content.controller. No futuro vai adicionar graphql, já separou por isso.

Por enquanto o acesso ao banco ainda está dentro do core, isso também não é bom, pois o core não pode ser afetado por mudanças no banco de dados por exemplo.

**Explicação do professor:** A extração do serviço move a criação do vídeo para uma camada responsável pela regra de negócio, deixando a controller focada em receber a requisição e responder. É um passo em direção a uma arquitetura mais organizada, mas ainda há acoplamento com o banco dentro do core; essa limitação fica explícita para orientar as próximas refatorações.

# c2-s2
Adicionando validação nas bordas - entradas e saídas de dados
controller é uma borda de entrada, melhorar o error handler e uso de dtos
instalou duas dependencias, class transformer e class validator. no Nest essas bibliotecas ajudam a validar dados de entrada e saída.
criou uma pasta dto-response no http-rest e o arquivo create-video-response.dto que tem os tipos de cada campo.
Na content controller vai usar o dto para validar a saída, no nest pelo que entendi não basta apenas tipar a classe de saída, estava any e passou a usar o CreateVideoResponseDto, mas também criou a pasta interceptors dentro de http-rest

interceptors sao similares ao middleware do Express, criou o rest-response.interceptor na pasta interceptor

No C# seria o mesmo que ter um DTO e um mapper mapeando a resposta para o DTO antes de retornar.

No rest-response.interceptor tem esse iterceptor que se a resposta nao estiver de acordo ele lança um bad request
```javascript
@Injectable()
export class RestResponseInterceptor<T extends object>
  implements NestInterceptor<any, T>
{
  constructor(private readonly dto: new () => T) {}

  intercept(_context: ExecutionContext, next: CallHandler): Observable<T> {
    return next.handle().pipe(
      switchMap(async (data) => {
        const transformedData = plainToInstance(
          this.dto,
          instanceToPlain(data),
          { excludeExtraneousValues: true },
        );
        const errors = await validate(transformedData);

        if (errors.length > 0) {
          throw new BadRequestException({
            message: 'Response validation failed',
            errors,
          });
        }
        return transformedData;
      }),
    );
  }
}
```

Separando os erros de dominio de erros da aplicacao

Criou a domain exception que pode ser propagada para o usuario

```javascript
export class DomainException extends Error {
  constructor(message: string) {
    super(message);
    this.name = this.constructor.name;
  }
}
```

e criou uma bem descritiva que é video nao encontrado, que é algo bem importante para a aplicacao e demanda um errro especifico
```javascript
import { DomainException } from '@src/core/exception/domain.exception';

export class VideoNotFoundException extends DomainException {}
```

E usou a exception na media-player-service que se o video nao for encontrado vai informar claramente.

Criou um try no controller e se o erro for de video not found vai retornar para o usuario

```javascript
  @Get('stream/:videoId')
  @Header('Content-Type', 'video/mp4')
  async streamVideo(
    @Param('videoId') videoId: string,
    @Req() req: Request,
    @Res() res: Response,
  ) {
    try {
      const url = await this.mediaPlayerService.prepareStreaming(videoId);

      if (!url) {
        return res.sendStatus(HttpStatus.NOT_FOUND);
      }
      const videoPath = path.join('.', url);
      const fileSize = fs.statSync(videoPath).size;

      const range = req.headers.range;

      if (range) {
        const parts = range.replace(/bytes=/, '').split('-');
        const start = parseInt(parts[0], 10);
        const end = parts[1] ? parseInt(parts[1], 10) : fileSize - 1;

        const chunksize = end - start + 1;
        const file = fs.createReadStream(videoPath, { start, end });

        res.writeHead(HttpStatus.PARTIAL_CONTENT, {
          'Content-Range': `bytes ${start}-${end}/${fileSize}`,
          'Accept-Ranges': 'bytes',
          'Content-Length': chunksize,
          'Content-Type': 'video/mp4',
        });

        file.pipe(res);
      } else {
        res.writeHead(HttpStatus.OK, {
          'Content-Length': fileSize,
          'Content-Type': 'video/mp4',
        });
        fs.createReadStream(videoPath).pipe(res);
      }
    } catch (error) {
      if (error instanceof VideoNotFoundException) {
        return res.status(HttpStatus.NOT_FOUND).send({
          message: error.message,
          error: 'Not Found',
          statusCode: HttpStatus.NOT_FOUND,
        });
      }
      throw error;
    }
  }
}
```

Com isso estamos falando de separacao de responsabilidades, erros de dominio separados dos erros da aplicacao.


--------------------------------------
# c2-s3 - desacoplando persistência de dados - DAO e Repository
Vai tirar o acesso ao banco de dados da service e mover para outra camada, vai usar o DAO, data access objects que nao é repositório.
O DAO é uma camada que fala diretamente com o banco de dados, mapeia um objeto que vem de algum lugar pro banco e mapeia de volta, o repositorio lida com entidades, o repo pode chamar um DAO.

DAO is a Data Access Object, a design pattern that provides an abstract interface to a database or other persistence mechanism. It encapsulates the logic for accessing data, allowing for separation of concerns and easier testing. In F#, DAOs can be implemented using records, discriminated unions, and computation expressions to handle database operations in a functional style.

It is different than the Repository pattern, which is more focused on providing a collection-like interface for accessing domain entities. While both patterns aim to abstract data access, DAOs are typically more granular and tied to specific data sources, whereas Repositories often operate at a higher level of abstraction, dealing with aggregates or collections of entities.

Falou sobre o uso de interface no typescript e no NestJS, entrou muito no detalhe dessa linguagem e reforçou que não tem muito valor no uso de interface em typescript.

Mostrou um DAO na aula, mas no código da branch não tem.

--------------------------------------
# c2-s3 - entidades de domínio

mapeamento do banco de dados:
<img src="./images/c2-s3.png" width="600" />

Interessante que o movie tem um vídeo e que o tvshow tem episode, e que cada episode tem um vídeo.
TvShow, Movie e Episode tem uma Thumbnail associada, o Video não tem uma Thumbnail associada.
Vamos criar uma estrutura dentro do domintio que vai ter por exemplo um Media.Content e esse Content pode ser um TvShow ou um Movie, vamos fazer esse mapeamento do domínio diferente do Banco de Dados e vamos ver como vai ficar essa abstracao e se valeu a pena ou nao.

Criou uma Core/Entity/BaseEntity abstract para que ninguem inicialize essa classe, mas sim herde dela, e ela tem o id, createdAt e updatedAt, que sao campos comuns a todas as entidades. Também tem alguns métodos básicos getId, getCreatedAt e getUpdatedAt.

A primeira entidade que criou foi a ContentEntityProps:

```typescript
import { randomUUID } from 'crypto';
import { MovieEntity } from './movie.entity';
import { BaseEntity, BaseEntityProps } from '@src/core/entity/base.entity';

export interface ContentEntityProps extends BaseEntityProps {
  media?: MovieEntity;
  type: ContentType;
  title: string;
  description: string;
}

export const ContentType: { [x: string]: 'MOVIE' | 'TV_SHOW' } = {
  MOVIE: 'MOVIE',
  TV_SHOW: 'TV_SHOW',
};

export type ContentType = (typeof ContentType)[keyof typeof ContentType];

export class ContentEntity extends BaseEntity {
  private media?: ContentEntityProps['media'];
  private type: ContentEntityProps['type'];
  private title: ContentEntityProps['title'];
  private description: ContentEntityProps['description'];

  private constructor(data: ContentEntityProps) {
    super(data);
  }

  static createNew(
    data: Omit<ContentEntityProps, 'id' | 'createdAt' | 'updatedAt'>,
    id = randomUUID(),
  ): ContentEntity {
    return new ContentEntity({
      id,
      media: data.media,
      type: data.type,
      title: data.title,
      description: data.description,
      createdAt: new Date(),
      updatedAt: new Date(),
    });
  }

  static createFrom(data: ContentEntityProps): ContentEntity {
    return new ContentEntity({
      id: data.id,
      media: data.media,
      type: data.type,
      title: data.title,
      description: data.description,
      createdAt: data.createdAt,
      updatedAt: data.updatedAt,
    });
  }

  serialize() {
    return {
      id: this.id,
      title: this.title,
      description: this.description,
      media: this.media?.serialize(),
      type: this.type,
      createdAt: this.createdAt,
      updatedAt: this.updatedAt,
    };
  }

  addMedia(media: MovieEntity): void {
    this.media = media;
  }

  getMedia(): MovieEntity | undefined {
    return this.media;
  }

  getType(): ContentType {
    return this.type;
  }

  getTitle(): string {
    return this.title;
  }

  getDescription(): string {
    return this.description;
  }
}

```

Chamou a atencao para quando estiver mapeando uma entidade de dominio, que nao precisamos mapear igual ao banco de dados, que podemos mapear para o que faz sentido para o dominio.

Criou a entidade de video:

```typescript
import { BaseEntity, BaseEntityProps } from '@src/core/entity/base.entity';
import { randomUUID } from 'crypto';

export type NewVideoEntity = Omit<
  VideoEntityProps,
  'id' | 'createdAt' | 'updatedAt'
>;

export interface VideoEntityProps extends BaseEntityProps {
  url: string;
  sizeInKb: number;
  duration: number;
}

export class VideoEntity extends BaseEntity {
  private url: VideoEntityProps['url'];
  private sizeInKb: VideoEntityProps['sizeInKb'];
  private duration: VideoEntityProps['duration'];

  private constructor(data: VideoEntityProps) {
    super(data);
  }

  static createNew(data: NewVideoEntity, id = randomUUID()): VideoEntity {
    return new VideoEntity({
      id,
      url: data.url,
      sizeInKb: data.sizeInKb,
      duration: data.duration,
      createdAt: new Date(),
      updatedAt: new Date(),
    });
  }

  static createFrom(data: VideoEntityProps): VideoEntity {
    return new VideoEntity({
      id: data.id,
      url: data.url,
      sizeInKb: data.sizeInKb,
      duration: data.duration,
      createdAt: data.createdAt,
      updatedAt: data.updatedAt,
    });
  }

  static getMaxFileSize(): number {
    const MAX_FILE_SIZE = 1024 * 1024 * 1024; // 1 gigabyte
    return MAX_FILE_SIZE;
  }

  static getMaxThumbnailSize(): number {
    const MAX_THUMBNAIL_SIZE = 1024 * 1024 * 10; // 10 megabytes
    return MAX_THUMBNAIL_SIZE;
  }

  serialize() {
    return {
      id: this.id,
      url: this.url,
      sizeInKb: this.sizeInKb,
      duration: this.duration,
      createdAt: this.createdAt,
      updatedAt: this.updatedAt,
    };
  }

  getDuration(): number {
    return this.duration;
  }
  getSizeInKb(): number {
    return this.sizeInKb;
  }

  getUrl(): string {
    return this.url;
  }
}

```

O Omit é um utilitário do typescript que permite criar um tipo baseado em outro tipo, mas omitindo algumas propriedades. No caso, o NewVideoEntity é um tipo que tem todas as propriedades do VideoEntityProps, exceto id, createdAt e updatedAt pois eles sao setados automaticamente quando criamos um novo video.

O construtor é privado, então não podemos instanciar diretamente a classe VideoEntity, mas sim usar os métodos estáticos createNew e createFrom.

O createFrom é usado quando queremos criar uma instância da entidade a partir de dados que já existem, como por exemplo quando buscamos um video no banco de dados e queremos criar uma entidade a partir desses dados.

Criou a entidade de Thumbnail:

```typescript 
import { BaseEntity, BaseEntityProps } from '@src/core/entity/base.entity';
import { randomUUID } from 'crypto';

export interface ThumbnailEntityProps extends BaseEntityProps {
  url: string;
}

export class ThumbnailEntity extends BaseEntity {
  private url: ThumbnailEntityProps['url'];

  private constructor(data: ThumbnailEntityProps) {
    super(data);
  }

  static createNew(
    data: Omit<ThumbnailEntityProps, 'id' | 'createdAt' | 'updatedAt'>,
    id = randomUUID(),
  ): ThumbnailEntity {
    return new ThumbnailEntity({
      ...data,
      id,
      createdAt: new Date(),
      updatedAt: new Date(),
    });
  }

  static createFrom(data: ThumbnailEntityProps): ThumbnailEntity {
    return new ThumbnailEntity({
      id: data.id,
      url: data.url,
      createdAt: data.createdAt,
      updatedAt: data.updatedAt,
    });
  }

  getUrl(): ThumbnailEntityProps['url'] {
    return this.url;
  }

  serialize() {
    return {
      id: this.id,
      url: this.url,
      createdAt: this.createdAt,
      updatedAt: this.updatedAt,
    };
  }
}
```

Criou a entidade de Movie:

```typescript
import { randomUUID } from 'crypto';
import { VideoEntity } from './video.entity';
import { BaseEntity, BaseEntityProps } from '@src/core/entity/base.entity';
import { ThumbnailEntity } from '@src/core/entity/thumbnail.entity';

export interface MovieEntityProps extends BaseEntityProps {
  video: VideoEntity;
  thumbnail?: ThumbnailEntity;
}

export class MovieEntity extends BaseEntity {
  private video: MovieEntityProps['video'];
  private thumbnail?: MovieEntityProps['thumbnail'];

  private constructor(data: MovieEntityProps) {
    super(data);
  }

  static createNew(
    data: Omit<MovieEntityProps, 'id' | 'createdAt' | 'updatedAt'>,
    id = randomUUID(),
  ): MovieEntity {
    return new MovieEntity({
      ...data,
      id,
      createdAt: new Date(),
      updatedAt: new Date(),
    });
  }

  static createFrom(data: MovieEntityProps): MovieEntity {
    return new MovieEntity({
      id: data.id,
      video: data.video,
      createdAt: data.createdAt,
      updatedAt: data.updatedAt,
    });
  }

  serialize() {
    return {
      id: this.id,
      video: this.video.serialize(),
      createdAt: this.createdAt,
      updatedAt: this.updatedAt,
    };
  }
  addVideo(video: VideoEntity): void {
    this.video = video;
  }

  getVideo(): VideoEntity {
    return this.video;
  }
  addThumbnail(thumbnail: ThumbnailEntity): void {
    this.thumbnail = thumbnail;
  }

  getThumbnail(): ThumbnailEntity | undefined {
    return this.thumbnail;
  }
}
```

E criou a content entity que pode ser um movie ou um tvshow. por enquanto só tem o movie, mas no futuro vai ter o tvshow.

```typescript
import { randomUUID } from 'crypto';
import { MovieEntity } from './movie.entity';
import { BaseEntity, BaseEntityProps } from '@src/core/entity/base.entity';

export interface ContentEntityProps extends BaseEntityProps {
  media?: MovieEntity;
  type: ContentType;
  title: string;
  description: string;
}

// recurso para usar o enum do prisma.
export const ContentType: { [x: string]: 'MOVIE' | 'TV_SHOW' } = {
  MOVIE: 'MOVIE',
  TV_SHOW: 'TV_SHOW',
};

export type ContentType = (typeof ContentType)[keyof typeof ContentType];

export class ContentEntity extends BaseEntity {
  private media?: ContentEntityProps['media'];
  private type: ContentEntityProps['type'];
  private title: ContentEntityProps['title'];
  private description: ContentEntityProps['description'];

  private constructor(data: ContentEntityProps) {
    super(data);
  }

  static createNew(
    data: Omit<ContentEntityProps, 'id' | 'createdAt' | 'updatedAt'>,
    id = randomUUID(),
  ): ContentEntity {
    return new ContentEntity({
      id,
      media: data.media,
      type: data.type,
      title: data.title,
      description: data.description,
      createdAt: new Date(),
      updatedAt: new Date(),
    });
  }

  static createFrom(data: ContentEntityProps): ContentEntity {
    return new ContentEntity({
      id: data.id,
      media: data.media,
      type: data.type,
      title: data.title,
      description: data.description,
      createdAt: data.createdAt,
      updatedAt: data.updatedAt,
    });
  }

  serialize() {
    return {
      id: this.id,
      title: this.title,
      description: this.description,
      media: this.media?.serialize(),
      type: this.type,
      createdAt: this.createdAt,
      updatedAt: this.updatedAt,
    };
  }

  addMedia(media: MovieEntity): void {
    this.media = media;
  }

  getMedia(): MovieEntity | undefined {
    return this.media;
  }

  getType(): ContentType {
    return this.type;
  }

  getTitle(): string {
    return this.title;
  }

  getDescription(): string {
    return this.description;
  }
}
```

Criou o método ContentManagementService.createContent que recebe um dto de entrada e cria o content, o movie, o video e a thumbnail. E no final retorna um dto de saída.

```typescript
@Injectable()
export class ContentManagementService {
  constructor(private readonly contentRepository: ContentRepository) {}

  async createContent(createContentData: CreateContentData) {
    const content = ContentEntity.createNew({
      title: createContentData.title,
      description: createContentData.description,
      type: ContentType.MOVIE,
      media: MovieEntity.createNew({
        video: VideoEntity.createNew({
          url: createContentData.url,
          sizeInKb: createContentData.sizeInKb,
          duration: 100,
        }),
        thumbnail: ThumbnailEntity.createNew({
          url: createContentData.thumbnailUrl,
        }),
      }),
    });
    await this.contentRepository.create(content);
    return content;
  }
}
```
Neste ponto a service nao chegou ao banco de dados, o domínio está puro e independente do banco de dados.

-------------------------------------
# c2-s3 - Repositório

O DAO náo é suficiente mais pois agora temos uma entidade, a entidade pode usar uma ou multiplas tabelas do banco de dados, então vamos criar um repositório que vai lidar com a entidade e vai usar o DAO para persistir a entidade no banco de dados.

A vantagem de fazer desta forma é que pode mudar de banco de dados sem impactar o domínio, pois o repositório é que vai lidar com a persistência de dados.

Criou o repository/content.repository.ts que tem o método create que recebe uma entidade e persiste no banco de dados.

```typescript
import { Injectable } from '@nestjs/common';
import { Prisma } from '@prisma/client';
import { ContentEntity } from '@src/core/entity/content.entity';
import { MovieEntity } from '@src/core/entity/movie.entity';
import { ThumbnailEntity } from '@src/core/entity/thumbnail.entity';
import { VideoEntity } from '@src/core/entity/video.entity';
import { PrismaService } from '@src/persistence/prisma/prisma.service';

const contentInclude = Prisma.validator<Prisma.ContentInclude>()({
  Movie: {
    include: {
      Video: true,
      Thumbnail: true,
    },
  },
});
@Injectable()
export class ContentRepository {
  private readonly model: PrismaService['content'];

  constructor(prismaService: PrismaService) {
    this.model = prismaService.content;
  }

  async create(content: ContentEntity): Promise<ContentEntity> {
    try {
      const movie = content.getMedia();
      if (!movie) {
        throw new Error('Movie must be provided');
      }
      const video = movie.getVideo();

      await this.model.create({
        data: {
          id: content.getId(),
          title: content.getTitle(),
          description: content.getDescription(),
          type: content.getType(),
          createdAt: content.getCreatedAt(),
          updatedAt: content.getUpdatedAt(),
          Movie: {
            create: {
              id: movie.getId(),
              Video: {
                create: video.serialize(),
              },
              Thumbnail: {
                create: movie.getThumbnail()?.serialize(),
              },
            },
          },
        },
      });
      return content;
    } catch (error) {
      this.handleAndThrowError(error);
    }
  }

  async findById(id: string): Promise<ContentEntity | undefined> {
    try {
      const content = await this.model.findUnique({
        where: { id },
        include: {
          Movie: {
            include: { Video: true, Thumbnail: true },
          },
        },
      });
      if (!content) {
        return;
      }
      return this.mapToEntity(content);
    } catch (error) {}
  }

  private mapToEntity<
    T extends Prisma.ContentGetPayload<{
      include: typeof contentInclude;
    }>,
  >(content: T) {
    if (!content.Movie) {
      throw new Error('Movie must be defined');
    }

    const contentEntity = ContentEntity.createFrom({
      id: content.id,
      type: content.type,
      title: content.title,
      description: content.description,
      createdAt: new Date(content.createdAt),
      updatedAt: new Date(content.updatedAt),
    });
    if (this.isMovie(content) && content.Movie.Video) {
      contentEntity.addMedia(
        MovieEntity.createFrom({
          id: content.Movie.id,
          createdAt: new Date(content.Movie.createdAt),
          updatedAt: new Date(content.Movie.updatedAt),
          video: VideoEntity.createFrom({
            id: content.Movie.Video.id,
            url: content.Movie.Video.url,
            duration: content.Movie.Video.duration,
            sizeInKb: content.Movie.Video.sizeInKb,
            createdAt: new Date(content.Movie.Video.createdAt),
            updatedAt: new Date(content.Movie.Video.updatedAt),
          }),
        }),
      );
      if (content.Movie.Thumbnail) {
        contentEntity.getMedia()?.addThumbnail(
          ThumbnailEntity.createFrom({
            id: content.Movie.Thumbnail.id,
            url: content.Movie.Thumbnail.url,
            createdAt: new Date(content.Movie.Thumbnail.createdAt),
            updatedAt: new Date(content.Movie.Thumbnail.updatedAt),
          }),
        );
      }
    }
    return contentEntity;
  }

  private isMovie(content: unknown): content is Prisma.ContentGetPayload<{
    include: {
      Movie: {
        include: { Video: true };
      };
    };
  }> {
    if (typeof content === 'object' && content !== null && 'Movie' in content) {
      return true;
    }
    return false;
  }

  private extractErrorMessage(error: unknown): string {
    if (error instanceof Error && error.message) {
      return error.message;
    }
    return 'An unexpected error occurred.';
  }
  protected handleAndThrowError(error: unknown): never {
    const errorMessage = this.extractErrorMessage(error);
    if (error instanceof Prisma.PrismaClientValidationError) {
      throw new Error(error.message);
    }

    throw new Error(errorMessage);
  }
}
```

O Prisma força a ter mapeamentos mais complexos, pois ele nao tem classes, ele tem tabelas e relacionamentos, então para mapear para uma entidade de dominio que tem outras entidades dentro, precisa mapear manualmente.

Por regra usa o private readonly porque vai ficar privado até que surja uma necessidade de expor, e readonly porque nao quer que seja alterado.

Como por enquanto só estamos fazendo o movie, o método create só vai salvar o movie, mas no futuro vai ter o tvshow e vai ter que alterar o método create para lidar com o tvshow.

Na método create também usou o video.serialize() e o thumbnail.serialize() para pegar os dados do video e da thumbnail e salvar no banco de dados.

O método save recebe uma entidade, mapeia para o formato do banco de dados e salva no banco de dados, e depois retorna a entidade.

Se fizesse esse mapeamento na service, poderia passar direto para o DAO, depois vamos ver os tradeoffs de cada abordagem, mas por enquanto vamos mapear o domínio para o banco no repositório.

No futuro vamos separar os erros em erros que podem ser passados para a User Interface e erros que são internos da aplicação.

No catch passou a chamar o:
```typescript
    } catch (error) {
      this.handleAndThrowError(error);
    }
```

E injetou o ContentRepository no app.module.ts, e injetou o ContentRepository na ContentManagementService.

```typescript
@Module({
  imports: [],
  controllers: [ContentController],
  providers: [
    PrismaService,
    ContentManagementService,
    MediaPlayerService,
    ContentRepository,
  ],
})
export class AppModule {}
```

E deletou os arquivos de DAO que tinha antes.

--------------------------

# c2-s3 - Mapeamento Infra -> Domínio

Quando temos esse mapeamendo de lógica de negócio para banco de dados, o repositorio fica com a responsabilidade de mapear a entidade de domínio para o banco de dados, e vice-versa.
É legal pois a lógica de negócio consegue evoluir sem afetar o banco de dados, e o banco de dados consegue evoluir sem afetar a lógica de negócio. Mas adiciona uma camada de complexidade no mapeamento, pois o repositório precisa mapear a entidade de domínio para o banco de dados e vice-versa. 
Uma complexidade clássica é quando temos uma busca um pouco mais dinâmica, por exemplo usando o prisma. Vamos criar o findbyid:

```typescript
  async findById(id: string): Promise<ContentEntity | undefined> {
    try {
      const content = await this.model.findUnique({
        where: { id },
        include: {
          Movie: {
            include: { Video: true, Thumbnail: true },
          },
        },
      });
      if (!content) {
        return;
      }
      return this.mapToEntity(content);
    } catch (error) {}
  }
```

Como o banco devolve um content que tem o movie, e o movie tem o video e a thumbnail, precisamos mapear para a entidade de domínio que tem o content, que tem o movie, que tem o video e a thumbnail. E isso é feito no método mapToEntity.

```typescript
  private mapToEntity<
    T extends Prisma.ContentGetPayload<{
      include: typeof contentInclude;
    }>,
  >(content: T) {
    if (!content.Movie) {
      throw new Error('Movie must be defined');
    }

    const contentEntity = ContentEntity.createFrom({
      id: content.id,
      type: content.type,
      title: content.title,
      description: content.description,
      createdAt: new Date(content.createdAt),
      updatedAt: new Date(content.updatedAt),
    });
    if (this.isMovie(content) && content.Movie.Video) {
      contentEntity.addMedia(
        MovieEntity.createFrom({
          id: content.Movie.id,
          createdAt: new Date(content.Movie.createdAt),
          updatedAt: new Date(content.Movie.updatedAt),
          video: VideoEntity.createFrom({
            id: content.Movie.Video.id,
            url: content.Movie.Video.url,
            duration: content.Movie.Video.duration,
            sizeInKb: content.Movie.Video.sizeInKb,
            createdAt: new Date(content.Movie.Video.createdAt),
            updatedAt: new Date(content.Movie.Video.updatedAt),
          }),
        }),
      );
      if (content.Movie.Thumbnail) {
        contentEntity.getMedia()?.addThumbnail(
          ThumbnailEntity.createFrom({
            id: content.Movie.Thumbnail.id,
            url: content.Movie.Thumbnail.url,
            createdAt: new Date(content.Movie.Thumbnail.createdAt),
            updatedAt: new Date(content.Movie.Thumbnail.updatedAt),
          }),
        );
      }
    }
    return contentEntity;
  }
```

Usou o Prisma.validator para criar o contentInclude, que é usado no findUnique para incluir o movie, video e thumbnail.

```typescript
const contentInclude = Prisma.validator<Prisma.ContentInclude>()({
  Movie: {
    include: {
      Video: true,
      Thumbnail: true,
    },
  },
});
```

O content inclui um movie, o movie inclui um video e uma thumbnail, e o video e a thumbnail nao incluem mais nada.

![alt text](images/c2-s3-1.png)

O método isMovie é usado para verificar se o content é um movie, pois o content pode ser um movie ou um tvshow, e o tvshow nao tem video nem thumbnail.

```typescript
  private isMovie(content: unknown): content is Prisma.ContentGetPayload<{
    include: {
      Movie: {
        include: { Video: true };
      };
    };
  }> {
    if (typeof content === 'object' && content !== null && 'Movie' in content) {
      return true;
    }
    return false;
  }
```

No C# essa verificação teria a seguinte sintaxe:
```csharp 
private bool IsMovie(object content)
{
    return content is Content contentObj && contentObj.Movie != null;
}
```

A conclusao desta aula é que um método simples de busca por id, causa um mapeamento manual complexo, e que o repositório é o responsável por fazer esse mapeamento.

-----------------------------
# c2-s4 - Melhorias e Ajustes

criou o content.e2e-spec.ts para testar o content management que foi removido do video.e2e-spec.ts.

criou o método clear no repository para limpar o banco de dados, e usou no beforeEach do content.e2e-spec.ts.

Tirou o upload do video streaming.

Criou o VideoRepository e repetiu os mesmos métodos por estar usando o prisma precisou fazer tudo de novo.

Adicionou o videorepository no app.module.ts e injetou na media-player-service.

E criou a mediaplayer controller que vai usar a media-player-service para fazer o streaming do video.

Atualizou o bd com o npx prisma db push

Fez vários ajustes no teste e2e que ficaram quebrando e foi ajustando.

Teve que colocar os testes para rodar um depois do outro, pois um teste estava deletando tudo antes do outro rodar.
"test:e2e": "jest --config ./test/jest-e2e.json --runInBand"

--------------------------------
# c2-s4 - Considerações finais

Neste momento temos uma base de uma aplicacao com banco de dados, dominio, repositório, service e controller, com testes e2e. Mas ainda é uma arquitetura bem simples.

Uma conclusão que já podemos tirar é que não podemos usar DDD em tudo, neste caso usamos entidades para o core da aplicação e trouxemos algumas complexidades de mapeamento, agora vamos começar a simplificar e aplicar uma arquitetura evolutiva..

---------------------------------
# Porque arquiteturas não sobrevivem ao tempo
Fundamentos da Arquitetura Evolutiva

A evolução do software foi de Desktop, para Monolito, para Microserviços, para Serverless e vamos discutir no curso qual foi o próximo passo.

O padrão MVC Architecture Pattern que veio no início da web para simplificar a comunicação entre a view e a model, normalmente toda logica de negocio se concentra no model e as mudancas no model vazavam para a view e impactavam a view.

Ao mesmo tempo veio também o Domain Driven Design (DDD) que trouxe a separação de responsabilidades. E tem 2 partes basicamente que foram identificadas de serem as fontes dos problemas, 1 é as partes que não fazem parte da aplicação como uma api externa, banco de dados etc. Coisas que tem seu proprio ciclo de vida e normalmente usamos uma biblioteca. A outra parte é a parte que tem que ser sólida e que é o core da aplicação, que é a parte que tem que ser bem modelada e bem estruturada. 

Foi na mesma época que nasceu o ágil que foca muito em comunicação e colaboração.

O DDD foca mais na lógica de negócio, olha mais para a lógica de negócio e para as coisas que interagem com a lógica de negócio. E o livro DDD do Eric Evans foca muito na comunicação entre negócio e tecnologia.

O DDD separa em duas partes, estratégica e tática, a parte estratégica é mais voltada para o negócio e pensamos como vamos passar o negócio para o código, e a parte tática é se vamos ter um domain model mais complexo com entidades etc.

Hexagonal - Ports and Adapters Architecture

![alt text](./images/hexagonal.png)

Surgiu a arquitetura ports and adapters, com o objetivo de isolar a lógica de negócio das coisas externas. Temos a Aplication e Domain que são o core da aplicação, e temos os Adapters que são as coisas externas como banco de dados, api externa etc. E temos os Ports que são as interfaces que a aplicação expõe para os adapters.

O domain pode ficar dentro do aplication de forma isolada também.

Por volta de 2016, surgiu o termo Clean Architecture, que é uma evolução do Hexagonal, e tem a mesma ideia de isolar a lógica de negócio das coisas externas, mas com algumas diferenças. O Clean Architecture tem o conceito de camadas, onde a camada mais interna é o domain, e as camadas externas são os adapters. E o Clean Architecture tem o conceito de regras de dependência, onde as camadas externas podem depender das camadas internas, mas as camadas internas não podem depender das camadas externas.

![alt text](./images/clean-arch.png)

Hoje em dia temos uma complexidade de infra, normalmente tem um cluster kubernetes, pipeline, banco em nuvem, observabilidade, monitoramento etc.

![alt text](./images/modern-structure.png)

Pela experiencia do Waldemar as empresas grandes tem uma estrutura interna de serviços muito simples, a maioria nao tem domain model com entidade mas colocam bastante esforco na comunicacao entre servicos.

Qual é a motivação de implementarem microserviços?
Na maioria dos casos nao é necessidade de escala nem necessidade organizacional e sim pq o monolito é muito instável e o time não gosta de fazer mudança no monolito, então criam microserviços para isolar a mudança e ter mais estabilidade. Ou seja, uma decisão totalmente técnica.

O monolito é naturalmente degradável ao longo do tempo, ele vai ficando mais complexo e mais caro de manter.
O microserviço tem o problema de saber exatamente onde quebra a responsabilidade de cada time, normalmente tem conflito de responsabilidade entre os times, e o microserviço é mais caro de manter, pois tem que ter uma infraestrutura para cada microserviço.

Os dois normalmente terminam no "big ball of mud", que é um monolito com microserviços, e o time não sabe mais onde está a responsabilidade de cada coisa. O código fica muito entrelaçado e interdependente, e o time não consegue mais evoluir a aplicação.

Arquitetura Evolutiva é uma abordagem que foca em evoluir a arquitetura da aplicação ao longo do tempo, de acordo com as necessidades do negócio e da tecnologia. A ideia é começar com uma arquitetura simples e ir evoluindo conforme a aplicação cresce e as necessidades mudam.

Citou o livro "Building Evolutionary Architectures" do Neal Ford, Rebecca Parsons e Patrick Kua, que fala sobre como evoluir a arquitetura da aplicação ao longo do tempo. Mas chamou a atenção que o livro é mais voltado para microserviços.

-----------------------------
# Arquitetura Evolutiva

A arquitetura evolutiva é uma abordagem que foca em evoluir a arquitetura da aplicação ao longo do tempo, de acordo com as necessidades do negócio e da tecnologia. A ideia é começar com uma arquitetura simples e ir evoluindo conforme a aplicação cresce e as necessidades mudam ou novas tecnologias surgem.

Pessoas saem dos times, decisões técnicas são esquecidas, e a arquitetura vai se degradando ao longo do tempo. A arquitetura evolutiva foca em como evoluir a arquitetura da aplicação ao longo do tempo, de acordo com as necessidades do negócio e da tecnologia.

![alt text](./images/arquitetura-evolutiva.png)

O CD foi o tático do ágil, o devops aproximou a infra dos desenvolvedores, logo depois veio a conteinerização e observabilidade.

Um serviço de streaming deve ter escala, confiabilidade, baixa latencia, integridade, seguranca e o codebase deve escalar.
No dia 1 nao conseguimos pensar em todas essas coisas, por exemplo se precisamos de escala talvez vamos perder um pouco de integridade, talvez vamos usar um cache um nosql.
Será que todo o codebase precisa escalar? 
Segurança talvez para a parte de billing e autenticação, mas não para a parte de streaming, pois ela aumenta a latência.

Ou seja, faz sentido quebrar um problema grande em problemas menores.

![alt text](./images/arquitetura-evolutiva-1.png)

No streaming definimos que ele deve ter baixa latencia, escala e confiabilidade.
O billing pode abrir mao da latencia, nao tem problema demorar um pouco para aprovar uma compra, mas ele deve ser integro e seguro.
O codebase inteiro deve escalar.
O content management onde o conteúdo é salvo, deve ter integridade.
O identity precisa de baixa latencia, escala e confiabilidade.

A arquitetura evolutiva serve como um conjunto de **diretrizes** para garantir que a arquitetura está seguindo o caminho definido.

### Estratégias de Governança para Arquitetura Evolutiva

Vamos separar em 3 grupos, Manual, Semi-automático e Automático.

Na **manual** temos RFCs de tecnologia e estrutura, revisão dos bounded contexts, discutir monolitos, modulos ou micro servicos, os incidentes devem ter PostMortems e devem ser discutidos em retrospectivas, e o time deve ter um processo de revisão de código.

No **semi-automático** temos feature flags, chaos Engineering (testes de falha, derrubar máquinas, derrubar bancos de dados, derrubar serviços), testes de carga e Pen Testing no billing e subscription. Dessa forma podemos validar se o que definimos está no caminho certo.

No **automático** temos muitas ferramentas, para dependencias o snyk, estilo e padrao o lint, arquitetura o lint/ts-arch/archUnit, api - pact, swagger, observabilidade SLOs, Continuous Deployments, Test Coverage, Checagem de acoplamento estático e checagem de acoplamento dinâmico.
Para o C# podemos usar as ferramentas NDepend, ArchUnitNET, NetArchTest, ArchiMetrics, CodeIt.Right, SonarQube, StyleCop, FxCop, Roslyn Analyzers.

![alt text](./images/governanca-arquitetura.png)

Exemplo do livro building evolutionary architectures:

![alt text](./images/arquitetura-evolutiva-2.png)

Acoplamento estático sao servicos que a aplicacao depende quando iniciamos a aplicacao como por exemplo um banco de dados, e acoplamento dinamico sao servicos que a aplicacao depende quando estamos rodando a aplicacao como por exemplo uma api externa. Normalmente o acoplamento dinamico precisa de monitoramento continuo, pois a api externa pode cair e a aplicacao precisa lidar com isso.

Um caso de uso de arquitetura modular e transformar um monolito em um monolito modular, e depois em microserviços. O monolito modular é um monolito que tem uma arquitetura modular, onde cada módulo é independente e tem sua própria responsabilidade. E o microserviço é um serviço independente que tem sua própria responsabilidade.

No caso de uso, foram definidas diretrizes que os módulos não podem falar entre si, o módulo compartilhado nao pode importar nenhum modulo de dominio, o de domínio pode importar do compartilhado, os módulos nao podem compartilhar entre eles. E cada módulo pode substituir a tecnologia que o monolito usava.

Atividades que podem ser feitas.
Revisar constantemente o dominio da aplicacao
Revisar os fluxos
Adotar uma visao exploratória de mudança constante
Trade decisoes técnicas como experimento, escreva RFCs e volte na decisao um tempo depois.
Automatize a governança
Concorde no nível de acoplamento aceitável e acompanhe a sua evolução (desacoplar é bom, mas desacoplar demais é ruim e podemos aceitar um nível de acoplamento aceitável)

-------------------------------------------
# Pensando antes de fazer - Decisões técnicas

Chega um ponto que percebemos que tecnicamente não existe um mundo perfeito. Quanto mais senior ficamos, mais somos responsáveis por influenciar o ambiente ao nosso redor.

Liderança técnica é sobre influenciar o ambiente ao nosso redor, e não sobre ser o melhor programador. A gente sabe quando está deixando alguma coisa passar. Até como aprovar um Pull Request sem ir mais a fundo. Sempre vai ter pressão e sempre vai ter projeto caótico. As pessoas com bastante experiencia sempre estão prontas para contribuir, mesmo em situações caóticas. As situações são parecidas e os problemas são parecidos. Toda decisão técnica é uma jornada. 

Quando escrevemos uma RFC e o time concorda, a decisão sai de uma pessoa e passa a ser do time.

--------------------------------------------
# Definindo uma arquitetura sólida e flexível

Pode parecer contra intuitivo uma arquitetura sólida e flexível, mas é possível. 
As sugestões do Waldermar são:
- Iniciar com o mínimo possível de arquitetura, e ir evoluindo conforme a necessidade vem.
- Fazer uma RFC com a estrutura e pedir para as pessoas comentarem, definir regras de lint etc.


O padrão hexagonal por exemplo separar basicamente o código em 2 partes, lógica de negócio e o resto. Clean architetura também é parecido nesse sentido.
Waldemar sugeriu 3 partes, lógica de negócio, suporte e infraestrutura, que ficam entre a lógica de negócio e a infraestrutura pura totalmente externa. Infraestrutura pura é um módulo de banco de dados por exemplo, pode pegar e colocar em outro módulo que vai funcionar igual, observabilidade também é um bom exemplo.

Mostrou na imagem que criou a pasta src, nesta imagem já tem a pasta Module que por agora não vamos ter só um que é o do streaming que estamos trabalhando, e mostra as 3 camadas indiretas, Business Logic, Supporting Infrastructure / Adapters e Pure Infrastructure.
**Business Logic** temos o core com services e entities, quando estamos começando é muito difícil definir entidades.
**Supporting Infrastructure / Adapters** é a camada que vai ter os repositórios, controllers, resolvers, api clients, etc. 
Na estrutura que ele propoe, ele tem uma pasta http e dentro dela tem uma pasta rest, graphql e uma client. se tivesse um signalR ou um websocket, poderia ter uma pasta signalR e uma pasta websocket. E dentro de cada pasta teria os controllers, dtos, resolvers e types. Na pasta client ficam as apis externas. E também tem uma pasta persistence que tem o reposit``orio e se tiver models e entidade de banco de dados ficam nessa camada também, fora da camada de domínio.
Se tiver fila pode criar um diretòrio queues por exemplo.
**Pure Infrastructure** é a camada que vai ter o prisma, o banco de dados, o logging, o monitoring, etc.
Propos uma pasta Infra que tem as pastas de database, logging e monitoring, e cada uma dessas pastas tem a implementação de cada uma dessas funcionalidades. Por exemplo, na pasta database tem o prisma, mas poderia ter o typeorm, sequelize, etc. E na pasta logging poderia ter o winston, pino, log4js, etc. E na pasta monitoring poderia ter o prometheus, datadog, newrelic, etc.

![alt text](./images/arquitetura-solida-flexivel.png)


Deixou uma RFC de exemplo. 
https://github.com/tech-leads-club/fakeflix/discussions/29
Usou o discussions do github para registrar a RFC.

===================================================

**Tema**: Arquitetura Geral
**Número do RFC**: 06
**Data de início**: 22/08/2023
**Responsável**: @waldemarnt 
**Contribuidor**: @wcalderipe 

## Background

Enquanto vamos implementando o código do curso e explorando e aprendendo mais sobre o domínio de streaming de vídeos, já podemos ter uma ideia do que será necessário ao nível de arquitetura, que nos permite setar algumas guidelines para a estrutura da aplicação.

Muito dessa estrutura sugerida vem de Domain Driven Design (DDD), Hexagonal Architecture (Ports and Adapters) e Clean Architecture, a estrutura sugerida é intencionalmente similar, só que não adota inteiramente um padrão, pois pelo que entendemos até agora não será necessário. Mas ela deixa aberta a porta para aplicar mais a risca conceitos tanto de DDD ou Hexagonal, ou outros padrões similares onde o domínio é o centro da aplicação.

## Por que não adotar DDD e Hexagonal ao pé da letra?

Primeiramente padrões são guias e devem ser adotados para resolver um problema, primeiro devemos entender o problema para ai, sim, escolher as ferramentas. 
O DDD é separado em dois, **estratégico**, ou seja, o mapeamento do negócio, e esse, sim, vemos adotando https://github.com/tech-leads-club/fakeflix/discussions/12 e adotamos no dia a dia. 
E **tático**, que é onde a implementação reflete o negócio com regras de domínio nas entidades e um foco grande em isolamento do domínio. Essa separação existe inclusive para deixar flexível para quem for implementar escolher o quanto deseja adotar do DDD.

O domínio de streaming não tem regras de negócio complexas e sim várias integrações, como processamento de vídeo e etc. Por isso optamos por usar uma arquitetura de camada onde o core da aplicação fica separado de toda a parte de infraestrutura e provedores de funcionalidades como APIs para processamento de vídeo, etc., esse é o nosso foco. Mas sem adotar conceitos mais complexos de DDD como aggregates.
Isso não significa que nos módulos futuros não vamos adotar mais coisas do DDD, se vermos que o dominio se torna complexo nos módulos seguintes, como o Identity e User Preferences, a nossa estrutura permite adotarmos mais coisas sem nenhuma mudança.

### Hexagonal Architecture

Inicialmente tínhamos até decidido utilizar Hexagonal ao pé da letra para tudo como foi decidido aqui https://github.com/tech-leads-club/fakeflix/discussions/5 mas depois revertemos, pois Hexagonal sugere Inversão de dependência para tudo que está fora do core da aplicação, o que permite isolar completamente o core, pois as coisas internas vão depender sempre de abstrações, mas traz complexidade. 
Sugiro seguirmos a estrutura de camadas proposta pela Hexagonal, mas evitar inversão de dependência e somente utilizar quando for necessário, por exemplo, quando uma dependência tiver mais de uma opção. A estrutura em si vai proteger o domínio de mudanças da maneira que estamos implementando, então adotar ou não inversão de dependência não mudaria o resultado.


## Arquitetura e estrutura sugerida
<img width="874" alt="Screen Shot 2024-05-05 at 4 17 55 pm" src="https://github.com/tech-leads-club/fakeflix/assets/5835706/cfb6290d-fc91-4364-bea2-56f9ed9556bc">


|#| Descrição |
|--|--|
|**SRC**  | Nível raiz|
|Module  |Englobam a lógica referente ao algum contexto do domínio|
|Shared  |Módulos e classes compartilhadas.|
|**Nivel Shared**|SRC->Shared|
|Lib  |Classes de suporte compartilhadas que não são módulos, como exceptions e constants e coisas do Nest como filters e guards compartilhados|
|Module  |Módulos compartilhados, normalmente infraestrutura como Logging, Database, Monitoring etc.|
|**Nível Domain Module**| SRC->Module |
|Core  |Logica de negócio. O que fica dentro de domain:Entidades: Entidade ,Value Objects, Services,Interfaces|
|Http  |Http é uma cama de infra responsável por todas as entradas e saídas http, dentro dela ficam: Resolvers e Controllers e  APIClients: Responsáveis pelas chamadas externas para outras APIs e servem como uma anti-corruption layer.|
|Persistence  |Camada responsável pela persistência, onde ficam Repository, DB Models, entities e types|
|Infra  |Camada de infraestrutura pura, normalmente com loógica genérica que pode ser aplicada a qualquer aplicação, como conexão com o banco de dados, logging, config, monitoring.|

## Perguntas em aberto

### Deveríamos separar o core em application e domain?
Na hexagonal architecture a camada de _application_ fica entre o mundo externo e o domínio, os serviços ficam definidos nela, por exemplo, chamada para repositórios e APIs externas ficam nessa camada, e no domínio ficam somente entidades, value objects e coisas específicas do domínio.

Eu não vejo necessidade de separar isso nesse momento, a camada de services ja vai fazer esse papel, e caso notemos que estamos acumulando muita complexidade nos services podemos separar eles para uma camada e deixar isso mais claro na estrutura.

===================================================

---------------------------------------------------

# Escolhendo um banco de dados e ORM

Essa decisão normalmente é tomada no início do projeto, no nosso caso estamos construindo um streaming de vídeo e supomos que vai precisar escalar, baixa latência, confiabilidade, integridade, segurança e a primeira vista podemos pensar que certamente um banco de dados relacional não vai atender o serviço de streaming, e normalmente é quando começam os over engineering. 
Normalmente nao estamos pensando na arquitetura evolutiva nesse momento. E começar com um banco de dados relacional, principalmente o PostgreSQL conseguimos ir muito longe e acomodar muitos casos de uso, quando nao sabemos ainda se o banco vai ser um gargalo da aplicação.

Na arquitetura evolutiva cada domínio é separado em subdomínios e cada subdomínio pode ter seu próprio banco de dados de acordo com a necessidade de escala. Quando chegarmos no momento que a parte de streaming chegar no limite da escala, podemos passar para algo mais performático.

Nesse curso vamos trocar o Postgres para o DynamoDB, quando se tem muita escala isso justifica.

Otimizar muito cedo pode nao fazer sentido, no serviço de streaming pode ser que uma CDN resolva melhor o problema que trocar o banco.

Começar com a complexidade maior significa que a pessoa não é um bom líder técnico.

A escolha de um ORM também leva muita discussão, deixou uma RFC de exemplo e um vídeo que compara o Prisma com o TypeORM.

O ORM toca várias partes da arquitetura, no content management não precisa de tanta escala, mas no streaming precisa de muita escala e pouca complexidade.

Podemos ter módulos especializados com ORMs mais especializados.


https://youtube.com/watch?v=FIG3xjgnicg&source_ve_path=OTY3MTQ&embeds_referring_euri=https%3A%2F%2Fwww.techleads.club%2F


===================================================
# Prisma vs TypeORM

**Tema**: Arquitetura Geral
**Número do RFC**: 07
**Data de início**: 03/02/2023
**Responsável**: @waldemarnt  
**Contribuidor**: @wcalderipe 
**Decisão**:  Utilizar Prisma e TypeORM em diferentes módulos para ter uma comparação real durante o curso.

## Resumo

Esta RFC serve para comparar os dois mais famosos ORMs de Node.js atuais no mercado e o resultado dessa decisão é o que será utilizado no curso Aplicações Enterprise com Node.js. A opção escolhida deve seguir os seguintes critérios:

- Maturidade e estabilidade
- Apoio da comunidade
- Suporte de longo prazo
- Experiência dos criadores do curso com a ferramenta

Tanto eu quanto o William já trabalhamos com ambas em grande escala e eu vou compilar nesta RFC os prós e contras de cada um para nos ajudar a chegar em uma decisão.

## Problema

Desde que começamos a trabalhar no curso, temos utilizado o Prisma como ORM, pois também o temos usado em aplicações de grande escala para avaliação. Enquanto os pontos a favor do Prisma são praticamente inquestionáveis, como:

- Segurança de tipo
- Boa experiência de desenvolvimento
- Ótima experiencia com migrações (migrations)

Os pontos negativos são muito preocupantes e limitantes, sendo os principais:

- Falta de suporte para joins
- Falta de estabilidade e constantes alterações na API
- Dificuldade de trabalho com modelos de OOP
- Falta de flexibilidade no QueryBuilder

Para falarmos desses problemas precisamos entender como o Prisma funciona internamente primeiro:
![O1lwo0v](https://github.com/tech-leads-club/fakeflix/assets/5835706/518297a3-5cce-43d3-89eb-43c59c82a737)


A missão do Prisma é ser o ORM da próxima geração, permitindo conectar múltiplas fontes de dados de forma simples. Com isso em mente, o Prisma tem um [motor próprio escrito em Rust](https://www.prisma.io/docs/orm/more/under-the-hood/engines), que fica entre o Prisma Client e a fonte de dados, por exemplo, PostgreSQL.

Dessa maneira, eles conseguem oferecer uma API similar que se conecta a diferentes bancos de dados.

Essa tentativa de generalização tem um custo, pois cada banco de dados tem suas peculiaridades. Inclusive, um dos desenvolvedores do Prisma fala sobre isso [nessa palestra](https://youtu.be/RAoXdyI_PH4?si=W2fuZCfE32SnupG1).

O Prisma já passou por muitas mudanças na API e atualizações, e os desafios de criar esse motor "agnóstico" são muitos. Um dos mais conhecidos é a falta de suporte a "joins" para bancos de dados relacionais.

### Falta de suporte a joins

O benefício dos bancos de dados relacionais reside na capacidade de buscar dados relacionados com alta performance. O Prisma, por muito tempo, assumiu que seria possível emular joins em memória com a mesma performance que o banco de dados faz. Uma query como essa, por exemplo, irá gerar no mínimo 5 chamadas ao banco de dados:

```jsx
const content = await this.model.findUnique({
        where: { id },
        include: {
          Thumbnail: true,
          Movie: {
            include: { Video: true },
          },
        },
      });
```

Mas, depois de muita reclamação, eles acabaram aceitando que estavam errados e começaram a trabalhar no suporte a joins na API, [veja o feedback sobre a feature recente que suporta joins aqui](https://github.com/prisma/prisma/discussions/22288).

O suporte a joins ainda está longe de ser estável, mas, pelo menos, ele leva o Prisma na direção certa.

Porém, ao mesmo tempo, isso mostra uma imaturidade do ORM para ser utilizado em grande escala em produção, pois ainda estão trabalhando na arquitetura de coisas básicas necessárias em bancos de dados relacionais.

### Falta de estabilidade e constante atualizações na API

O Prisma está em constante desenvolvimento e redesign, e as mudanças ocorrem muito rapidamente. Atualmente, ele está na versão 5.9, tendo passado por aproximadamente cinco grandes atualizações nos últimos dois anos, com grandes alterações que exigem migração. Este tipo de migração em um cenário empresarial é muito caro. Pelos meus cálculos, para se manter atualizado com o Prisma e lidar com as constantes mudanças, é necessário atualizar a cada dois meses.

### Dificuldade de trabalho com modelo Orientado a Objetos

Diferente do TypeOrm, o Prisma não trabalha com classes, ele gera os tipos baseados no esquema do banco de dados e são na maioria interfaces e types do Typescript.

Isso tem uma vantagem, pois traz segurança de que os tipos mapeiam para o esquema do banco de dados, mas dificulta muito a generalização e a utilização de design patterns como repository e entidades.

Nessa discussão, por exemplo, é discutido como fazer um Repository genérico com o Prisma [https://github.com/prisma/prisma/discussions/3929](https://github.com/prisma/prisma/discussions/3929) e até hoje não tem uma resposta satisfatória, ou é necessário escrever muito código com types complexos e difícil de manter, ou não adotar uma generalização e escrever todas as operações de banco de dados do zero, isso dificulta bastante o design de software Enterprise onde normalmente se generaliza a camada de acesso ao banco de dados para evitar repetição. Por exemplo, é muito comum ter um `findById` em um repositório padrão que todos que estendem podem utilizar. Esse caso de uso simples, com o prisma, é uma dor de cabeça.

### Falta de flexibilidade no QueryBuilder

Depois de ver os pontos negativos acima, muitos imaginam que o Prisma deve oferecer um QueryBuilder flexível que permita contornar as limitações como joins, fazendo uma busca manual e segura. Mas esse não é o caso, o QueryBuilder do Prisma não é flexível a esse ponto e a única saída é utilizar o Query Raw que é simplesmente escrever uma query pura, sem tipagem, sem nada, basicamente não utilizar o Prisma, o que é perigoso e não faz sentido.

## TypeORM

A segunda opção que temos é utilizar o já conhecido TypeORM. O TypeORM já vem sendo utilizado pela comunidade há muitos anos e, embora ele não se proponha a fazer algo tão avançado quanto o Prisma, ele é flexível o suficiente para permitir casos de uso mais complexos e ainda manter uma boa performance.

A grande diferença do TypeORM para o Prisma é que o Prisma gera os tipos a partir do banco de dados e o TypeORM é declarativo, ou seja, é necessário definir os tipos manualmente no código e não existe uma garantia de que esses tipos estão mapeados para o que está definido no schema do banco de dados.

Outra diferença é a flexibilidade na busca, os dois exemplos abaixo:

```jsx
const content = await this.model.findOne(id, {
  relations: ["Thumbnail", "Movie", "Movie.Video"],
});
```

```jsx
const content = await this.model
  .createQueryBuilder("content")
  .leftJoinAndSelect("content.Thumbnail", "thumbnail")
  .leftJoinAndSelect("content.Movie", "movie")
  .leftJoinAndSelect("movie.Video", "video")
  .where("content.id = :id", { id })
  .getOne();
```

Vão utilizar joins e o QueryBuilder oferece uma grande flexibilidade na busca sem ter que utilizar uma query raw.

O TypeORM também teve seus problemas ao longo dos anos e a principal preocupação é a falta de suporte, como podemos ver aqui https://github.com/typeorm/typeorm/issues/3267 o projeto enfrenta dificuldades, mas até o momento vem sido mantido ativamente pela comunidade.

## Decisão

| Titulo                  | TypeORM                                                                                                                                | Prisma                                                                                                                                           |
|:-----------------------|:---------------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------|
| Maturidade             | ✅                                                                                                                                     | ❗️ Mudanças constantes a API e rearquiteturas internas com grandes breaking changes                                                              |
| Manutenção e suporte   | ❗️ Mantido pela comunidade, cada vez menos suporte dos fundadores.                                                                      | ✅ Time ativo                                                                                                                                     |
| Developer Experience   | ❗️ Definição de types manuais acaba necessitando muito trabalho manual e não garante type safety. Mas o QueryBuilder é super flexivel. | ❗️ Dificuldade de trabalhar com modelos OOP dificulta a generalização, e a falta de flexibilidade no QueryBuilder limita os casos de uso.        |
| Performance            | ✅                                                                                                                                     | ❗️ Falta de joins e multiplas chamadas ao banco de dados afeta performance e outras coisas como numero de conexões, causando diversos problemas. |
| Flexibilidade na busca | ✅                                                                                                                                     | ❗️                                                                                                                                               |
| Type Safety            | ❗️                                                                                                                                     | ✅                                                                                                                                               |
| Migrações              |  ✅                                                                                                                                      | ✅                                                                                                                                               |


Baseado nos pontos acima, **sugiro não utilizar o Prisma em produção para aplicações Enterprise no momento**, e também não utilizá-lo no curso nesta primeira versão.

**Gostaria de ouvir a sugestão de vocês sobre o assunto**. Estou aberto a utilizá-lo sem problemas; independente da decisão, vou falar dessa comparação no curso.
Exemplo da utilização do TypeORM pode ser encontrado aqui https://github.com/tech-leads-club/fakeflix/pull/35

Acredito que o Prisma tem tudo para se tornar o ORM padrão de Node.js em alguns anos, mas ainda está sendo desenvolvido e está longe de ser estável para casos de uso Enterprise, onde se precisa de grande suporte, estabilidade e flexibilidade.

Caso decidamos utilizar o TypeORM, vou explorar a ideia de utilizar o Prisma somente para administrar o schema e gerar as migrações, pois essa parte ele facilita muito e não impacta a aplicação em si.

## Decisão

Baseado na nossa discussão decidi utilizar os dois no curso em módulos diferentes para mostrar comparações lado a lado das coisas que discutimos na RFC, acho que isso vai ter grande valor para a  comunidade.

============================================================

A decisão inicial foi pelo TypeORM. Depois vamos usar o Prisma em outro módulo.

------------------------------------------------------------

# Modelagem de Domínio - DDD estratégico 

A modelagem de domínio é uma técnica que nos permite entender melhor o negócio e criar uma arquitetura que seja mais fácil de evoluir. O DDD estratégico nos ajuda a identificar os subdomínios do negócio e criar uma arquitetura que seja mais fácil de evoluir.

Pode ser feito de várias formas, uma sugestão é um **event storming**, que discute fluxo a fluxo de cada ação do negócio, e identifica os subdomínios e as entidades que fazem parte de cada subdomínio.

------------------------------------------------------------

# Rest x GraphQL

Todas as decisões técnicas importantes devem ser registradas, no futuro podemos revisitar as decisões e lembrar do contexto.

Mostrou essa RFC de exemplo

https://github.com/tech-leads-club/fakeflix/discussions/4

Passou pelos pontos como por exemplo que no serviço de streaming é importante listar apenas os campos que deseja, por exemplo titulo e descrição, e não todos os campos. Mas se a API for pública o GraphQL tem uma curva de aprendizagem maior, não é tão comum como o REST.

Nesse caso adotou pois tinha vantagens para o projeto e seria um conteúdo novo para a comunidade, por isso formalizou a decisão e os motivos que levaram a decisão.

Principalmente em software open source tem RFC para tudo.

------------------------------------------------------------

# Construindo o suficiente
c3-s1

Módulos de infraestrutura - Config com type safety
O uso do Zod no módulo de configuração do NestJS oferece várias vantagens significativas:

Validação de Esquema: Zod permite definir esquemas de validação robustos para as configurações. Isso garante que todas as configurações carregadas sejam validadas contra um esquema predefinido, ajudando a capturar erros de configuração logo no início do processo.

Tipo de Segurança: A integração com TypeScript proporciona uma verificação de tipos estática. Isso significa que você pode ter certeza de que suas configurações estão seguindo os tipos esperados, reduzindo a possibilidade de erros em tempo de execução.

Facilidade de Uso: Zod tem uma sintaxe simples e intuitiva para definir esquemas de validação. Isso facilita a criação e manutenção de validações complexas sem adicionar muita sobrecarga ao código.

Mensagens de Erro Detalhadas: Quando ocorre uma falha de validação, Zod fornece mensagens de erro detalhadas que ajudam a identificar exatamente onde e por que a validação falhou, tornando a depuração mais fácil e rápida.

Flexibilidade e Extensibilidade: Zod é altamente flexível e pode ser facilmente estendido para acomodar validações personalizadas. Isso permite adaptar a ferramenta às necessidades específicas do seu projeto.

Integração Transparente: Integrar Zod com o módulo de configuração do NestJS é direto e não requer alterações significativas na estrutura do projeto. Ele se encaixa bem com a arquitetura e as práticas recomendadas do NestJS.

Garantia de Consistência: Com Zod, você pode garantir que as configurações carregadas são consistentes em todos os ambientes (desenvolvimento, teste, produção), uma vez que todas passam pelas mesmas regras de validação.

Em resumo, o uso de Zod no módulo de configuração do NestJS melhora a segurança, a confiabilidade e a manutenção das configurações do aplicativo, ao mesmo tempo, em que proporciona uma experiência de desenvolvimento mais eficiente e agradável.

Links

Etapa do curso - https://github.com/tech-leads-club/enterprise-apps-classes/tree/c3-s1

Criou um diretório infra atualizou o .env para:

```bash
NODE_ENV=development

PORT=3000

DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_USERNAME=postgres
DATABASE_PASSWORD=postgres
DATABASE_NAME=fakeflix
DATABASE_URL=postgresql://${DATABASE_USERNAME}:${DATABASE_PASSWORD}@${DATABASE_HOST}:${DATABASE_PORT}/${DATABASE_NAME}?schema=public
```

E criou o .env.default e o .env.test e colocou o .env no .gitignore.

Criou um config.module.ts:

```typescript
/* eslint-disable no-restricted-imports */
import { DynamicModule } from '@nestjs/common';
import {
  ConfigModule as NestConfigModule,
  ConfigModuleOptions as NestConfigModuleOptions,
} from '@nestjs/config';
import { ConfigService } from './service/config.service';
import { factory } from '@src/infra/module/config/util/config.factory';

export class ConfigModule {
  static forRoot(options?: NestConfigModuleOptions): DynamicModule {
    return {
      module: ConfigModule,
      imports: [
        NestConfigModule.forRoot({
          ...options,
          // See https://docs.nestjs.com/techniques/configuration#expandable-variables
          expandVariables: true,
          load: options?.load ? [factory, ...options.load] : [factory],
        }),
      ],
      providers: [ConfigService],
      exports: [ConfigService],
    };
  }
}
```

E criou também o config.service.ts:

```typescript
import { Injectable } from '@nestjs/common';
// eslint-disable-next-line no-restricted-imports
import {
  ConfigService as NestConfigService,
  Path,
  PathValue,
} from '@nestjs/config';
import { Config } from '../util/config.type';

/**
 * This service extends the NestConfigService to enforce `WasValidated` to be
 * true (2nd generic argument). Thus, ensuring `get` method return type will
 * always return a value instead of `T | undefined`
 *
 * See
 * - https://docs.nestjs.com/techniques/configuration#using-the-configservice
 * - https://docs.nestjs.com/techniques/configuration#custom-configuration-files
 * - https://github.com/nestjs/config/blob/8f519ac78f9139e0dd4ee26eb97f73344c0237e8/lib/config.service.ts#L34-L35
 */
@Injectable()
export class ConfigService<C = Config> extends NestConfigService<C, true> {
  /**
   * Override the `get` method to use the configuration schema type to
   * autocomplete the property path and always return the right type for it.
   *
   * This strict typing validation makes impossible to:
   * 1. Access a property that does not exist in the configuration schema.
   * 2. Cast a property to a different type than the one defined in the
   *    configuration schema.
   */
  override get<P extends Path<C>>(propertyPath: P): PathValue<C, P> {
    return super.get(propertyPath, { infer: true });
  }
}
```

Esse service extende o ConfigService do NestJS e adiciona tipagem para o schema de configuração, assim conseguimos ter autocomplete e validação de tipos. E o infer: true faz com que o retorno do get seja sempre o tipo correto, e não mais T | undefined. E checa que o tipo existe no schema de configuração, assim conseguimos ter segurança de tipo e evitar erros de digitação.

E criou também o config.schema.ts:

```typescript 
import { z } from 'zod';

export const environmentSchema = z.enum(['test', 'development', 'production']);

export const databaseSchema = z.object({
  host: z.string(),
  database: z.string(),
  password: z.string(),
  port: z.coerce.number(),
  url: z.string().startsWith('postgresql://'),
  username: z.string(),
});

export const configSchema = z.object({
  env: environmentSchema,
  port: z.coerce.number().positive().int(),
  database: databaseSchema,
});
```

Esse zod configura os ambientes, teremos o teste, desenvolvimento e produção, e valida o banco de dados, garantindo que o host, database, password, port, url e username sejam do tipo correto. E valida também a porta da aplicação.

Criou também o config.type.ts:

```typescript
import {
  configSchema,
  environmentSchema,
} from '@src/infra/module/config/util/config.schema';
import { z } from 'zod';

export type Environment = z.infer<typeof environmentSchema>;

export type Config = z.infer<typeof configSchema>;
```

O config.type.ts exporta os tipos inferidos do zod, assim conseguimos ter tipagem para o schema de configuração.

E para concluir criamos a factory.ts:

```typescript
import { ConfigException } from '../exception/config.exception';
import { configSchema } from './config.schema';
import { Config } from './config.type';

export const factory = (): Config => {
  const result = configSchema.safeParse({
    env: process.env.NODE_ENV,
    port: process.env.PORT,
    database: {
      host: process.env.DATABASE_HOST,
      database: process.env.DATABASE_NAME,
      password: process.env.DATABASE_PASSWORD,
      port: process.env.DATABASE_PORT,
      url: process.env.DATABASE_URL,
      username: process.env.DATABASE_USERNAME,
    },
  });

  if (result.success) {
    return result.data;
  }

  throw new ConfigException(
    `Invalid application configuration: ${result.error.message}`,
  );
};
```

Com o módulo de config vamos ler as variáveis de ambiente uma vez e passar para o resto da aplicação, e com a validação do zod vamos garantir que as variáveis de ambiente estão corretas e com os tipos corretos. E caso alguma variável de ambiente esteja faltando ou com o tipo errado, vamos lançar uma exceção e parar a aplicação.

E criou uma ConfigException para lançar quando a configuração estiver inválida:

```typescript
export class ConfigException extends Error {}
```

Dessa forma vai isolar os erros de configuração.

E passou o ConfigModule no app.module.ts:

```typescript
import { Module } from '@nestjs/common';
import { PrismaService } from '@src/persistence/prisma/prisma.service';
import { ContentController } from '@src/http/rest/controller/content.controller';
import { ContentManagementService } from '@src/core/service/content-management.service';
import { MediaPlayerService } from '@src/core/service/media-player.service';
import { ContentRepository } from '@src/persistence/repository/content.repository';
import { VideoRepository } from '@src/persistence/repository/video.repository';
import { MediaPlayerController } from '@src/http/rest/controller/media-player.controller';
import { ConfigModule } from '@src/infra/module/config/config.module';

@Module({
  imports: [ConfigModule.forRoot()],
  controllers: [ContentController, MediaPlayerController],
  providers: [
    PrismaService,
    ContentManagementService,
    MediaPlayerService,
    ContentRepository,
    VideoRepository,
  ],
})
export class AppModule {}
```

E executou a aplicação para testar que tudo funcionava com o comando:

```bash
yarn start:dev
```

Como nao consegui instalar o yarn na devbox, usei o npm.

Para usar a config no teste, critou o jest.shared.ts:

```typescript
export default {
  moduleFileExtensions: ['js', 'json', 'ts'],
  rootDir: '..',
  testEnvironment: 'node',
  moduleNameMapper: {
    '^@src/(.*)$': '<rootDir>/src/$1',
    '^@database/(.*)$': '<rootDir>/database/$1',
    '^@testInfra/(.*)$': '<rootDir>/test/$1',
  },
  transform: {
    '^.+\\.(t|j)s$': 'ts-jest',
  },
  setupFiles: ['<rootDir>/test/setup.ts'],
  verbose: true,
  resetMocks: true,
};
```

Comparando com o jest-e2e.json que tinhamos antes, esse nao tem o testRegex, pois os testes vao usar ele para pegar a configuração e depois rodar os testes. Esse arquivo nao sabe rodar testes.

E para rodar os testes e2e, criou o jest-e2e.json:

```typescript
import config from './jest.shared';

export default {
  ...config,
  testMatch: ['<rootDir>/src/__test__/e2e/*.spec.ts'],
};
```
E também criou o setup.ts:

```typescript
import dotenv from 'dotenv';
import fs from 'fs';

const testEnvFile = `.env.test`;
const envFile = `.env`;

if (!fs.existsSync(envFile)) {
  throw new Error('.env file not found');
}

// Ensure a test environment variable file exists because of the override config
// loading mechanics below.
if (!fs.existsSync(testEnvFile)) {
  throw new Error('.env.test file found');
}

// We don't want to have two dotenv files that are exactly the same, so we
// override the default with .env.test.
//
// If a .env.test file is not found, the DATABASE_URL will fallback to the
// default. Consequently, you'll lose your development database during the
// integration tests teardown. Hence, the check above.
dotenv.config({ path: envFile });
dotenv.config({ path: testEnvFile, override: true });
```

Had to adjust .env to run

```
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/fakeflix?schema=public"
NODE_ENV=development
PORT=3000
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_USERNAME=postgres
DATABASE_PASSWORD=postgres
DATABASE_NAME=fakeflix
```

**Explicação do professor:** Configuração também é uma entrada externa e deve ser validada na inicialização, em vez de deixar valores ausentes ou inválidos causarem falhas difíceis de diagnosticar mais tarde. Separar `.env`, `.env.test` e `.env.default` ajuda a isolar ambientes; os testes também precisam garantir que nunca usem acidentalmente o banco de desenvolvimento.

-------------------------------------------------------
Módulos de infraestrutura - Banco de dados

=======================================================
Benefícios de Usar TypeORM com NestJS

Integração Natural: TypeORM integra-se perfeitamente com o NestJS, que é construído sobre TypeScript. Isso significa que você pode tirar proveito de todos os recursos do TypeScript, como verificação de tipos e intelliSense, o que resulta em um desenvolvimento mais eficiente e menos propenso a erros.

Modelo de Programação Orientado a Objetos: TypeORM permite que você trabalhe com bancos de dados usando uma abordagem orientada a objetos. Isso significa que você pode definir entidades como classes e utilizar essas classes diretamente nas suas operações de banco de dados, o que é intuitivo para desenvolvedores familiarizados com programação orientada a objetos.

Migrações de Banco de Dados: TypeORM fornece ferramentas para gerenciar migrações de banco de dados, facilitando a evolução do esquema do banco de dados ao longo do tempo sem perda de dados ou necessidade de intervenções manuais complicadas.

Abstração e Simplificação: TypeORM abstrai muitos dos detalhes complicados de manipulação de SQL, permitindo que os desenvolvedores se concentrem mais na lógica de negócio do que nos detalhes de implementação do banco de dados.

Suporte a Múltiplos Bancos de Dados: TypeORM suporta diversos tipos de bancos de dados, como MySQL, PostgreSQL, SQLite, entre outros, o que proporciona flexibilidade na escolha do banco de dados que melhor se adapta às necessidades do seu projeto.

Importância de Criar um Módulo Wrapper para TypeORM

Centralização da Configuração: Um módulo wrapper permite centralizar toda a configuração do TypeORM em um único lugar. Isso torna a gestão das configurações do banco de dados mais fácil e reduz a repetição de código.

Facilidade de Manutenção: Com um módulo wrapper, qualquer mudança na configuração do TypeORM (como a alteração das credenciais do banco de dados ou opções de conexão) pode ser feita em um único lugar, facilitando a manutenção do código.

Encapsulamento: Criar um módulo wrapper permite encapsular a lógica de inicialização e configuração do TypeORM, promovendo uma separação clara entre a lógica de infraestrutura e a lógica de negócio.

Reutilização: Um módulo bem definido pode ser facilmente reutilizado em diferentes partes do projeto ou mesmo em outros projetos, promovendo a reutilização de código e a consistência nas práticas de configuração.

Customização: O wrapper permite adicionar lógica personalizada à inicialização do TypeORM, como a adição de middlewares ou plugins específicos que você queira aplicar a todas as conexões de banco de dados.

Melhores Práticas de NestJS: Seguir a prática de criar módulos wrappers está alinhado com a filosofia de modularidade e injeção de dependências do NestJS, o que resulta em um código mais organizado e modular.

Em resumo, usar TypeORM com NestJS oferece uma integração poderosa e intuitiva para manipulação de bancos de dados, enquanto criar um módulo wrapper para o TypeORM simplifica a configuração, manutenção e reutilização do código, resultando em um projeto mais robusto e fácil de gerenciar.

Links

Código dessa parte https://github.com/tech-leads-club/enterprise-apps-classes/tree/c3-s2

Comparação de mudanças com a parte anterior https://github.com/tech-leads-club/enterprise-apps-classes/compare/c3-s1...c3-s2

**Explicação do professor:** TypeORM oferece uma forma orientada a objetos de mapear tabelas e relações, mas o ORM continua sendo um detalhe de infraestrutura. Um módulo wrapper concentra a configuração do Nest e evita espalhar dependências e setup do TypeORM pelos módulos de domínio.

=======================================================

Mencionou que ainda vai usar o typeorm e no futuro vai voltar a usar o prisma.
Instalou o typeorm:
```bash
yarn add typeorm typeorm-extension
```

deleteou o schema.prisma e o prisma.service.ts e deletou o package.json

E vai ter que alterar o content.repositor e o video.repository para usar o typeorm.

No typeorm temos entidades e repository. O repository é feito para manipular entidades quando temos um domínio. No contexto do typeorm uma tabela é uma entidade, por isso que ele chama de entidade. No nosso domínio uma entidade de banco de dados é uma parte de infraestrutura. Vamos continuar chamando de repositório sem ter a entidade.

Criou a default.entity.ts dentro de typeorm/entity:

```typescript
import { randomUUID } from 'crypto';
import {
  BeforeInsert,
  BeforeUpdate,
  CreateDateColumn,
  DeleteDateColumn,
  PrimaryColumn,
  UpdateDateColumn,
} from 'typeorm';

/**
 * Do not extend TypeORM's BaseEntity to avoid coupling with TypeORM
 */
export abstract class DefaultEntity<T> {
  constructor(data: Partial<T>) {
    Object.assign(this, data);
    this.id = this.id || randomUUID();
  }
  @BeforeInsert()
  beforeInsert(): void {
    this.createdAt = this.createdAt || new Date();
    this.updatedAt = new Date();
  }

  @BeforeUpdate()
  beforeUpdate(): void {
    this.updatedAt = new Date();
  }

  @PrimaryColumn({ type: 'uuid' })
  id: string;

  @CreateDateColumn()
  createdAt: Date;

  @UpdateDateColumn()
  updatedAt: Date;

  //TODO add soft remove
  @DeleteDateColumn({ nullable: true })
  deletedAt: Date | null;
}
```

Uma classe abstrata genérica com esses comportamentos padroes. 

Depois criou a content.entity.ts:

```typescript
import { Column, Entity, OneToOne } from 'typeorm';
import { Movie } from './movie.entity';
import { TvShow } from './tv-show.entity';
import { DefaultEntity } from '@src/infra/module/typeorm/entity/default.entity';
import { ContentType } from '@src/core/entity/content.entity';

@Entity({ name: 'Content' })
export class Content extends DefaultEntity<Content> {
  @Column({ nullable: false, type: 'enum', enum: ContentType })
  type: ContentType;

  @Column({ type: 'varchar', nullable: false })
  title: string;

  @Column({ type: 'varchar', nullable: false })
  description: string;

  @OneToOne(() => Movie, (movie) => movie.content, {
    cascade: true,
  })
  movie: Movie;

  @OneToOne(() => TvShow, (tvShow) => tvShow.content, {
    cascade: true,
  })
  tvShow?: TvShow;
}
```

Criou o tv-show.entity.ts, depois o thumbnail.entity.ts, depois o movie.entity.ts e por último o episode.entity.ts.

Um episódio é uma entidade que tem um vídeo, uma thumbnail, e um episódio pertence a uma série de TV, e uma série de TV tem vários episódios.

Criou o default.typeorm.repository.ts e nao extendeu do BaseRepository do TypeORM. O TypeORM expoe todos os métodos de save, find, findOne, delete, update, etc. Deu o exemplo de quando usa tentantyId quando vai salvar uma entidade pegando do context.GetTenantId(), se usar o save do TypeORM ele vai salvar a entidade sem o tenantId, e comeca a vazar comportamento de terceiros para dentro do nosso domínio.

Mas nao deixa de usar o que já existe, por exemplo o save dentro do defatult.typeorm.repository.ts:

```typescript
  async save(entity: T): Promise<T> {
    return await this.repository.save(entity);
  }
```

----------------------------------------------
Camada de persistência e migrations

Vantagens de ter um módulo de persistência e utilizar somente uma configuração para migrations

Consistência: Garante que a configuração usada para rodar a aplicação e as migrações seja a mesma, evitando discrepâncias.

Manutenção Simplificada: Reduz a necessidade de manter duas configurações separadas, minimizando o risco de erros de configuração e facilitando a manutenção.

DRY Principle: Segue o princípio "Don't Repeat Yourself", eliminando a duplicação de código e configuração, o que torna o código mais limpo e eficiente.

Facilidade de Atualização: Qualquer mudança na configuração precisa ser feita em um único lugar, propagando automaticamente tanto para a aplicação quanto para o CLI.

Desenvolvimento Ágil: Simplifica o workflow de desenvolvimento, pois desenvolvedores não precisam se preocupar em sincronizar configurações diferentes para diferentes partes do sistema.

Links
Código dessa parte https://github.com/tech-leads-club/enterprise-apps-classes/tree/c3-s2

Comparação de mudanças com a parte anterior https://github.com/tech-leads-club/enterprise-apps-classes/compare/c3-s1...c3-s2

Agora vamos criar um modulo de infra que seja reusavel para migrations por exemplo.

Criou o typeorm.persistence.module.ts para que todos os módulos que importarem módulo de infra náo precisem refazer a configuração do typeorm, e para que o módulo de infra seja reusável.

Criou o typeorm.migration.service.ts para rodar migrations dinamicamente.

Criou o migration.datasource.ts e o typeorm-migration-helper.ts para rodar as migrations.

Fez um monte de config e no fim gerou as migrations que estao na pasta database/migrations.

```bash
<!-- drop do banco -->
npm run db:drop
<!-- gerar as migrations -->
npm run db:generate 
<!-- aplicar as migrations -->
npm run db:migrate
```

Ajustou os testes de clear para deleteAll.

**Explicação do professor:** A camada de persistência traduz entre o modelo do domínio e os recursos do TypeORM, sem fazer o core depender da classe base do ORM. Centralizar a configuração e as migrations evita que aplicação e CLI evoluam com definições diferentes; migrations versionadas tornam as mudanças de schema reproduzíveis entre ambientes.

---------------------------------------------

Refatorando o Core
Links
Código desta etapa https://github.com/tech-leads-club/enterprise-apps-classes/tree/c3-s3

Comparação com a anterior https://github.com/tech-leads-club/enterprise-apps-classes/compare/c3-s2...c3-s3 

Editou a content-management.service.ts para usar o content.repository.ts e o video.repository.ts, e ajustou os testes de integração para usar o typeorm.

No início do desenvolvimento, a service tem uma estrutura bem parecida da forma como as tabelas se relacionam no banco de dados, pode ser que no futuro isso seja um problema, mas no início recomendou deixar os problemas surgirem. um content tem um media, um media tem um video e uma thumbnail, e um content tem um movie ou um tvshow, e um tvshow tem varios episodes, e cada episode tem um video e uma thumbnail. ou seja, tudo muito parecido com o banco de dados, e isso é bom para o início do desenvolvimento, pois facilita a implementação e os testes.

```typescript
@Injectable()
export class ContentManagementService {
  constructor(private readonly contentRepository: ContentRepository) {}

  async createContent(
    createContentData: CreateContentData,
  ): Promise<ContentEntity> {
    const content = ContentEntity.createNew({
      title: createContentData.title,
      description: createContentData.description,
      type: ContentType.MOVIE,
      media: MovieEntity.createNew({
        video: VideoEntity.createNew({
          url: createContentData.url,
          sizeInKb: createContentData.sizeInKb,
          duration: 100,
        }),
        thumbnail: ThumbnailEntity.createNew({
          url: createContentData.thumbnailUrl,
        }),
      }),
    });
    await this.contentRepository.create(content);
    return content;
  }
}
```

Desta forma como foi feito, apesar de estar criando várias entidades, é uma transação atômica, ou seja, se alguma falhar, todas falham, pois salva tudo de uma vez só no await this.contentRepository.create(content);.

Vai mostrar os casos em que nao seja possível salvar tudo junto o que podemos fazer e usar o Unit Of Work.

O duration está hard coded por enquanto e o método retorna um content, e expoe para os consumers, então se precisar mudar o banco de dados vai impactar em que consome também, poderia ter um dto, mas o mesmo impacto poderia acontecer.

refatorou a video-upload.controller e deixou as validações na controller mesmo.

refatorou também a media-player.controller

**Explicação do professor:** O serviço agora coordena a criação do agregado de conteúdo e o repositório persiste a operação como uma unidade, simplificando a consistência quando os dados relacionados precisam ser gravados juntos. A forma do domínio ainda acompanha de perto o schema do banco e o `duration` permanece fixo; isso é aceitável para começar, mas vale revisitar quando surgirem requisitos que peçam regras ou modelos mais independentes.


---------------------------------------------
Isolando lógica de negócio de agentes externos - Anti Corruption Layer

Uma Anti-Corruption Layer (ACL) é um design pattern de integração que oferece várias vantagens,como:

Isolamento de Sistemas: Protege o sistema principal de mudanças e complexidades de sistemas externos, mantendo uma interface limpa e consistente.

Facilita Integração: Simplifica a integração com sistemas legados ou externos, traduzindo e adaptando dados e comportamentos para que sejam compatíveis com o sistema principal.

Reduz Acoplamento: Minimiza o acoplamento entre sistemas, permitindo que cada um evolua de forma independente sem causar impacto negativo nos outros.

Aumenta a Manutenibilidade: Torna o código mais fácil de manter e atualizar, pois encapsula lógica de integração e adaptação em um único lugar.

Melhora a Segurança: Controla e valida a interação com sistemas externos, aumentando a segurança ao evitar que comportamentos indesejados afetem o sistema principal.

Links
API The Movie DB link aqui - https://developer.themoviedb.org/reference/intro/getting-started
Código desta etapa https://github.com/tech-leads-club/enterprise-apps-classes/tree/c3-s4
Comparação com a etapa anterior https://github.com/tech-leads-club/enterprise-apps-classes/compare/c3-s3...c3-s4

criou o external-movie-rating.client.ts e deixou as chamadas nesse arquivo, quem chama nao sabe se está usando fetch ou axios, se quiser trocar o fetch por axios, só muda nesse arquivo, e quem chama nao precisa mudar nada.

usou a api na content-management.service.ts para pegar a nota do filme e salvar no banco de dados.

poderíamos ter 2 apis externas e caso a primeira falhe tentar a segunda usando inversão de dependência, no futuro vai ter um exemplo assim, agora não faz sentido.

mostrou que o teste usa o nock para mockar a api externa, e que o nock é um pacote que intercepta as chamadas http e retorna o que você quiser, assim não precisa depender da api externa para rodar os testes.

**Explicação do professor:** A Anti-Corruption Layer mantém o formato e as particularidades da API externa fora do restante do domínio. Concentrar a chamada no client facilita substituir o transporte e traduzir respostas; mockar a rede nos testes deixa a suíte determinística e evita dependência da disponibilidade ou dos limites do serviço externo.

---------------------------------------------------------

Exemplo real - Arquitetura Evolutiva, DDD, Event Storming
Importância do Domain-Driven Design Estratégico e Event Storming para Arquitetura Evolutiva
Foco no Domínio de Negócio: O Domain-Driven Design (DDD) estratégico garante que a arquitetura do sistema seja profundamente alinhada com as necessidades e processos do negócio, evitando a criação de soluções tecnológicas desnecessárias.

Identificação de Contextos Delimitados: Ao dividir o sistema em contextos delimitados (Bounded Contexts), o DDD estratégico ajuda a isolar diferentes partes do sistema, facilitando a gestão de complexidade e permitindo a evolução independente de cada parte.

Comunicação e Colaboração: Event Storming promove uma colaboração intensa entre desenvolvedores, especialistas do domínio e outras partes interessadas, garantindo uma compreensão compartilhada dos processos de negócio e dos eventos críticos que o sistema deve suportar.

Descoberta de Requisitos Ocultos: Durante as sessões de Event Storming, é comum descobrir requisitos e dependências que não estavam claros inicialmente, o que contribui para uma arquitetura mais robusta e adequada às reais necessidades do negócio.

Prevenção de Overengineering: Com uma visão clara e compartilhada do domínio e dos seus processos, é mais fácil evitar a adição de funcionalidades desnecessárias ou excessivamente complexas, focando apenas no que agrega valor ao negócio.

Adaptação e Escalabilidade: Uma arquitetura baseada em DDD estratégico e moldada por Event Storming é mais adaptável a mudanças no domínio de negócio. Isso permite que o sistema evolua de maneira controlada e escalável, respondendo de forma eficiente às novas demandas.

Decisões Informadas: A abordagem estratégica do DDD e a prática de Event Storming fornecem uma base sólida para tomadas de decisão arquitetônicas, garantindo que cada decisão seja informada e baseada em uma compreensão profunda do domínio.

Em resumo, o DDD estratégico e o Event Storming são fundamentais para a criação de uma arquitetura evolutiva, pois alinham a tecnologia com o negócio, promovem colaboração e evitam a complexidade desnecessária, resultando em sistemas mais eficientes e sustentáveis.

Jornadas

Screen Shot 2024-06-01 at 12.54.49 pm.png
<img src="./images/Screen Shot 2024-06-01 at 12.54.49 pm.png"/>

Event storming

<img src="./images/Screen Shot 2024-06-01 at 12.55.08 pm.png"/>

Bounded contexts

<img src="./images/Screen Shot 2024-06-01 at 12.55.17 pm.png"/>

Link uteis

Post original
https://www.techleads.club/c/cafezinho/ajuda-na-arquitetura

Live sobre Discovery e lean inception

https://www.techleads.club/c/eventos-da-comunidade/live-workshop-levantamento-de-requisitos-e-feature-discovery

https://www.techleads.club/c/eventos-da-comunidade/live-continuacao-workshop-levantamento-de-requisitos-e-feature-discovery


Nessa aula mostrou um case real desse link acima, sugeriu fazer um event storming para tentar entender os fluxos, os eventos da aplicação.

O autor do post criou no miro o print acima. O que cada comando gera etc.

Waldemar sugeriu que na verdade poderia ter começado pelas jornadas e a partir das jornadas ir descobrindo os eventos, e depois ir descobrindo os fluxos, e depois ir descobrindo os bounded contexts. O primeiro modelamento do autor estava sendo feito com os atores.

Recomendou pesquisar sobre event storming, e que o event storming é uma técnica de modelagem de domínio, e que o DDD estratégico é uma técnica de arquitetura de software, e que o event storming é uma técnica de modelagem de domínio que ajuda a descobrir os eventos do negócio, e que o DDD estratégico ajuda a descobrir os bounded contexts do negócio.

-------------------------------------------

# Principios de Arquitetura Modular

=====================================
Principios da Arquitetura Evolutiva e Modular
Arquiteturas evolutivas são um padrão arquitetural que permite que um sistema de software seja modificado de forma incremental ao longo do tempo, respondendo a mudanças nos requisitos, no ambiente ou na tecnologia. A principal característica dessa abordagem é a flexibilidade e a capacidade de adaptação, permitindo que decisões técnicas possam ser tomadas e revisadas à medida que a compreensão do problema evolui e novas necessidades surgem.

Importância da Modularização

A modularização é um aspecto crucial dentro da arquitetura evolutiva. Ela envolve a divisão do sistema em módulos menores e independentes, cada um encapsulando uma parte específica da funcionalidade do sistema. Isso reduz a complexidade cognitiva, facilita a manutenção, a escalabilidade e a substituição de partes do sistema sem impactar negativamente o todo. Em uma arquitetura monolítica, a modularização permite que diferentes partes do sistema evoluam independentemente, promovendo uma arquitetura mais sustentável e adaptável às mudanças ao longo do tempo.

Frameworks para Monolitos Modulares
ServiceWeaver para Go
https://github.com/ServiceWeaver/weaver

O ServiceWeaver é um framework open-source desenvolvido pelo Google para a construção de aplicações em Go como monolitos modulares. Ele permite que os desenvolvedores escrevam seus sistemas como um monólito e, posteriormente, modularizem e escalem de forma mais granular, como se estivessem trabalhando com microserviços. O ServiceWeaver fornece uma infraestrutura que facilita a comunicação e a distribuição de módulos, mantendo a simplicidade e a eficiência de um monólito, mas com a flexibilidade de implantação de microserviços.

NestJS para Node.js
https://nestjs.com/

NestJS é um framework progressivo para Node.js que permite a construção de aplicações server-side eficientes, modulares e facilmente testáveis. Com sua arquitetura modular, o NestJS permite que desenvolvedores construam aplicações como monolitos modulares, dividindo o sistema em módulos que encapsulam funcionalidades específicas. Esses módulos podem ser tratados de forma independente, facilitando a manutenção e a evolução do sistema. A modularização oferecida pelo NestJS também permite que a aplicação cresça e evolua com o tempo, adicionando ou modificando módulos sem impactar negativamente o sistema como um todo.

Referências para Estudo

Artigo Cientifico mostrado
https://dl.acm.org/doi/pdf/10.1145/3593856.3595909

Livro: "Building Evolutionary Architectures" por Neal Ford, Rebecca Parsons, e Patrick Kua - Este livro é uma leitura essencial para compreender os princípios de arquiteturas evolutivas e como elas podem ser aplicadas na prática.

🔴 Arquiteturas Modulares em Node.js e GO

Listão de conteúdo sobre monólitos modulares
https://www.techleads.club/c/desenvolvimento-e-arquitetura-de-software/listao-de-conteudo-sobre-monolitos-modulares

Documentação do ServiceWeaver - O Google fornece uma documentação detalhada sobre o ServiceWeaver, que pode ser encontrada no repositório oficial do projeto ou na página de documentação da Google Cloud.

Blog: "The Importance of Modularity in Modern Software Architectures" - Este blog post discute a importância da modularidade em arquiteturas de software modernas, com exemplos práticos e casos de uso.
https://kasata.medium.com/the-importance-of-modularity-in-modern-software-development-4753d92b5d8c

Essas referências fornecerão uma base sólida para aprofundar seu conhecimento em arquiteturas evolutivas, modularização, e o uso do ServiceWeaver para construir monolitos modulares.

=====================================

Começou falando de escrever  código da maneira que faça mais sentido, seja monolito seja api e que o processo de deploy seja "separado", possibilidando por exemplo fazer o deploy de módulos de um monolito de forma independente, cada um com sua granularidade e recursos.

O artigo fala sobre os efeitos colaterais de micro-serviços. Com os micro-serviços há uma complexidade de versão que surge, pode existir uma dependencia de um micro-serviço com outro, e se um micro-serviço mudar a versão, o outro micro-serviço pode quebrar. 

Falou sobre a questão dos microserviços que já tem consumidores, quando vai inserir alguma breeaking change tem que checar as dependencias de quem já usa, dar tempo para que seja ajustado etc.

O paper também fala sobre deploy de forma dinâmica, no curso vamos fazer de forma manual os builds e deploys de cada módulo.

O ServiceWeaver faz de forma dinâmica mas nao suporta o JS. Para C# podemos usar o Orleans, que é um framework para C# que faz algo parecido com o ServiceWeaver.
https://learn.microsoft.com/en-us/dotnet/orleans/overview?pivots=orleans-10-0

--------------------------------------
A evolução da arquitetura de software


One Team at Uber is Moving from Microservices to Macroservices - High Scalability -
There may be an undiscovered tribe deep in some jungle somewhere that hasn't made up their mind o...
https://highscalability.com/one-team-at-uber-is-moving-from-microservices-to-macroservic/

One Team at Uber is Moving from Microservices to Macroservices - High Scalability -
Gauge - Solving the Microservices/Monolith Dilemma
Gauge is building open source Python tools that help solve the microservices/monolith dilemma. We...
https://www.gauge.sh/

Um exercício que o Waldemar sugeriu é pegar uma requisição real de usuário e veriicar quantos serviços são chamados para atender a requisição.

Deixou esses 2 artigos em que algumas empresas com a Uber estáo movendo de micro-serviços para macro-serviços.

Falou também sobre a big ball of mud, quando temos muitos micro-serviços acoplados uns aos outros.

Vamos usar o NestJS para fazer um monolito modular.

O segredo de um bom monolito modular está na modelagem de domínio, na separação de bounded contexts, e na separação de módulos. É um exercício constante.

Falou novamente sobre as estratégias de governança, manual, semi automatizado e automatizado descritas [aqui](#estratégias-de-governança-para-arquitetura-evolutiva)

-------------------------------------
A minha história com arquiteturas modulares
Links:

About Forge
Build Apps with Forge
https://developer.atlassian.com/platform/forge/

About Forge
Home (GraphQL-Modules)
GraphQL-Modules Documentation
https://the-guild.dev/graphql/modules
Home (GraphQL-Modules)

Contou um pouco da experiência de construir o Forge e foi com a ideia de monolito modular, era possível executar cada módulo separado e executar de forma separado, por exemplo infra, autenticação, etc. Quando entrou o ecossistema tinha 60 microserviços e foram criando o monolito e no final tinham 6 módulos. Suportavam 100 milhões de requisições por dia.

-------------------------------------

O primeiro módulo - Modularização na prática
Links:

RFC Organização e arquitetura do backend

Comparação passo 3.4 para 4.1

https://github.com/tech-leads-club/enterprise-apps-classes/compare/c3-s4...c4-s1

Branch desse passo

https://github.com/tech-leads-club/enterprise-apps-classes/tree/c4-s1

Transformar o código atual virar um módulo e fazer a infra virar uma pasta compartilhada.

Moveu várias pastas para o module/content e criou o content.module.ts.

**Explicação do professor:** O primeiro passo para um monólito modular é dar ao domínio uma fronteira concreta: o módulo passa a declarar o que reúne e a infraestrutura compartilhada deixa de ficar misturada com as regras de conteúdo. Uma boa fronteira torna mais fácil entender dependências e, se necessário no futuro, extrair o módulo sem começar por uma reescrita.

----------------------------------------
Infraestrutura compartilhada entre módulos
Links:

Comparação passo 4.1 para 4.2

https://github.com/tech-leads-club/enterprise-apps-classes/compare/c4-s1...c4-s2

Branch desse passo

https://github.com/tech-leads-club/enterprise-apps-classes/tree/c4-s2

Criou a pasta shared dentro de module, e moveu a pasta config.

Com isso os módulos de domínio vão ficando cada vez mais com lógica específica do domínio que eles estão.

**Explicação do professor:** Configuração é uma capacidade transversal, então movê-la para `shared` evita que cada módulo mantenha sua própria versão. O cuidado é manter esse espaço realmente genérico: se `shared` começar a conhecer regras de `content` ou `identity`, ele vira um novo ponto de acoplamento em vez de uma infraestrutura comum.

----------------------------------------
O segundo módulo - Módulo de Identity e banco de dados em arquiteturas modulares
Links:

RFC Bounded contexts
https://github.com/tech-leads-club/fakeflix/discussions/12

Comparação passo 4.2 para 4.3

https://github.com/tech-leads-club/enterprise-apps-classes/compare/c4-s2...c4-s3

Branch desse passo

https://github.com/tech-leads-club/enterprise-apps-classes/tree/c4-s3

Criou o módulo de identity, depois vai voltar e falar de mais detalhes sobre os módulos.

atualizou o db

```bash
npm run identity:db:migrate
```

colocou o prisma como modulo dentro do modulo shared, como se esse fosse o padrao e o modulo content estivesse testando o typorm, por isso o typeorm ficou dentro do modulo content.

Estratégia para avaliar se o domínio está maduro.
Comentou que uma alternativa também é ter módulos separados e ter as migrations centralizadas externamente aos módulos, tem algumas foreign keys entre os módulos mas eles nao se comunicam diretamente, quando estiver mais madura a solução pode pensar em remover as FKs. 

**Explicação do professor:** Separar Identity em um módulo próprio dá às regras de usuário e autenticação um limite explícito, enquanto a escolha de banco e migrations mostra que isolamento de código não exige imediatamente bancos separados. Foreign keys entre módulos podem ser uma decisão pragmática no início; à medida que os domínios amadurecem, reavalie se elas ainda são desejáveis ou se impedem evolução independente.

-----------------------------------
Estratégia de Governança e limitação de chamadas entre módulos
Links

Automatizando governança em arquiteturas evolutivas
https://www.oreilly.com/library/view/building-evolutionary-architectures/9781492097532/ch04.html

Comparação passo 4.3 para 4.4

https://github.com/tech-leads-club/enterprise-apps-classes/compare/c4-s3...c4-s4

Branch desse passo

https://github.com/tech-leads-club/enterprise-apps-classes/tree/c4-s4

**Governança é um dos tópicos mais importantes, pq vamos criar um monolito modular e com a governança vamos tirar a responsabilidade das pessoas, as pessoas mudam, as decisões se perdem ao longo do tempo, e a governança vai garantir que as decisões sejam mantidas.**

Regras que devem ser seguidas, módulos de domínio não devem falar entre si e módulos compartilhados não devem depender de módulos de domínio. A direção deve ser sempre do domínio para o compartilhado, nunca o contrário.

Instalou alguns pacotes do eslint. Por enquanto está usando eslint para regras não complexas, no futuro vai usar o tsarc.

Adicionou algumas regras no .eslintrc.js

```javascript
    'import/no-restricted-paths': [
      'error',
      {
        zones: [
          { target: './src/module/shared', from: './src/module/content' },
          {
            target: './src/module/shared',
            from: './src/module/identity',
          },
          { target: './src/module/content', from: './src/module/identity' },
          { target: './src/module/identity', from: './src/module/content' },
        ],
      },
    ],
```

e precisou passar as settings do eslint

```javascript
  settings: {
    'import/resolver': {
      typescript: {
        project: './tsconfig.json',
      },
    },
  },
```


No C# podemos impor as mesmas restrições usando o Roslyn, que é o compilador do C# e podemos criar regras de compilação para impor restrições de dependência entre projetos.

Um exemplo seria

```csharp
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.Diagnostics;

[DiagnosticAnalyzer(LanguageNames.CSharp)]
public class MyAnalyzer : DiagnosticAnalyzer

{
    public override ImmutableArray<DiagnosticDescriptor> SupportedDiagnostics =>
        ImmutableArray.Create(Rule);

    public override void Initialize(AnalysisContext context)
    {
        context.RegisterSyntaxNodeAction(AnalyzeNode, SyntaxKind.ClassDeclaration);
    }

    private void AnalyzeNode(SyntaxNodeAnalysisContext context)
    {
        var classDeclaration = (ClassDeclarationSyntax)context.Node;
        var namespaceName = classDeclaration.Parent as NamespaceDeclarationSyntax;

        if (namespaceName != null && namespaceName.Name.ToString() == "MyProject.Domain")
        {
            // Check for forbidden dependencies here
            // If found, report a diagnostic
        }
    }
}
```

Agora se tentar fazer um import que a regra nao deixa, vai quebrar o build.

Teve que ajustar alguns imports por conta do eslint.

**Explicação do professor:** Em um monólito modular, as regras de dependência precisam ser verificáveis, não apenas documentadas. Restrições de import no lint fazem a violação falhar cedo no desenvolvimento e no CI; comece com regras simples e evolua para uma ferramenta mais expressiva somente quando as regras do projeto exigirem.

---------------------------------------
Entendendo o módulo de Identity

Vamos encapsular toda a parte de usuários, autorização, autenticação.

No schema.prisma temos uma tabela User, e dentro do módulo de identity usamos o graphql.

Criou o user.resolver.ts e auth.resolver.ts.

usa o decorator @Mutation para criar usuàrios por exemplo.

No módulo identity tem a infra service etc, usa o compare do bcrypt para comparar a senha, e o jwt para gerar o token.

o UserModel é uma classe que o Waldemar usa para ficar agnóstico dos ORMS.

---------------------------------------
Update Anti Corruption Layer + Nest HttpModule
Atualização do código que utilizava o fetch nativo do node para utilizar o módulo Http do próprio NestJS, atualização feita para utilizar mais as coisas nativas do framework.



Referências
Comparação com o código do passo anterior https://github.com/tech-leads-club/enterprise-apps-classes/compare/c4-s4...c4-s5

Código dessa aula https://github.com/tech-leads-club/enterprise-apps-classes/tree/c4-s5

Instalou um pacoe do nestjs que tem o axios. "@nestjs/axios": "^3.1.0" e os types "@types/axios": "^0.14.4",

A httpclient que está no content usa o fetch, essa que criamos agora dentro do shared usa o httpservice do nestjs.

```typescript
import { HttpService } from '@nestjs/axios'; 
import { Injectable } from '@nestjs/common';
import { HttpClientException } from '@sharedModules/http-client/exception/http-client.exception';
import { AxiosError } from 'axios';
import { catchError, firstValueFrom } from 'rxjs';

@Injectable()
export class HttpClient {
  constructor(private readonly httpService: HttpService) {}

  async get<T extends Record<string, any>>(
    url: string,
    options: Record<string, any>,
  ): Promise<T> {
    const { data } = await firstValueFrom(
      this.httpService.get<T>(url, options).pipe(
        catchError((error: AxiosError) => {
          throw new HttpClientException(
            `Error fetching data from ${url}: ${error}`,
          );
        }),
      ),
    );
    return data;
  }
}
```

E também trocou a httpclient que usava no content para usar a do shared. Com isso deletou uma http.client.ts que tinha na pasta de infra do content.

Nao explicou muito bem porque, mas parece que é melhor usar o httpservice do nestjs.

**Explicação do professor:** A comunicação HTTP continua isolada atrás de um client, mas agora usa o `HttpService` do Nest e uma implementação compartilhada. Isso reduz duplicação e padroniza o tratamento de erros sem obrigar o domínio a conhecer Axios ou RxJS; manter a tradução de erros no client impede detalhes do transporte de vazarem para os consumidores.

--------------------------------------
Acoplamento em software
O acoplamento em software refere-se ao grau de dependência entre componentes de um sistema. Usando a definição de sistema de Donella Meadows, podemos entender que componentes interconectados compartilham informações para alcançar um objetivo comum. Em outras palavras, o acoplamento é a "cola" que permite a cooperação entre elementos, mas que, ao mesmo tempo, cria uma dependência que precisa ser cuidadosamente gerenciada.

Desacoplar completamente os componentes não é possível, já que, para trabalharem juntos, precisam compartilhar algum nível de conhecimento. Quanto maior o acoplamento, mais frequentemente esses componentes precisarão ser modificados em conjunto. Dois fatores principais impulsionam essa interdependência: o ciclo de vida compartilhado e o conhecimento compartilhado. Componentes com alto acoplamento geralmente precisam ser testados e implantados juntos, o que pode dificultar a manutenção e a evolução do sistema.



Para mitigar os efeitos do acoplamento excessivo, é útil dividir componentes e limitar o quanto compartilham entre si. Um exemplo prático seria um repositório onde, ao isolar o conhecimento compartilhado, você reduz as mudanças em cascata e torna o sistema mais modular e sustentável.



Referências usadas nesse capitulo
A Philosophy of Software Design
https://g.co/kgs/pchSpGx

Fundamentos da Arquitetura de Software
https://www.amazon.com.br/Fundamentos-Arquitetura-Software-Abordagem-Engenharia/dp/8550819859

Building Evolutionary Architectures
https://g.co/kgs/5q26RCu

Balancing Coupling in Software Design
https://g.co/kgs/AMgyUdQ


**Essa é a parte mais importante, tudo que vimos de código era para chegar nesse ponto**

<img src="./images/o_que_e_sistema.png" width="600" />

<img src="./images/componentes_acoplamento_sistema.png" width="600" />

**É impossível ter um sistema sem acoplamento, mas podemos ter um sistema com baixo acoplamento. Quanto mais for acoplado, mais os sistemas tem que mudar juntos.**

<img src="./images/acoplamento.png" width="600" />

O que causa o acoplamento no software? Lifecycle compartilhado e conhecimento compartilhado.  

<img src="./images/acoplamento_causas.png" width="600" />

Lifecycle.
Ciclo de vida compartilhado é deploy, teste, quando um sistema depende de outro para rodar etc. Precisa esperar um pra fazer o deploy do outro...
Ciclo de vida - quando está executando em runtime

Shared knowledge.
Conhecimento compartilhado é informação compartilhada entre sistemas, como models, contratos de API, etc. Como a informação flui entre sistemas.

----------------------------------
Complexidade em software

Complexidade em software refere-se à dificuldade de compreender e gerenciar um sistema, refletindo a carga cognitiva que ele impõe aos desenvolvedores. O framework Cynefin classifica problemas em cinco domínios: claro, complicado, complexo, caótico e desordem. Cada domínio exige abordagens específicas de tomada de decisão, variando de processos simples a experimentação cuidadosa em cenários de alta incerteza.

A complexidade essencial surge de necessidades inerentes do domínio de negócio, enquanto a complexidade acidental resulta de decisões de design subótimas. Em sistemas complexos, as interações entre componentes criam complexidade global, enquanto as interações internas em cada componente geram complexidade local. Manter um equilíbrio entre ambas é crucial para evitar que o sistema se torne incontrolável. Além disso, o conceito de "graus de liberdade" indica que, quanto mais variáveis independentes um sistema possui, mais difícil é controlá-lo, especialmente quando as interações entre seus componentes são numerosas.

Para reduzir a complexidade, é essencial limitar as interdependências e definir restrições claras, permitindo que o sistema permaneça compreensível e previsível, mesmo com mudanças contínuas.

Referências usadas nesse capitulo
A Philosophy of Software Design
https://g.co/kgs/pchSpGx

Fundamentos da Arquitetura de Software
https://www.amazon.com.br/Fundamentos-Arquitetura-Software-Abordagem-Engenharia/dp/8550819859

Building Evolutionary Architectures
https://g.co/kgs/5q26RCu

Balancing Coupling in Software Design
https://g.co/kgs/AMgyUdQ

<img src="./images/complexidade.png" width="600" />

Framework para classificar problemas - Cynefin

<img src="./images/complexidade-framework.png" width="600" />

Domínios Claro - é o mais fácil de tomar uma decisão.

<img src="./images/complexidade-claro.png" width="600" />

Domínio Complicado - é um problema que precisa de especialistas para resolver, mas é possível resolver.

<img src="./images/complexidade-complicado.png" width="600" />

Ressaltou o know unknown, que é quando sabemos que não sabemos, ou seja, o conhecimento que temos é insuficiente para tomar uma decisão, ou seja, vamos precisar falar com alguém para tomar a decisão.

Domínio Complexo - Necessita experimentação, vai gastar tempo pra entender pra conseguir pedir ajuda.

<img src="./images/complexidade-complexo.png" width="600" />

Domínio Caótico - algo que acontece sem prevermos e precisamos agir, um incidente.

<img src="./images/complexidade-caotico.png" width="600" />

Domínio Desordem - não sabemos em qual domínio estamos, precisamos descobrir.

<img src="./images/complexidade-desordem.png" width="600" />

Complexidade é algo que afeta nossa carga cognitiva.

<img src="./images/complexidade-definicao.png" width="600" />

Quando tem medo de alterar o código é um sinal de complexidade.

Complexidade em Software

Complexidade essencial - é a complexidade que vem do negócio, do domínio, é algo que não podemos evitar.

Complexidade acidental - é a complexidade que vem do código, da arquitetura, da tecnologia, é algo que podemos evitar. É subproduto de más decisões de design.

"Como tal incerteza não é uma propriedade desejável para um sistema de sotware, seu design deve tornar os resultados das mudanças claros e explícitos."

**Como sistemas complexos são criados?**

- A pessoa com conhecimento deixa a organização, até que nenhum dos funcionários restantes tenha conhecimento suficiente para entender o sistema.

- A equipe introduz ferramentas e tècnicas porque estáo na moda, e não porque são realmente necessárias. Por exemplo padrões de design não aplicáveis no contexto.

- Uma equipe herda uma base de código que foi construída em uma stack tecnológica com a qual não tem experiência.

**Tipos de complexidade**

Complexidade global - É a complexidade das interacões entre os componentes do sistema.

Complexidade local - É a complexidade de um único componente. Ou sej, a complexidade das interações que ocorrem dentro dele.

Tanto a complexidade global quanto a local surgem das interações entre os componentes e seu acoplamento. Não abordar as formas de complexidade aumenta o risco de uma das complexidades sair do controle, levando assim um sistema globalmente complexo.

Se focarmos muito em resolver complexidade local trazendo tudo para perto, vamos gerar complexidade global pois o sistema vai ficar monolítico gigantesco com coisas que não são relacionadas umas com as outras, e isso aumenta a carga cognitiva. Se focar muito em local impacta na global, se focar muito em global impacta na local. O segredo é achar o equilíbrio. Normalmente monolito tem uma grande complexidade local, e micro-serviços tem uma grande complexidade global.

A arquitetura modular nos permite ir evoluindo o sistema de forma incremental, e com isso vamos conseguindo reduzir a complexidade global e local.

-----------------------------------

Equilibrando complexidade, acoplamento e modularização

A modularização em software visa dividir um sistema em partes independentes, chamadas módulos, para facilitar mudanças, manutenções e extensões. Embora muito se fale sobre os benefícios da modularidade, implementá-la requer entender que um módulo deve ter uma função clara, lógica interna escondida e contexto bem definido. A função de um módulo é a sua interface pública, que define como outros módulos interagem com ele. A lógica, por outro lado, representa os detalhes de implementação que não devem ser expostos, enquanto o contexto envolve as expectativas e suposições para o uso adequado do módulo.

David Parnas e Edward Yourdon definem módulos como unidades autossuficientes de responsabilidade, podendo ser classes, pacotes, serviços ou até microservices, desde que sejam funcionalmente independentes e capazes de serem compilados ou executados separadamente.

A modularidade está intimamente ligada ao acoplamento, uma vez que o compartilhamento de conhecimento entre módulos gera interdependências. O design modular ideal tenta minimizar o acoplamento, expondo apenas o necessário. No entanto, existem diferentes tipos de acoplamento: intrusivo (que expõe detalhes de implementação), funcional (que compartilha domínio de negócio), de modelo (compartilha modelos de domínio) e contratual (que minimiza o conhecimento compartilhado).


Além disso, três dimensões influenciam o impacto da modularidade:

1. Força: Representa a quantidade de conhecimento compartilhado. Quanto maior a força, maior a possibilidade de mudanças em cascata.

2. Espaço: A distância física entre módulos afeta os custos de coordenação.

3. Tempo: Refere-se à frequência de mudanças, que impacta o custo de adaptação.

Essas dimensões ajudam a equilibrar o design modular, garantindo flexibilidade sem excessos, o que é essencial para manter a complexidade sob controle.



Referências usadas nesse capitulo
A Philosophy of Software Design

Fundamentos da Arquitetura de Software

Building Evolutionary Architectures

Balancing Coupling in Software Design

c5-s2

<img src="./images/graus-liberdade.png" width="600" />

Quanto mais liberade damos para dois componentes se comunicarem, maior a chance de coisas inesperadas acontecerem.

<img src="./images/graus-liberdade-restricoes.png" width="600" />

Mostrou na media-player.service ela usa o repositorio e no repositorio base nao extendemos do typeorm e so temos os nossos métodos

<img src="./images/graus-liberdade-exemplo.png" width="600" />

Mas se modificarmos o repositorio base (default-typeorm.repository.ts) e extendermos do typeorm adicionando um extends

´´´typescript
export abstract class DefaultTypeOrmRepository<T extends DefaultEntity<T>> 
<!-- adicionando esse extends -->
extends Repository<T> { 
  private repository: Repository<T>;
  constructor(
    readonly entity: EntityTarget<T>,
    readonly dataSource: DataSource,
  ) {
´´´

Passamos a ter todos os outros métodos do repo do orm:
<img src="./images/graus-liberdade-exemplo-extends.png" width="600" />


E podemos fazer um find.({where: {contentId : In([something])}}) e isso vaza o conhecimento do ORM para dentro do nosso core.

Aqui criamos varias maneiras dos módulos se comunicarem, sao muito acoplacos e se comunicam de varias maneiras que nao posso controlar.

Se precisarmos desse método, podemos adicionar um método no repositorio base e a lógica ficaria dentro do nosso domínio.

Por isso nesse curso o Waldemar nunca extende os ORMs.

**Modularização**

95% das palavras são gastas exaltando os benefícios da modularidade, e pouco, se é que algo, é dito sobre como alcançá-la. (Myers, 1979)

Modulo
<img src="./images/modulo.png" width="600" />


Modulo x Componentes
<img src="./images/modulos-componentes.png" width="600" />

Caracteristicas de um módulo:
<img src="./images/modulos-caracteristicas.png" width="600" />

Para projetar um módulo de forma eficaz, sua função deve ser clara e explicitamente expressa em sua interface pública. Os detalhes de implementação do módulo, ou lógica, por outro lado devem ser ocultados dos consumidores pela borda do módulo. 

O módulo tem que ser como um pacote que só tenha uma maneira de mecher nele.

<img src="./images/coupling.png" width="600" />
Balancing Coupling in Software Design

Esse gráfico mostra que o content coupling é o que gera mais acoplamento, e o data coupling é o que gera menos acoplamento.

Content coupling é quando um módulo acessa os dados internos de outro módulo, por exemplo um módulo de identity e um de billing, e dentro do módulo de billing conseguimos acessar as classes do identity.
O problema disso é que perdemos o controle de como as pessoas estáo consumindo o módulo.

---------------------------------------
Um novo módulo: Billing e introdução ao Drizzle ORM

c5-s1
Para simular um ambiente de dependência entre módulos introduzimos um novo módulo o Billing que é responsável pelas subscriptions dos usuários do Fakeflix, o Identity vai depender do Billing e vamos usar esse exemplo para mostrar como desacoplar módulos.

Além disso usei o Drizzle ORM para testar e mostrar um exemplo de setup para quem usa NestJS.



Referências:
Drizzle ORM https://orm.drizzle.team/

Comparação com aula anterior https://github.com/tech-leads-club/enterprise-apps-classes/compare/c4-s5...c5-s1

Vamos criar um módulo de billing e criar uma dependencia entre módulos para simular um cenário real.

Vamos colocar outro ORM só para mostrar que podemos ter mais de um ORM no mesmo projeto. Mas nao sugere usar mais de um ORM pois fica complexo para gerenciar as migrations.

O billing tem uma model dentro do core.

"Um model é um objeto mais simples que uma entidade de domínio, ele não tem regras de negócio, ele é apenas um objeto que representa uma tabela do banco de dados. Ele é usado para mapear os dados do banco de dados para o nosso domínio."

O model é um mapeamento entre camada de persistencia e camada de negócio. A vantagem é não expor direto da infra um objeto do drizzle ORM para a aplicação, deixando desacoplado.

adicionou os compandos do drizzle no package.json

```json
    "billing:db:generate": "drizzle-kit generate --config database/billing/drizzle/drizzle-migration.config.ts",
    "billing:db:migrate": "drizzle-kit migrate --config database/billing/drizzle/drizzle-migration.config.ts",
    "billing:db:push": "drizzle-kit push --config database/billing/drizzle/drizzle-migration.config.ts",
    "billing:db:drop": "drizzle-kit drop --config database/billing/drizzle/drizzle-migration.config.ts"
```

A aula foi sobre explicacao do modulo, do drizzle etc.

---------------------------------------
Padrão de comunicação 1: Acesso local

c5-s2
O primeiro exemplo de comunicação é um padrão chamado shallow clone ou shallow copy comumente utilizado em microsserviços para replicar data, nesse exemplo aplicado de forma simplificada, pois uma aplicação monolítica utiliza o mesmo banco de dados.

Também falamos sobre quando Inversão de Dependência faz sentido para desacoplar módulos.


Referências
O padrão Inversão de dependência 

Comparação com o código da aula anterior https://github.com/tech-leads-club/enterprise-apps-classes/compare/c5-s1...c5-s2

Código dessa aula https://github.com/tech-leads-club/enterprise-apps-classes/tree/c5-s2

Mostrou que quando um user faz o login, o identity precisa saber se ele tem uma subscription ativa no billing, e para isso o identity precisa acessar o billing.

Mostrou a maneira errada que seria exportar a service do billing e importar no identity, isso gera um acoplamento muito grande entre os módulos pois o identity estaria acessando um metodo do core do billing, e se o core do billing mudar, o identity vai quebrar.

Queremos ter a dependencia só por contrato, nao queremos ter dependencia por data model.

É bem similar ao shadow clone ou shallow clone que vamos implementar.
Por exemplo se temos 2 serviços em um e-commerce e queremos mostrar o id e descricao de um produto, podemos ter um serviço que sincroniza as tabelas do banco de dados e não acessa diretamente a api que expõe o produto.

Vamos criar no repository do identity uma pasta external e a classe billing-subscription.repository.ts que vai ter um método que vai acessar o billing e retornar se o usuário tem uma subscription ativa.

Outra dica que deu foi que quanto menos informacao compartilhar entre módulos melhor, nesse caso vai retornar um boolean, nao vai retornar todo o data model do billing. A chance de mudanças em um retorno que só manda um boolean é muito menor do que se mandassemos o data model inteiro.

Criou no shared, module, integration, interface a billing-integration-interface.ts que só tem um método.

```typescript
export interface BillingSubscriptionStatusApi {
  isUserSubscriptionActive(userId: string): Promise<boolean>;
}

export const BillingSubscriptionStatusApi = Symbol(
  'BillingSubscriptionStatusApi',
);
```

Esse é um pattern chamado Interface Segregation Principle que só exponha o que é necessário, e não exponha tudo que o módulo tem.

No billing-subscription.repository.ts dentro do módulo identity tem um método:

```typescript
  async isUserSubscriptionActive(userId: string): Promise<boolean> {
    try {
      const subscription = await this.model.findFirst({
        where: {
          userId,
          status: 'ACTIVE', //use a proper type
        },
      });
      return !!subscription;
    } catch (error) {
      this.handleAndThrowError(error);
    }
  }
```

E este método tem um acoplamento alto ao módulo billing, pois ele está acessando diretamente o model do billing, e se o model do billing mudar, esse método vai quebrar. O certo seria o billing expor uma API que o identity possa consumir, e não acessar diretamente o model do billing.

No fim da aula mostrou como usar o faker para desacoplar os tests. No C# podemos usar o Moq ou o NSubstitute para criar mocks e fakes para desacoplar os testes.

**Explicação do professor:** Consultar diretamente o modelo ou o banco do Billing cria dependência sobre detalhes internos que podem mudar. Uma interface pequena, com apenas a pergunta necessária (`isUserSubscriptionActive`), limita o contrato compartilhado; o acesso local é um exemplo didático e deixa claro por que a integração deve esconder os detalhes do armazenamento.

----------------------------------
Padrão de comunicação 2: Dependência direta
A dependência direta através de inversão de dependência é uma das formas mais eficientes e desacopladas e ter dependência entre módulos de forma síncrona.



Referências
Pull request mostrado onde essa mudança vou introduzida https://github.com/tech-leads-club/fakeflix/pull/51

Comparação com o código da aula anterior https://github.com/tech-leads-club/enterprise-apps-classes/compare/c5-s2...c5-s3

Código dessa aula https://github.com/tech-leads-club/enterprise-apps-classes/tree/c5-s3

Para resolver o acoplamento critou dentro do billing/integration/provider um método:

```typescript
  public async isUserSubscriptionActive(userId: string): Promise<boolean> {
    const subscription =
      await this.subscriptionService.getSubscriptionByUserId(userId);
    return subscription?.status === SubscriptionStatus.Active ? true : false;
  }
```

Provider é o nome do pattern que provê a implementação de uma interface, nesse caso a BillingSubscriptionStatusApi.

Explicou que no Nest.js o único lugar que um módulo deve referenciar o outro é por exemplo no module/identity/identity.module.ts, onde o identity module importa o billing module e injeta a interface BillingSubscriptionStatusApi. Ao consumir a interface, o identity module não sabe quem é a implementação, ele só sabe que existe uma implementação que implementa a interface BillingSubscriptionStatusApi.

Reforçou que o pull request que introduziu essa mudança tem um diagrama que mostra que nenhum módulo de domínio depende diretamente de outro módulo de domínio, e sim de uma interface que é implementada por outro módulo de domínio.

Rodou os testes e todos passaram, pq so trocou a implementação do método isUserSubscriptionActive, e como o identity module só depende da interface BillingSubscriptionStatusApi, ele não quebrou.

**Explicação do professor:** Inversão de dependência permite que Identity conheça o contrato de integração sem conhecer a implementação concreta do Billing. No Nest, o módulo de composição conecta o token da interface ao provider; assim, pode-se trocar a implementação mantendo o consumidor estável, e os testes verificam esse contrato em vez de reproduzir a estrutura interna do Billing.

-----------------------------------

Padrão de comunicação 3: Dependência por rede
A terceira forma de comunicação é para quando os módulos precisam rodar em processos separados e precisam se comunicar através da rede, é uma das formas mais comuns e mais abrangentes e desacopladas de implementar comunicação síncrona entre módulos.

Referências
Comparação com o código da aula anterior https://github.com/tech-leads-club/enterprise-apps-classes/compare/c5-s3...c5-s4

Código dessa aula https://github.com/tech-leads-club/enterprise-apps-classes/tree/c5-s4

Ultimo exemplo de comunicação síncrona entre módulos, o primeiro era através de banco de dados, o segundo era através de contrato, baixo acoplamento, e esse terceiro é através de rede, uma chamada http. Com este podemos ter 2 conteiners, um para o billing e um para o identity.

Excluiu o import do billing module e criou uma variável de ambiente com a BILLING_API_URL.

E criou a billing-subscription-http.client.ts.

E criou o billing-api-subscription-status-response.dto.ts que é o dto que vai receber a resposta da api do billing.

```typescript
export enum BillingApiSubscriptionStatus {
  Active = 'ACTIVE',
  Inactive = 'INACTIVE',
}

export class BillingApiSubscriptionStatusResponseDto {
  readonly id: string;
  readonly status: BillingApiSubscriptionStatus;
}
```

**Explicação do professor:** A chamada HTTP é a opção adequada quando Billing e Identity precisam operar em processos distintos, mas ela traz falhas de rede, latência e configuração que uma chamada local não tem. O client e o DTO formam a fronteira de integração: centralize URL, serialização e tratamento de erros ali, e evite compartilhar diretamente os modelos internos do Billing.

------------------------------------
Encapsulamento de Lógica de Negócio

Essa aula é baseada no Pull Request do David Fonseca que é uma contribuição ao código de exemplo da comunicação entre módulos via API.

Nessa aula vamos falar sobre encapsulamento de lógica de negócio para evitar que o consumidor tenha que replicar lógica de domínio.

Referências
Pull Request mostrado
https://github.com/tech-leads-club/fakeflix/pull/52

O que mudou nessa aula
https://github.com/tech-leads-club/enterprise-apps-classes/compare/c5-s4...c5-s5

Código dessa parte
https://github.com/tech-leads-club/enterprise-apps-classes/tree/c5-s5

Antes estava retornando uma subscription do billing para o identity, e o identity estava verificando se a subscription estava ativa ou não, e isso é uma lógica de negócio que deveria estar encapsulada no billing.

Agora vai retornar um boolean e quem consome não precisa saber como o billing determina se a subscription está ativa ou não, ele só precisa saber se está ativa ou não.

Resumo do copilot.

# `c5-s5` vs `c5-s4` — before/after code changes

Each changed file is shown as two code samples: first `c5-s4`, then `c5-s5`.

### `src/module/billing/core/service/subscription.service.ts`

**Before (c5-s4)**

```typescript
async getSubscriptionByUserId(
  userId: string,
): Promise<SubscriptionModel | null> {
  return this.subscriptionRepository.findByUserId(userId);
}
```

**After (c5-s5)**

```typescript
async isUserSubscriptionActive(userId: string): Promise<boolean> {
  const subscription = await this.subscriptionRepository.findByUserId(userId);
  return subscription?.status === SubscriptionStatus.Active;
}
```

### `src/module/billing/http/rest/controller/subscription.controller.ts`

**Before (c5-s4)**

```typescript
@Get('/user/:userId')
async getSubscriptionByUserId(
  userId: string,
): Promise<SubscriptionResponseDto> {
  const subscription =
    await this.subscriptionService.getSubscriptionByUserId(userId);
  return plainToInstance(SubscriptionResponseDto, subscription, {
    excludeExtraneousValues: true,
  });
}
```

**After (c5-s5)**

```typescript
@Get('/user/:userId/active')
async isUserSubscriptionActive(
  userId: string,
): Promise<UserSubscriptionActiveResponseDto> {
  const isActive = this.subscriptionService.isUserSubscriptionActive(userId);
  return plainToInstance(
    UserSubscriptionActiveResponseDto,
    { isActive },
    {
      excludeExtraneousValues: true,
    },
  );
}
```

### `src/module/billing/http/rest/dto/response/user-subscription-active-response.dto.ts` — new file

**Before (c5-s4):** This DTO did not exist.

**After (c5-s5)**

```typescript
import { Expose } from 'class-transformer';
import { IsBoolean, IsNotEmpty } from 'class-validator';

export class UserSubscriptionActiveResponseDto {
  @IsBoolean()
  @Expose()
  @IsNotEmpty()
  readonly isActive: boolean;
}
```

### `src/module/billing/integration/provider/public-api.provider.ts`

**Before (c5-s4)**

```typescript
import { SubscriptionStatus } from '@billingModule/core/model/subscription.model';
import { SubscriptionService } from '@billingModule/core/service/subscription.service';

public async isUserSubscriptionActive(userId: string): Promise<boolean> {
  const subscription =
    await this.subscriptionService.getSubscriptionByUserId(userId);
  return subscription?.status === SubscriptionStatus.Active ? true : false;
}
```

**After (c5-s5)**

```typescript
import { SubscriptionService } from '@billingModule/core/service/subscription.service';

public async isUserSubscriptionActive(userId: string): Promise<boolean> {
  return await this.subscriptionService.isUserSubscriptionActive(userId);
}
```

### `src/module/identity/identity.module.ts`

**Before (c5-s4)**

```typescript
import { BillingSubscriptionHttpClient } from '@sharedModules/integration/client/billing-subscription-http.client';

imports: [
  ...
  DomainModuleIntegrationModule,
],

providers: [
  {
    provide: BillingSubscriptionStatusApi,
    useExisting: BillingSubscriptionHttpClient,
  },
],
```

**After (c5-s5)**

```typescript
import { BillingPublicApiProvider } from '@billingModule/integration/provider/public-api.provider';
import { BillingModule } from '@billingModule/billing.module';

imports: [
  ...
  DomainModuleIntegrationModule,
  BillingModule,
],

providers: [
  {
    provide: BillingSubscriptionStatusApi,
    useExisting: BillingPublicApiProvider,
  },
],
```

### `src/module/identity/__test__/e2e/auth/authentication.spec.ts`

**Before (c5-s4)**

```typescript
it('returns the authenticated user - USING HTTP for module to module calls', async () => {
it.skip('returns accessToken for valid credentials', async () => {
it.skip('returns the authenticated user', async () => {
```

**After (c5-s5)**

```typescript
it.skip('returns the authenticated user - USING HTTP for module to module calls', async () => {
it('returns accessToken for valid credentials', async () => {
it('returns the authenticated user', async () => {
```

### `src/module/shared/module/integration/client/billing-subscription-http.client.ts`

**Before (c5-s4)**

```typescript
import {
  BillingApiSubscriptionStatus,
  BillingApiSubscriptionStatusResponseDto,
} from '@sharedModules/integration/http/dto/response/billing-api-subscription-status-response.dto';

const url = `${
  this.configService.get('billingApi').url
}/subscription/user/${userId}`;

const response =
  await this.httpClient.get<BillingApiSubscriptionStatusResponseDto>(
    url,
    options,
  );

return response.status === BillingApiSubscriptionStatus.Active
  ? true
  : false;
```

**After (c5-s5)**

```typescript
import { BillingApiUserSubscriptionActiveResponseDto } from '@sharedModules/integration/http/dto/response/billing-api-subscription-status-response.dto';

const url = `${
  this.configService.get('billingApi').url
}/subscription/user/${userId}/active`;

const { isActive } =
  await this.httpClient.get<BillingApiUserSubscriptionActiveResponseDto>(
    url,
    options,
  );

return isActive;
```

### `src/module/shared/module/integration/http/dto/response/billing-api-subscription-status-response.dto.ts`

**Before (c5-s4)**

```typescript
export enum BillingApiSubscriptionStatus {
  Active = 'ACTIVE',
  Inactive = 'INACTIVE',
}

export class BillingApiSubscriptionStatusResponseDto {
  readonly id: string;
  readonly status: BillingApiSubscriptionStatus;
}
```

**After (c5-s5)**

```typescript
export class BillingApiUserSubscriptionActiveResponseDto {
  readonly isActive: boolean;
}
```

**Review note:** The controller does not `await` the service call, so `{ isActive }` receives a `Promise<boolean>` rather than a boolean. The implementation likely needs `await` to return the intended response.

**Explicação do professor:** A mudança ensina a devolver uma capacidade de negócio, não o estado interno que obriga cada consumidor a interpretar `ACTIVE` ou `INACTIVE`. Isso reduz o contrato e mantém a regra no Billing. A troca para provider local simplifica a execução, mas deixa de exercitar a integração HTTP; o teste pulado registra essa perda de cobertura, e a chamada sem `await` no controller é um defeito que deve ser corrigido.

---------------------------------
Refatorações e Atualizações Finais do Capitulo
Refatorações e melhorias no código para a conclusão desse capitulo.



Referências
O que mudou nessa aula
https://github.com/tech-leads-club/enterprise-apps-classes/compare/c5-s5...c5-s6

Código dessa parte
https://github.com/tech-leads-club/enterprise-apps-classes/tree/c5-s6


# Changes in `c5-s6` compared with `c5-s5`

**Commit:** `efbbec1` — “chore: test and entity improvements”

- **Moved the movie upload API to an admin route.** The controller changed from `VideoUploadController` to `AdminMovieController`, and the route changed from `POST /content/video` to `POST /admin/movie`. The upload e2e tests were updated to use the new path.
- **Made entity column definitions more explicit.** Content and episode titles now specify a 255-character `varchar`; descriptions use `text`; episode season and number and video size and duration use `int`; thumbnail and video URLs specify `varchar`. `Episode` also declares a non-null `tvShowId` UUID.
- **Updated entity relationships and nullability.** `Content.tvShow`, `Episode.thumbnail`, `Episode.video`, and `Movie.thumbnail` are now typed as nullable. The episode-to-video relationship now enables cascading.
- **Simplified e2e database cleanup.** Tests now delete rows through `testDbClient(Tables...).del()` instead of repository cleanup methods. The test table enum gained `User`, `Video`, `Movie`, `Content`, and `Thumbnail`.
- **Removed test-only repository cleanup methods.** The TypeORM base repository’s `deleteAll()` and the user repository’s `clear()` were removed after tests stopped calling them. The e2e test files were also reorganized into `admin` and `player` folders.

## Exact code excerpts

> `@Controller('admin')`  
> `@Post('movie')`

> `@Column({ type: 'varchar', length: 255, nullable: false })`  
> `@Column('text')`

> `@Column({ type: 'uuid', nullable: false })`  
> `tvShowId: string;`

## Compatibility note

Clients using `POST /content/video` must switch to `POST /admin/movie`; this change does not add an alias for the old route. The entity metadata changes may also require a database migration if the deployed schema does not already match.

`c5-s6` is mainly about **making the content module’s admin workflow clearer and its persistence model more explicit**.

The video upload feature was renamed and moved to an admin-facing endpoint: `POST /content/video` became `POST /admin/movie`. The entity definitions now state column types and nullability more precisely, and the episode model explicitly includes its `tvShowId` foreign-key field. Tests were reorganized into `admin` and `player` areas, and test cleanup now deletes rows directly from the test database instead of exposing cleanup methods on production repositories.

**The design lesson:** keep test-only operations out of production repository APIs, and make persistence constraints visible in the entity definitions. Also, renaming an endpoint is a client-facing contract change—callers using the old upload route need to migrate to the new one.

# `c5-s6` vs `c5-s5` — before/after code changes

**Commit:** `efbbec1` — “chore: test and entity improvements”

Each changed file is shown as two code samples: first `c5-s5`, then `c5-s6`.

### `src/module/content/http/rest/controller/admin-movie.controller.ts`

In `c5-s5`, this file was named `video-upload.controller.ts`.

**Before (c5-s5)**

```typescript
@Controller('content')
export class VideoUploadController {
  @Post('video')
  async uploadVideo(...) {
    // Upload movie video and thumbnail
  }
}
```

**After (c5-s6)**

```typescript
@Controller('admin')
export class AdminMovieController {
  @Post('movie')
  async uploadMovie(...) {
    // Upload movie video and thumbnail
  }
}
```

### `src/module/content/content.module.ts`

**Before (c5-s5)**

```typescript
import { VideoUploadController } from
  '@contentModule/http/rest/controller/video-upload.controller';

controllers: [VideoUploadController, MediaPlayerController],
```

**After (c5-s6)**

```typescript
import { AdminMovieController } from
  '@contentModule/http/rest/controller/admin-movie.controller';

controllers: [AdminMovieController, MediaPlayerController],
```

### `src/module/content/persistence/entity/content.entity.ts`

**Before (c5-s5)**

```typescript
@Column({ type: 'varchar', nullable: false })
title: string;

@Column({ type: 'varchar', nullable: false })
description: string;

tvShow?: TvShow;
```

**After (c5-s6)**

```typescript
@Column({ type: 'varchar', length: 255, nullable: false })
title: string;

@Column('text')
description: string;

tvShow: TvShow | null;
```

### `src/module/content/persistence/entity/episode.entity.ts`

**Before (c5-s5)**

```typescript
@Column()
title: string;

@Column()
description: string;

@Column()
season: number;

@Column()
number: number;

@ManyToOne(() => TvShow, (tvShow) => tvShow.episodes)
tvShow: TvShow;

@OneToOne(() => Thumbnail)
@JoinColumn()
thumbnail: Thumbnail;

@OneToOne(() => Video, (video) => video.episode)
video: Video;
```

**After (c5-s6)**

```typescript
@Column({ type: 'varchar', length: 255, nullable: false })
title: string;

@Column('text')
description: string;

@Column({ type: 'int', nullable: false })
season: number;

@Column({ type: 'int', nullable: false })
number: number;

@Column({ type: 'uuid', nullable: false })
tvShowId: string;

@ManyToOne(() => TvShow, (tvShow) => tvShow.episodes)
tvShow: TvShow;

@OneToOne(() => Thumbnail)
@JoinColumn()
thumbnail: Thumbnail | null;

@OneToOne(() => Video, (video) => video.episode, {
  cascade: true,
})
video: Video | null;
```

### `src/module/content/persistence/entity/movie.entity.ts`

**Before (c5-s5)**

```typescript
thumbnail: Thumbnail;
```

**After (c5-s6)**

```typescript
thumbnail: Thumbnail | null;
```

### `src/module/content/persistence/entity/thumbnail.entity.ts`

**Before (c5-s5)**

```typescript
@Column()
url: string;
```

**After (c5-s6)**

```typescript
@Column({ type: 'varchar', nullable: false })
url: string;
```

### `src/module/content/persistence/entity/video.entity.ts`

**Before (c5-s5)**

```typescript
@Column()
url: string;

@Column()
sizeInKb: number;

@Column()
duration: number;
```

**After (c5-s6)**

```typescript
@Column({ type: 'varchar', nullable: false })
url: string;

@Column('int')
sizeInKb: number;

@Column('int')
duration: number;
```

### E2E test database cleanup

In the content upload and streaming tests, repository cleanup calls were replaced with direct test-database deletes. The upload test moved from `video-upload.spec.ts` to `admin/admin-movie.spec.ts`; the streaming test moved into `player/`.

**Before (c5-s5)**

```typescript
await videoRepository.deleteAll();
await movieRepository.deleteAll();
await contentRepository.deleteAll();
```

**After (c5-s6)**

```typescript
await testDbClient(Tables.Video).del();
await testDbClient(Tables.Movie).del();
await testDbClient(Tables.Thumbnail).del();
await testDbClient(Tables.Content).del();
```

The upload test route also changed:

**Before (c5-s5)**

```typescript
.post('/content/video')
```

**After (c5-s6)**

```typescript
.post('/admin/movie')
```

### `src/module/content/infra/module/typeorm/repository/default-typeorm.repository.ts`

**Before (c5-s5)**

```typescript
async deleteAll(): Promise<void> {
  if (process.env.NODE_ENV !== 'test') {
    throw new Error('This method can only be used in test environment');
  }
  const entities = await this.repository.find();
  await this.repository.remove(entities);
}
```

**After (c5-s6):** `deleteAll()` was removed from the base repository.

### `src/module/identity/persistence/repository/user.repository.ts`

**Before (c5-s5)**

```typescript
async clear(): Promise<{ count: number }> {
  try {
    return await this.model.deleteMany();
  } catch (error) {
    this.handleAndThrowError(error);
  }
}
```

**After (c5-s6):** `clear()` was removed; identity e2e tests now clear the user table directly with `testDbClient(Tables.User).del()`.

### `test/enum/table.enum.ts`

**Before (c5-s5)**

```typescript
export enum Tables {
  Plan = 'Plan',
  Subscription = 'Subscription',
}
```

**After (c5-s6)**

```typescript
export enum Tables {
  Plan = 'Plan',
  Subscription = 'Subscription',
  User = 'User',
  Video = 'Video',
  Movie = 'Movie',
  Content = 'Content',
  Thumbnail = 'Thumbnail',
}
```

**Compatibility note:** Upload clients must migrate from `POST /content/video` to `POST /admin/movie`; the old route is not retained. If the deployed database schema differs from the updated entity metadata, apply the corresponding database migration.

## Teacher explanation

`c5-s6` is a cleanup and clarity pass: the upload endpoint is now explicitly under an admin route, and the entity classes describe their database column types and nullable relationships more precisely. That makes the API’s purpose and the persistence model easier to understand, while making mismatches between TypeScript types and the database schema less likely.

The test changes illustrate another design principle: test-only cleanup should stay in test infrastructure, not become extra methods on production repositories. The trade-off is that tests now depend directly on the database table names, so changes to the schema or test database setup need corresponding test updates.

**Design lesson:** clearer boundaries and explicit persistence rules improve maintainability, but an endpoint rename is a client-facing breaking change. Existing clients must move from `POST /content/video` to `POST /admin/movie`, and deployed databases may need a migration if their schema does not match the updated entity definitions.

---------------------------------

Arquiteturas Evolutivas na Evolução de Domínio

Introdução
Esse módulo é super interessante e eu venho trabalhando nele há um bom tempo, nele eu mostro como evoluir o domínio analisando pontos importantes como:

Complexidade transacional

Divergência entre banco de dados e domínio

Complexidade e acoplamento em services

Como Adotar casos de uso, separar dominio e aplicação e adotar conceitos mais avançados de Hexagonal e Clean Architecture

Como usar conceitos de arquiteturas evolutivas para saber quando a arquitetura precisa de atenção



Todas essas coisas nos dizem muito sobre o caminho que a arquitetura está tomando e onde temos que agir aplicando os princípios de arquiteturas evolutivas para para acomodar o crescimento de forma sustentável.

Vamos falar sobre tansactions em banco de dados e como elas impactam na evolução do domínio, e como podemos evoluir o domínio de forma sustentável.

Vamos entender também porque Domain Driven Design (DDD) foi implementado e como ele nos ajuda a evoluir o domínio de forma sustentável, e como podemos aplicar conceitos de arquiteturas evolutivas para evoluir o domínio de forma sustentável.

------------------------------------------------
Quando Complexidade Aumenta
Nesse episódio começamos a implementar o suporte a séries no Fakeflix o que traz novos desafio de design de código.

Vamos fazer a configuração base para começar e trabalhar com conceitos mais avançados de transações e arquitetura.


# `c6-s1` compared with `c5-s6`

Comparação com a etapa anterior  
https://github.com/tech-leads-club/enterprise-apps-classes/compare/c5-s6...c6-s1

Código dessa etapa  
https://github.com/tech-leads-club/enterprise-apps-classes/tree/c6-s1

## O que mudou

- A infraestrutura TypeORM que era específica do módulo Content foi movida para `shared/module/persistence/typeorm`. As entidades e os repositórios de Content agora reutilizam essa implementação compartilhada.
- O modelo de conteúdo ganhou o campo opcional `ageRecommendation`; as entidades e relações de episódio e série foram ajustadas, incluindo a tabela `Episode` e o vínculo com `TvShow`.
- Foram adicionadas migrations para persistir as mudanças de schema, e a pasta `uploads` foi incluída no `.gitignore`.
- O módulo de persistência passou a registrar e exportar o `EpisodeRepository`, e a enum de tabelas de teste ganhou `Episode` e `TvShow`.

## O que foi adicionado

- Um fluxo administrativo de séries em `POST /admin/tv-show`, que cria uma série com título, descrição e thumbnail.
- Um fluxo de envio de episódios em `POST /admin/tv-show/:contentId/upload-episode`, com DTOs de request/response e validação de arquivo: thumbnail JPEG de até 1 MB e vídeo MP4 de até 1 GB.
- A criação de episódios verifica se a série existe, rejeita uma combinação repetida de temporada e número, e exige que novos episódios sigam o último número registrado naquela temporada.
- Ao criar um episódio, o serviço coordena a obtenção da duração do vídeo, a filtragem de profanidade e a recomendação etária; o resultado da recomendação é salvo no conteúdo.
- Foram adicionados serviços separados para metadados de vídeo, filtragem de profanidade e recomendação etária, além de testes e2e para criar séries, adicionar episódios e rejeitar episódio duplicado.

## Explicação do professor

Esta etapa amplia o domínio de Content: além de filmes, agora existe um fluxo para criar séries e adicionar episódios, com validações de negócio e endpoints próprios para administração. O caso de episódio também mostra como uma operação de aplicação coordena repositórios e serviços auxiliares, enquanto a recomendação etária passa a fazer parte do conteúdo persistido.

Ao mesmo tempo, a implementação evidencia decisões que precisam evoluir: os serviços de metadados, filtro e recomendação ainda são placeholders (retornam valores fixos ou simulados), e salvar a recomendação e o episódio são duas operações separadas, não transacionais. Se uma delas falhar, o banco pode ficar parcialmente atualizado; uma próxima evolução deve decidir como tratar essa consistência, por exemplo com uma transação ou um fluxo assíncrono apropriado.

Mover o suporte a TypeORM para `shared` demonstra extração de infraestrutura reutilizável quando há um segundo caso concreto. A fronteira compartilhada deve continuar limitada a mecanismos genéricos de persistência, sem absorver regras específicas de Content.

-----------------------------------
Divergência Entre Banco de Dados e Domínio
Conforme nosso código evolui é comum ter uma divergência entre a estrutura do banco de dados com a estrutura necessária para o domínio, e esse na verdade é um sinal importante para se analisar e saber quando a arquitetura precisa evoluir.

Nessa aula vamos entender como analisar e o que fazer quando isso acontece.

-----------------------------------

# `c6-s2` compared with `c6-s1`

Comparação com a etapa anterior  
https://github.com/tech-leads-club/enterprise-apps-classes/compare/c6-s1...c6-s2

Código dessa etapa  
https://github.com/tech-leads-club/enterprise-apps-classes/tree/c6-s2

## O que mudou

- `ContentManagementService` deixou de devolver a entidade TypeORM `Content` ao criar filmes e séries. Agora retorna modelos distintos: `MovieContentModel` e `TvShowContentModel`.
- O serviço passou a chamar operações específicas do repositório (`saveMovie`, `saveTvShow` e `findTvShowContentById`) em vez de salvar ou buscar diretamente um `Content` genérico.
- As relações `movie` e `tvShow` na entidade de persistência `Content` passaram a ser opcionais, refletindo que um conteúdo pode ser de um tipo ou do outro.
- O controller de séries passou a acessar `content.tvShow.id` diretamente, removendo o non-null assertion e o TODO que indicava esse ajuste pendente.

## O que foi adicionado

- `MovieContentModel` e `TvShowContentModel`, modelos de domínio distintos que definem o tipo de conteúdo ao serem criados; o modelo de série também inclui `releaseDate`.
- Métodos no `ContentRepository` para converter esses modelos de domínio em entidades TypeORM ao salvar, e para reconstruir o modelo de série ao consultar.

## Explicação do professor

Esta etapa responde à divergência entre o formato exigido pelo domínio e a entidade que representa a tabela no banco. Filme e série deixam de ser tratados como um `Content` genérico no serviço: cada fluxo usa um modelo com tipo próprio, enquanto o repositório faz a conversão para a entidade TypeORM. Assim, a lógica de aplicação trabalha com um contrato mais próximo dos conceitos do negócio, e detalhes de gravação e consulta ficam concentrados na persistência.

A separação ainda é parcial: os novos modelos continuam referenciando entidades TypeORM (`Movie` e `TvShow`), então o domínio não está totalmente independente da persistência. O ganho aqui é incremental—primeiro separar a forma do conteúdo; depois, se isso trouxer valor, pode-se também remover esses tipos de infraestrutura dos modelos. O repositório é a fronteira natural para essa tradução, evitando espalhar mapeamentos por controllers e serviços.

### Resumo da aula baseado na transcrição

Fonte: [Divergência Entre Banco de Dados e Domínio](https://www.techleads.club/c/fundamentos-do-desenvolvimento-de-software-enterprise/sections/426262/lessons/1639565).

**O sinal para evoluir a arquitetura (00:00–04:34):** A tabela `Content` representa tanto filmes quanto séries, mas o código precisa saber com qual dos dois está trabalhando. Relações opcionais obrigam a repetir verificações ou usar `!` para afirmar que uma propriedade existe. Quando esse conhecimento começa a se espalhar pela aplicação, a divergência entre banco e domínio indica uma necessidade concreta de abstração, não uma justificativa para adotar uma arquitetura completa antecipadamente.

**A solução mínima para essa divergência (04:35–08:45):** Criar `MovieContentModel` e `TvShowContentModel`, cujos construtores definem o tipo de conteúdo sem recebê-lo do consumidor. O modelo de filme exige `movie`, e o de série exige `tvShow`. Não é necessário criar modelos para todas as tabelas: vídeo, thumbnail e os objetos relacionados continuam usando as entidades existentes porque suas estruturas ainda atendem ao problema. Essa reutilização parcial é uma escolha deliberada para limitar o custo de mapeamento.

**Onde fica a tradução (08:47–12:24):** Os serviços passam a construir e retornar os novos modelos, enquanto o repositório converte esses objetos para `Content` ao persistir e reconstrói o modelo na volta. Assim, controllers e serviços recebem tipos mais específicos, sem repetir as mesmas suposições sobre relações opcionais. As afirmações de tipo necessárias ao mapeamento ficam concentradas na infraestrutura, onde a operação conhece o objeto que está salvando.

**A alternativa considerada (09:31–11:09 e 13:20–14:36):** O professor prefere repositórios separados para filmes e séries, com operações como `save` e `find` naturalmente específicas de cada tipo. Na aula, mantém um único `ContentRepository` com `saveMovie`, `saveTvShow` e `findTvShowContentById` por simplicidade. O custo é aumentar a quantidade de métodos específicos dentro do repositório compartilhado. Ao final da implementação, ele mostra os testes passando.

**O trade-off e a próxima evolução (14:40–16:24):** O mapeamento adiciona complexidade à infraestrutura para reduzir complexidade acidental e chances de erro no domínio. Se essa tradução crescer, o padrão Data Mapper pode separar os mapeamentos em classes próprias; isso é uma possibilidade discutida, não algo implementado nesta etapa. O objetivo não é declarar que o projeto usa 100% DDD ou Clean Architecture, mas aplicar fundamentos que resolvam o problema atual e deixem espaço para a evolução.

**Lição central:** Use os problemas que aparecem no código como evidência para decidir quando abstrair. Adicione apenas a separação necessária para tornar o domínio mais claro, comparando o custo do mapeamento centralizado com o custo de espalhar condicionais e suposições pela aplicação.

### A lição central demonstrada no código

Os exemplos abaixo são trechos de `c6-s1` e `c6-s2`, não novas alterações na aplicação.

#### 1. O serviço deixa de criar um conteúdo genérico

Em `ContentManagementService`, a criação da série passa a usar um modelo específico. O consumidor não precisa informar `type`: o construtor de `TvShowContentModel` define `ContentType.TV_SHOW`.

**Antes (c6-s1)**

```typescript
async createTvShow(tvShow: {
  //TODO add userId
  title: string;
  description: string;
  thumbnailUrl?: string;
}): Promise<Content> {
  const content = new Content({
    title: tvShow.title,
    description: tvShow.description,
    type: ContentType.TV_SHOW,
    tvShow: new TvShow({}),
  });

  if (tvShow.thumbnailUrl && content.tvShow) {
    content.tvShow.thumbnail = new Thumbnail({
      url: tvShow.thumbnailUrl,
    });
  }
  return await this.contentRepository.save(content);
}
```

**Depois (c6-s2)**

```typescript
async createTvShow(tvShow: {
  //TODO add userId
  title: string;
  description: string;
  thumbnailUrl?: string;
}): Promise<TvShowContentModel> {
  const content = new TvShowContentModel({
    title: tvShow.title,
    description: tvShow.description,
    tvShow: new TvShow({}),
  });

  if (tvShow.thumbnailUrl && content.tvShow) {
    content.tvShow.thumbnail = new Thumbnail({
      url: tvShow.thumbnailUrl,
    });
  }
  return await this.contentRepository.saveTvShow(content);
}
```

#### 2. A nova abstração resolve apenas a relação que divergiu

Estes trechos do novo `TvShowContentModel` mostram a relação obrigatória e o tipo definido durante a construção. O objeto relacionado continua sendo a entidade existente `TvShow`: a aula não cria modelos novos para todas as tabelas.

**Adicionado em c6-s2 — declarações do modelo**

```typescript
import { TvShow } from '@contentModule/persistence/entity/tv-show.entity';
```

```typescript
tvShow: TvShow;
```

**Adicionado em c6-s2 — trecho do construtor**

```typescript
Object.assign(this, {
  ...data,
  id: data.id ? data.id : randomUUID(),
  //encapsulates the creation
  type: ContentType.TV_SHOW,
  ageRecommendation: data.ageRecommendation || null,
  releaseDate: data.releaseDate || null,
  createdAt: data.createdAt || Date.now(),
  updatedAt: data.updatedAt || Date.now(),
  deletedAt: data.deletedAt,
  tvShow: data.tvShow,
});
```

#### 3. O repositório concentra a tradução para o banco

O novo `saveTvShow` recebe o modelo específico, cria a entidade TypeORM para persistir e devolve um modelo de série. Essa complexidade fica em um lugar, em vez de exigir que cada consumidor conheça a entidade genérica.

**Adicionado em c6-s2 — ContentRepository**

```typescript
async saveTvShow(entity: TvShowContentModel): Promise<TvShowContentModel> {
  const content = new Content({
    id: entity.id,
    title: entity.title,
    description: entity.description,
    type: entity.type,
    ageRecommendation: entity.ageRecommendation,
    tvShow: entity.tvShow,
  });
  await super.save(content);

  return new TvShowContentModel({
    id: content.id,
    title: content.title,
    description: content.description,
    tvShow: content.tvShow!,
    createdAt: content.createdAt,
    updatedAt: content.updatedAt,
    deletedAt: content.deletedAt,
  });
}
```

#### 4. O consumidor recebe um contrato mais específico

No retorno de `AdminTvShowController`, a relação já está declarada como obrigatória no modelo recebido. O `!` sai do controller; no exemplo anterior, a afirmação necessária ao mapeamento permanece dentro do repositório.

**Antes (c6-s1)**

```typescript
tvShowId: content.tvShow!.id,
```

**Depois (c6-s2)**

```typescript
tvShowId: content.tvShow.id,
```

**O que os exemplos demonstram:** O banco continua usando `Content`, mas a aplicação passa a trabalhar com um modelo de série. A abstração foi adicionada onde surgiu a necessidade, mantendo as outras entidades e centralizando o mapeamento.

-----------------------------------

# c6-s3 — Transações: Isolamento e Transações Globais

Transações - Isolamento e Transações Globais
O isolamento de transações é fundamental para garantir que as leituras e escritas no banco de dados ocorram de forma confiável, sem que atualizações concorrentes causem inconsistências. Cada nível de isolamento (Read Uncommitted, Read Committed, Repeatable Read e Serializable) define o quão “separadas” e seguras são as transações entre si, equilibrando performance e integridade dos dados.

Já os mecanismos de lock (bloqueios) lidam com concorrência no acesso aos registros:

Lock Otimista: não bloqueia o registro assim que é lido, confiando que não haverá alterações concorrentes. Cada registro tem um campo de versão (ou timestamp). Na hora de atualizar, o banco verifica se a versão continua a mesma; caso tenha mudado, ocorre conflito e a aplicação precisa tratar esse cenário. É ideal em sistemas em que conflitos de escrita são menos frequentes, pois diminui a contenção e aumenta a escalabilidade.

Lock Pessimista: bloqueia (trava) o registro de forma exclusiva assim que ele é lido para atualização, impedindo que outras transações modifiquem o mesmo dado. Dessa forma, não há conflitos na hora do commit, mas pode gerar gargalos em sistemas com muitas atualizações simultâneas.

Fonte: [Transcrição da aula](https://www.techleads.club/c/fundamentos-do-desenvolvimento-de-software-enterprise/sections/426262/lessons/1639594).

Comparação com a etapa anterior  
https://github.com/tech-leads-club/enterprise-apps-classes/compare/c6-s2...c6-s3

Código dessa etapa  
https://github.com/tech-leads-club/enterprise-apps-classes/tree/c6-s3

## O que mudou e o que foi adicionado

Foi adicionada a biblioteca `typeorm-transactional`, e `createEpisode` recebeu `@Transactional()`. A infraestrutura passou a registrar o `DataSource` com essa biblioteca, habilitou logs SQL e inicializou o contexto transacional no setup e2e. Não foram adicionados locks, configurações explícitas de isolamento ou novos testes nesta comparação.

### A mudança central no código

**Antes (c6-s2) — duas gravações separadas dentro de createEpisode**
Desta forma não é transacional, pode ocorrer de uma gravação ser feita e a outra falhar, deixando o banco em estado inconsistente.
Colocou os logs e viu que o typeorm fez duas transações separadas, uma para cada gravação.

```typescript
await this.contentRepository.saveTvShow(content);
await this.episodeRepository.save(episode);
```

**Depois (c6-s3) — o método recebe o decorator**

```typescript
import { Transactional } from 'typeorm-transactional';
```

```typescript
@Transactional()
async createEpisode(
  contentId: string,
  episodeData: CreateEpisodeRequestDto & {
    videoUrl: string;
    videoSizeInKb: number;
  },
): Promise<Episode>
```

O corpo do método, incluindo as duas gravações, permanece igual. O contexto transacional permite que as operações de banco participantes compartilhem a transação, inclusive quando chamadas por serviços diferentes. Neste exemplo, também inclui as consultas executadas dentro de `createEpisode`; não se limita aos dois saves finais.

**Adicionado à configuração TypeORM**

```typescript
async dataSourceFactory(options) {
  if (!options) {
    throw new Error('Invalid options passed');
  }

  return addTransactionalDataSource(new DataSource(options));
}
```

**Adicionado ao início de createNestApp, no setup e2e**

```typescript
initializeTransactionalContext();
```

Depois mostrou os logs e todo o contexto da requisição estava dentro de uma transação, incluindo as consultas e os saves. A contrapartida é que a transação permanece aberta por mais tempo, ocupando a conexão e o banco. É um cenário comum onde uma service pode chamar outra service, que chama um repository, e todas as operações de banco participam da mesma transação. 

O decorator sozinho não basta: a biblioteca precisa do contexto inicializado antes do uso e do `DataSource` registrado. Nesta comparação, a inicialização aparece no setup de testes; o bootstrap da aplicação não recebeu uma alteração equivalente.

## Tipos de Isolamento de Transação Postgres (ou MySQL) - Bancos de dados relacionais

A transaction garante atomicidade, por exemplo se tem 3 updates só vai dar sucesso se os 3 updates forem bem sucedidos, caso contrário vai dar rollback e nenhum update vai ser persistido.

**Read Uncommited** no Postgres é tratado como Read Committed, então não tem diferença entre os dois.

**Read Committed** significa que cada consulta SELECT dentro da transação só vai ver dados que já foram commitados, então se outra transação fez um update e ainda não deu commit, a transação atual não vai ver esse update. Neste caso nao tem como garantir que algo mudou enquanto esta lendo, pode ter lido um episodio que outra transacao acabou de atualizar e quando a transacao atual for dar update nesse episodio pode ter um conflito, então é importante avaliar se realmente precisa desse nível de isolamento.

**Repeatable Read** significa que se você fizer um SELECT e depois fizer outro SELECT dentro da mesma transação, você vai ver os mesmos dados, mesmo que outra transação tenha feito um update e commitado entre os dois SELECTs. Ou seja, é um snapshot da primeira leitura.

**Serializable** é o nível mais alto de isolamento, onde a transação vai ser executada como se fosse a única transação no banco, então não vai ter nenhum tipo de conflito com outras transações. Mas isso pode gerar deadlocks e falhas de concorrência, então é importante avaliar se realmente precisa desse nível de isolamento.

Normalmente o **Read Committed** é suficiente para a maioria dos casos, mas é importante avaliar o fluxo de negócio e a frequência de concorrência para decidir se precisa de um nível mais alto de isolamento.

## Locks

**Lock Otimista:** não bloqueia o registro assim que é lido, confiando que não haverá alterações concorrentes. Cada registro tem um campo de versão (ou timestamp). Na hora de atualizar, o banco verifica se a versão continua a mesma; caso tenha mudado, ocorre conflito e a aplicação precisa tratar esse cenário. É ideal em sistemas em que conflitos de escrita são menos frequentes, pois diminui a contenção e aumenta a escalabilidade.

O Lock otimista vai falhar se a versão do registro mudou, então a aplicação precisa tratar esse cenário, por exemplo, tentando novamente ou retornando um erro para o usuário.

**Lock Pessimista:** bloqueia (trava) o registro de forma exclusiva assim que ele é lido para atualização, impedindo que outras transações modifiquem o mesmo dado. Dessa forma, não há conflitos na hora do commit, mas pode gerar gargalos em sistemas com muitas atualizações simultâneas.

O Lock pessimista é mais simples de implementar, mas pode gerar contenção e deadlocks. Com muitos acessos esse tipo de lock pode ser um problema, então é importante avaliar se realmente precisa desse nível de proteção.

Nesse caso por exemplo o upload do vídeo pode levar 3 minutos por exemplo, vai manter a transação aberta por 3 minutos, então é importante avaliar se realmente precisa desse nível de proteção. É importante avaliar cada fluxo de negócio e a frequência de concorrência para decidir se precisa de um lock otimista ou pessimista.

## Resumo da aula baseado na transcrição

**Por que juntar as operações (00:00–05:45):** Os logs mostram que salvar um episódio com seu vídeo pode ser transacional dentro daquela chamada TypeORM, mas isso não torna automaticamente atômica a atualização de conteúdo feita em outra chamada. A aula demonstra como o decorator reúne as operações participantes em uma transação de escopo mais amplo. Aqui, “global” significa propagação do contexto na aplicação, não uma transação distribuída entre serviços HTTP ou bancos independentes.

**Atomicidade não é proteção completa contra concorrência (05:52–09:39):** Commit e rollback tratam a gravação como uma unidade. Isolamento trata o que uma transação observa enquanto outras executam. Em `Read Committed`, duas requisições ainda podem verificar que um episódio não existe e tentar criá-lo ao mesmo tempo. Colocar os saves na mesma transação não elimina, por si só, essa disputa.

| Nível discutido | Ideia principal |
|---|---|
| Read Uncommitted | Permite leituras de alterações ainda não confirmadas. No PostgreSQL, é tratado como Read Committed. |
| Read Committed | Lê dados confirmados; consultas sucessivas podem observar alterações confirmadas por outras transações. |
| Repeatable Read | Mantém uma visão estável dos dados na transação, conforme a implementação do banco. |
| Serializable | Busca um resultado equivalente à execução serial; pode exigir repetição de transações que falham por conflito. |

**Locks são outra decisão (09:39–15:09):** O professor apresenta controle otimista por versão e bloqueio pessimista, mas não os incorpora ao código desta etapa. No controle otimista, a atualização precisa verificar a versão e tratar o conflito; no pessimista, operações concorrentes podem esperar pelo bloqueio, falhar por timeout ou participar de um deadlock. Nenhum deles deve ser adotado apenas porque parece mais seguro: a escolha depende do fluxo, da frequência de conflitos e do custo da contenção.

**O custo do escopo amplo (15:11–19:05):** A transação envolve também o trabalho feito entre as consultas e as gravações, como chamadas aos serviços auxiliares. Se esse trabalho demorar, a conexão e a transação podem permanecer ocupadas por muito tempo. A aula propõe acompanhar a duração como uma fitness function: definir um limite a partir de medições e do contexto para indicar quando a arquitetura precisa ser revista. Os exemplos de 10 ou 30 segundos são referências da discussão, não limites implementados no Fakeflix.

## Explicação do professor

**Lição central:** Escolha separadamente a unidade que precisa ser atômica, a proteção necessária contra concorrência e o tempo aceitável de transação. Um decorator pode resolver a propagação entre repositórios com poucas linhas, mas não resolve automaticamente disputas de negócio e pode ampliar demais o tempo de ocupação do banco.

No painel administrativo do exemplo, o professor aceita o risco de concorrência por considerar pouco provável haver uploads simultâneos para a mesma série. Isso é uma decisão contextual, não uma garantia de consistência para qualquer aplicação. Para um fluxo concorrente, a combinação de série, temporada e número também merece uma restrição de unicidade no banco; a verificação prévia no serviço, sozinha, não impede inserções simultâneas.

**🧭 Mentor:** Ao avaliar esse padrão, meça a duração da transação real, não apenas a requisição HTTP inteira. Uploads anteriores à entrada no método decorado não fazem necessariamente parte dela; chamadas externas executadas dentro do método podem prolongá-la e seus efeitos não são desfeitos pelo rollback do banco.

--------------------------------------
Transações - Transaction Manager e Unit of Work
Em aplicações que manipulam dados críticos, garantir a consistência e a integridade das informações é fundamental. Dois padrões que ajudam nesse processo são o Transaction Manager e o Unit of Work. Eles organizam como as transações são gerenciadas e como as alterações em objetos são rastreadas antes de serem enviadas ao banco de dados.

Transaction Manager
O que é: Um componente que controla o ciclo de vida das transações — abrir (begin), confirmar (commit) ou desfazer (rollback).

Vantagens:

Centraliza o gerenciamento de transações, deixando a lógica de negócio independente desses detalhes.

Torna o código mais limpo e padronizado.

Facilita a manutenção e o reuso de código em diferentes partes da aplicação.

Unit of Work
O que é: Um padrão que rastreia todas as mudanças (inserções, atualizações, exclusões) em um conjunto de objetos dentro de uma sessão, aplicando-as de uma só vez no final.

Vantagens:

Garante que todas as alterações sejam persistidas dentro de uma mesma transação, mantendo a coerência dos dados.

Reduz a quantidade de operações no banco ao agrupar mudanças em lote.

Integra bem com ORMs, pois facilita o processo de detecção de mudanças e persistência de forma automática.

# c6-s4 — Transações: Transaction Manager e Unit of Work

Fonte: [Transcrição da aula](https://www.techleads.club/c/fundamentos-do-desenvolvimento-de-software-enterprise/sections/426262/lessons/1639645).

Comparação com a etapa anterior  
https://github.com/tech-leads-club/enterprise-apps-classes/compare/c6-s3...c6-s4

Código dessa etapa  
https://github.com/tech-leads-club/enterprise-apps-classes/tree/c6-s4

## O que mudou

- Removido `typeorm-transactional` e o decorator `@Transactional()` introduzidos na etapa anterior.
- As classes dos repositórios passaram a receber `EntityManager` em vez de `DataSource`; a base do repositório agora obtém o repositório TypeORM por `entityManager.getRepository(...)`.
- `ContentManagementService` deixou de delegar a transação ao decorator e agora chama explicitamente um `TransactionManagerService` para persistir conteúdo e episódio juntos.
- O setup de testes deixou de inicializar o contexto global da biblioteca transacional.
- Os testes e2e de streaming pararam de injetar repositórios apenas para limpeza, seguindo a limpeza direta das tabelas de teste adotada anteriormente.
- A configuração do TypeORM voltou a desativar o logging SQL depois da inspeção usada para demonstrar a transação.

## O que foi adicionado

- `TransactionManagerService`, com escopo transient, que abre uma transação do TypeORM, cria repositórios vinculados ao `EntityManager` daquela transação e executa o trabalho recebido.
- Providers de repositórios criados por factory na `PersistenceModule`, para fornecer instâncias normais baseadas em `dataSource.manager`.
- Um fluxo explícito em `createEpisode`: as gravações de conteúdo e episódio usam os repositórios transacionais dentro de `executeWithinTransaction`.

## Antes e depois no serviço

**Antes (c6-s3)**

```typescript
@Transactional()
async createEpisode(
  contentId: string,
  episodeData: CreateEpisodeRequestDto & {
    videoUrl: string;
    videoSizeInKb: number;
  },
): Promise<Episode> {
  // validações e preparação da entidade...
  await this.contentRepository.saveTvShow(content);
  await this.episodeRepository.save(episode);
  return episode;
}
```

**Depois (c6-s4)**

```typescript
async createEpisode(
  contentId: string,
  episodeData: CreateEpisodeRequestDto & {
    videoUrl: string;
    videoSizeInKb: number;
  },
): Promise<Episode> {
  // validações e preparação da entidade...
  return this.transactionManagerService.executeWithinTransaction(
    async () => {
      await this.transactionManagerService.transactionalContentRepository // não é o mesmo que this.contentRepository, é uma instância criada dentro da transação com lifecycle isolado
        .saveTvShow(content);
      await this.transactionManagerService.transactionalEpisodeRepository
        .save(episode);
      return episode;
    },
  );
}
```

## Código novo: Transaction Manager

```typescript
@Injectable({ scope: Scope.TRANSIENT })
export class TransactionManagerService {
  transactionalContentRepository: ContentRepository;
  transactionalEpisodeRepository: EpisodeRepository;

  constructor(@Inject(DataSource) readonly dataSource: DataSource) {}

  async executeWithinTransaction<T>(work: () => Promise<T>): Promise<T> {
    return this.dataSource.transaction(async (transactionManager) => {
      this.transactionalContentRepository = new ContentRepository(
        transactionManager,
      );
      this.transactionalEpisodeRepository = new EpisodeRepository(
        transactionManager,
      );

      return work();
    });
  }
}
```
Esse código acima é um exemplo de Unit of Work, que coordena múltiplas gravações em uma transação. Ele não implementa um rastreador genérico de alterações que detecta automaticamente inserções, atualizações e exclusões.

Os repositórios recebem o manager em vez do datasource:

```typescript
constructor(readonly entityManager: EntityManager) {
  super(Content, entityManager);
}
```

## Resumo da aula baseado na transcrição

**Por que trocar o decorator (00:00–01:20):** A aula parte da transação global introduzida no episódio anterior e pergunta o que fazer quando ela é ampla demais. O decorator torna a propagação simples, mas pode manter uma transação aberta durante consultas, validações e chamadas auxiliares que não precisam estar dentro do trecho crítico.

**O padrão demonstrado (01:23–04:15):** O `TransactionManagerService` abre a transação e cria repositórios com o `EntityManager` transacional. O serviço executa as gravações por essas instâncias; se o callback falhar, a transação do TypeORM faz rollback. A mesma ideia pode ser implementada com mecanismos equivalentes em outros ORMs.

**Quando a transação precisa começar antes (04:17–06:17):** Para colocar uma leitura ou um lock pessimista dentro da transação, ela precisa começar antes dessa leitura, e todos os repositórios envolvidos devem usar o manager transacional. Isso aumenta a complexidade de coordenação e pode exigir passar o manager entre serviços. A aula evita essa extensão porque o fluxo atual é simples.

**Cuidado com estado compartilhado (06:20–08:19):** O service guarda as instâncias transacionais em propriedades. Como providers Nest são singleton por padrão, compartilhá-las entre requisições poderia causar sobrescrita concorrente. O escopo transient cria uma instância nova quando o service é resolvido, isolando esse estado no uso demonstrado.

**EntityManager versus DataSource (08:19–11:28):** O `DataSource` é a conexão global; o `EntityManager` pode representar o contexto da transação. Por isso, os repositórios aceitam um `EntityManager`, e as factories na `PersistenceModule` mantêm o uso normal funcionando com `dataSource.manager`. O fluxo escolhe explicitamente repositórios normais ou transacionais conforme a operação necessita.

**O trade-off medido (11:30–11:58):** O exemplo final usa transação apenas nas duas gravações que precisam ser atômicas. Com isso, consultas e validações ficam fora da transação, reduzindo seu tempo de vida comparado à abordagem global.

## Explicação do professor

**Lição central:** Um Transaction Manager torna explícitos o início e o escopo da unidade atômica. O Unit of Work, neste exemplo, é a coordenação de múltiplas gravações em uma transação; não foi implementado um rastreador genérico de alterações que detecta automaticamente inserções, atualizações e exclusões.

O decorator da etapa anterior é mais enxuto e pode ser suficiente para fluxos curtos. O manager explícito dá mais controle sobre quando a transação começa e quais repositórios participam, mas exige fábricas, instâncias transacionais e cuidado com ciclo de vida e propagação do `EntityManager`. A escolha deve seguir a necessidade: não introduza esse mecanismo só pelo nome do padrão.

**🧭 Mentor:** Neste código, as referências `transactionalContentRepository` e `transactionalEpisodeRepository` só são inicializadas dentro de `executeWithinTransaction`; não as use fora do callback. Se outras entidades ou serviços precisarem participar depois, prefira passar um contexto de transação explícito ou encapsular o callback/API para tornar impossível usar repositórios transacionais antes da inicialização.

--------------------------------------------
# c6-s5 — Separando Services e Use Cases

Separando Services e Use Cases
Nesta aula vamos entender o momento certo de adotar use cases (casos de uso) para destravar a escalabilidade de um módulo que já começou a virar “macarrão” de services.

Você vai acompanhar, passo a passo, como:

Identificar o sinal vermelho: transações espalhadas, services chamando outros services e latência crescente — o clássico emaranhado difícil de testar e manter.

Separar orquestração de regras de negócio: criar uma camada de UseCase (orquestra) e manter os Domain/Business Services focados em lógica, sem persistir dados.

Refatorar na prática: mover métodos de ContentManagementService para CreateMovieUseCase, CreateEpisodeUseCase, GetStreamingUrlUseCase etc., renomeando e quebrando responsabilidades.

Dominar transações com typeorm-transactional: abrir/fechar transação no ponto certo, sem bloquear banco por minutos enquanto o vídeo processa.

Aplicar padrões de suporte: validações isoladas, workflow por etapas e passagem de entidades de domínio como objetos vivos (em vez de parâmetros soltos).

Resultados imediatos: menos dependências circulares, testes simplificados, código preparado para filas assíncronas e crescimento saudável do módulo.

📗Arquitetura Limpa: o Guia do Artesão Para Estrutura e Design de Software

https://www.amazon.com.br/Arquitetura-Limpa-Artes%C3%A3o-Estrutura-Software/dp/8550804606

🔴 Live: Design e arquitetura de software na prática com Rodrigo Branas
https://www.techleads.club/c/eventos-da-comunidade/live-design-e-arquitetura-de-software-na-pratica-com-rodrigo-branas

🔴 Meetup: Excelência Técnica - Modelagem Eficaz de Aggregates com Rodrigo Branas
https://www.techleads.club/c/eventos-da-comunidade/live-branas-sem-limite


typeorm-transactional

Fonte: [Transcrição da aula](https://www.techleads.club/c/fundamentos-do-desenvolvimento-de-software-enterprise/sections/426262/lessons/1639668).

Comparação com a etapa anterior  
https://github.com/tech-leads-club/enterprise-apps-classes/compare/c6-s4...c6-s5

Código dessa etapa  
https://github.com/tech-leads-club/enterprise-apps-classes/tree/c6-s5

## O que mudou

- `ContentManagementService` foi removido: seus fluxos passaram para use cases específicos, com nomes que deixam claro onde cada operação começa.
- `MediaPlayerService` também foi removido; a obtenção da URL de streaming agora é responsabilidade de `GetStreamingURLUseCase`.
- O episódio passou a ser montado e validado antes da persistência; `EpisodeLifecycleService` concentra as regras de sequência e unicidade, e `VideoProcessorService` encapsula o processamento de vídeo.
- A idade recomendada agora é aplicada ao objeto de conteúdo (`MovieContentModel` ou `TvShowContentModel`) em vez de ser calculada a partir de uma URL e retornada como valor separado.
- Os services são usados como colaboradores sem persistir dados. Os use cases coordenam chamadas e repositórios, mantendo as gravações num ponto central e facilitando o controle da unidade de trabalho.
- A transação explícita do `TransactionManagerService` da etapa anterior foi substituída por `runInTransaction` de `typeorm-transactional`. O contexto da biblioteca passou a ser inicializado na aplicação, no setup de testes e no setup de migrations; os repositórios voltaram a usar `DataSource.manager`.
- `Video.duration` tornou-se anulável: no fluxo apresentado, a duração ainda não é conhecida durante o upload e será preenchida pelo processamento futuro. Foi adicionada uma migration para remover a restrição `NOT NULL`, e DTOs e testes e2e passaram a aceitar `duration: null`.
- Os controladores e testes de integração agora chamam/injetam os use cases em vez do antigo service de gerenciamento. A configuração de testes também inclui o módulo de conteúdo no teste de TV Show.

## O que foi adicionado

- `CreateMovieUseCase`, `CreateTvShowUseCase`, `CreateTvShowEpisodeUseCase` e `GetStreamingURLUseCase`.
- `EpisodeLifecycleService`, `VideoProcessorService` e `ContentDistributionService`, extraindo validação, processamento e início da distribuição para colaboradores separados.
- Persistência atômica no caso de uso de episódio: salvar o conteúdo e o episódio e iniciar a distribuição dentro de `runInTransaction`; se uma etapa falhar, as gravações são revertidas.
- Uma migration que permite armazenar vídeo sem duração enquanto o processamento assíncrono ainda não a calculou.

## Antes e depois: criar episódio

**Antes (c6-s4): o service acumulava validação, preparação do vídeo, regra de negócio e persistência**

```typescript
async createEpisode(
  contentId: string,
  episodeData: CreateEpisodeRequestDto & {
    videoUrl: string;
    videoSizeInKb: number;
  },
): Promise<Episode> {
  const content = await this.contentRepository.findTvShowContentById(
    contentId,
    ['tvShow'],
  );
  // valida duplicidade e sequência do episódio...
  const episode = new Episode({
    ...episodeData,
    tvShow: content.tvShow,
    video: new Video({
      url: episodeData.videoUrl,
      duration: await this.videoMetadataService.getVideoDurantaion(
        episodeData.videoUrl,
      ),
      sizeInKb: episodeData.videoSizeInKb,
    }),
  });
  // filtros e idade recomendada...
  return this.transactionManagerService.executeWithinTransaction(
    async () => {
      await this.transactionManagerService.transactionalContentRepository
        .saveTvShow(content);
      await this.transactionManagerService.transactionalEpisodeRepository
        .save(episode);
      return episode;
    },
  );
}
```

**Depois (c6-s5): o use case orquestra; services apoiam e não persistem**

```typescript
const episode = new Episode({
  title: episodeData.title,
  description: episodeData.description,
  season: episodeData.season,
  number: episodeData.number,
  tvShow: content.tvShow,
});

await this.episodeLifecycleService.checkEpisodeConstraintsOrThrow(episode);

const video = new Video({
  url: episodeData.videoUrl,
  sizeInKb: episodeData.videoSizeInKb,
});
await this.videoProcessorService.processMetadataAndSecurity(video);
await this.ageRecommendationService.setAgeRecommendationForContent(content);
episode.video = video;

return runInTransaction(async () => {
  await this.contentRepository.saveTvShow(content);
  const savedEpisode = await this.episodeRepository.save(episode);
  await this.contentDistributionService.distributeContent(content.id);
  return savedEpisode;
});
```

## Código novo: responsabilidade única nos services

O caso de uso transforma a regra de domínio de sequência em uma operação com nome claro, recebendo a própria entidade em vez de parâmetros desconectados:

```typescript
async checkEpisodeConstraintsOrThrow(episode: Episode) {
  const duplicate = await this.episodeRepository.existsBy({
    season: episode.season,
    number: episode.number,
    tvShowId: episode.tvShow.id,
  });
  if (duplicate) {
    throw new BadRequestException(
      `Episode with season ${episode.season} and number ${episode.number} already exists`,
    );
  }

  const lastEpisode =
    await this.episodeRepository.findByLastEpisodeByTvShowAndSeason(
      episode.tvShow.id,
      episode.season,
    );
  if (lastEpisode && lastEpisode.number + 1 !== episode.number) {
    throw new BadRequestException(
      `Episode number should be ${lastEpisode.number + 1}`,
    );
  }
}
```

`AgeRecommendationService` também modifica o objeto recebido; assim, o use case salva o mesmo objeto já atualizado:

```typescript
async setAgeRecommendationForContent(
  content: TvShowContentModel | MovieContentModel,
): Promise<void> {
  content.ageRecommendation = 18;
}
```

## Resumo da transcrição

- **Quando separar use cases:** a separação não é uma regra para toda aplicação pequena. Ela começa a valer a pena quando um service de gerenciamento passa a acumular vários fluxos, chama outros services que também persistem e fica difícil entender o caminho de uma operação.
- **Services versus use cases:** o use case representa a ação do usuário/sistema e é a entrada legível do fluxo. Ele orquestra buscas, validações, services e persistência. Services menores concentram capacidades reutilizáveis ou regras específicas, como validar a ordem de episódios ou processar segurança e metadados do vídeo.
- **Por que centralizar persistência:** se cada service salvar por conta própria, o fluxo pode abrir várias gravações, exigir propagação de contexto transacional e tornar a operação mais lenta e difícil de manter atomicamente. Neste exemplo, o use case reúne as gravações que precisam ser confirmadas juntas.
- **Entidade como entrada:** passar `Episode` ou o modelo de conteúdo deixa explícito qual objeto será validado ou alterado; passar muitos valores soltos e retornar um valor separado torna mudanças futuras mais espalhadas.
- **Duração do vídeo:** como a extração de metadados poderá ocorrer de forma assíncrona, o vídeo é criado sem duração e a coluna aceita `NULL` até que o processamento atualize esse dado.
- **Transação:** a transação cobre a persistência do conteúdo, do episódio e o disparo síncrono do início da distribuição. O professor contrasta isso com manter uma transação aberta durante upload/processamento demorado, o que aumentaria bloqueios e latência.
- **Evolução gradual:** use cases e services organizados por fluxo tornam mais fácil acrescentar processamento assíncrono, filas e validações sem voltar a concentrar tudo num service genérico.

## Explicação do professor

A mudança principal não é apenas trocar uma classe chamada `Service` por várias classes. É tornar explícito o fluxo da aplicação: cada use case nomeia a operação e controla a orquestração; colaboradores menores encapsulam regras ou tarefas específicas; e o use case decide quando persistir. Isso reduz o emaranhado de dependências e também dá um lugar natural para definir o limite da transação.

O desenho também evita que um serviço de processamento de vídeo ou de recomendação se torne dono da gravação do conteúdo. Eles alteram/avaliam os objetos que recebem, enquanto o use case coordena o resultado. Para uma aplicação simples, essa estrutura pode ser excesso; o sinal para adotá-la é a dor concreta de fluxos difíceis de localizar, testar e manter atomicamente.

**🧭 Mentor:** No código da aula, as chamadas a `Promise.all` recebem expressões que já foram aguardadas (`await` dentro do array), e o próprio `Promise.all` não é aguardado. Isso torna o trecho sequencial e pode esconder a intenção de paralelismo; se essas tarefas forem independentes, crie as promises primeiro e use `await Promise.all([...])`. Também vale revisar o `down` da migration: restaurar `NOT NULL` falhará caso já existam vídeos com `duration = NULL`; antes de rollback, será necessário preencher esses valores ou definir uma estratégia de recuperação.


**Sugeriu uma separação clara entre services, chamando as services de Domain as que não persistem dados e Use Cases (ou Application) as que orquestram o fluxo e persistem dados. 
Os UseCases podem ser CreateMovieUseCase, CreateTvShowUseCase, CreateTvShowEpisodeUseCase e GetStreamingURLUseCase. Eles sao claros e tem responsabilidade única. Idealmente um Use Case não deve chamar outro Use Case, mas pode chamar Domain Services que são usadas para compartilhar regras de negócio entre Use Cases.**

**O motivo pelo qual os Domain Services não devem persistir dados é que nesse caso a transaction começa a ser distribuída entre vários services, o que aumenta a complexidade e o tempo de vida da transação e adiciona latência.**

**As Domain Services podem chamar umas as outras pois não persistem dados.**

**Se o Use Case crescer muito, podemos separar em camadas de Validation, Persistence, Workflow, etc. para manter a responsabilidade única e facilitar a manutenção. E o Use Case vira um orquestrador de fluxo, chamando Domain Services e repositórios para persistir dados.**

--------------------------------------------------

# c6-s6 — Integração com IA: dependências voláteis

Vai usar um serviço externo de IA para gerar resumo, transcrição e classificação etária de vídeos. A integração é instável e muda com frequência, então a aula mostra como isolar o core da aplicação dessas dependências voláteis. Testou o Gemini mas se fosse levar para produção faria teste com vários provedores de IA, incluindo open source, para não ficar preso a um fornecedor. Por isso a Inversão de Dependência e a Segregação de Interfaces são importantes: o core depende de contratos pequenos, e cada provedor implementa apenas os métodos que oferece.

Vai usar 3 serviços do Gemni: resumo, transcrição e classificação etária. Usou o principio de segregação de interfaces para criar 3 contratos. Se quiser trocar por exemplo o resumo para usar a openai, seria só criar um adapter que implementa o contrato de resumo e trocar a implementação no módulo de conteúdo. O core não precisa mudar e a troca de provedor é mais simples.

Fonte: [Transcrição da aula](https://www.techleads.club/c/fundamentos-do-desenvolvimento-de-software-enterprise/sections/426262/lessons/2238350).

Comparação com a etapa anterior  
https://github.com/tech-leads-club/enterprise-apps-classes/compare/c6-s5...c6-s6

Código dessa etapa  
https://github.com/tech-leads-club/enterprise-apps-classes/tree/c6-s6

## O que mudou

- O processamento de vídeo deixou de ser apenas um placeholder de filtro de segurança: `VideoProcessorService` agora gera resumo, transcrição e classificação etária e grava o resultado em `VideoMetadata`.
- `AgeRecommendationService` não é mais responsável por atribuir uma recomendação fixa nessa parte do fluxo; a análise etária passou a vir da integração de IA e inclui idade, explicação e categorias.
- Os use cases de filme e episódio chamam o novo processamento de metadados antes de persistir o conteúdo/vídeo.
- Os testes e2e passaram a mockar as respostas HTTP do Gemini com `nock`, evitando depender da API externa. As limpezas também removem os registros de `VideoMetadata`.
- As fixtures de mídia foram movidas para dentro do módulo de conteúdo; os testes usam a constante `CONTENT_TEST_FIXTURES` em vez de repetir o caminho.
- O teste de streaming deixou de chamar `CreateMovieUseCase` só para obter um vídeo de teste: agora cria os dados diretamente usando uma factory de vídeo.

## O que foi adicionado

- Três contratos pequenos na camada core: `VideoSummaryGenerationAdapter`, `VideoTranscriptGenerationAdapter` e `VideoAgeRecommendationAdapter`. Cada um descreve uma capacidade e tem um token `Symbol` próprio para injeção no NestJS.
- `GeminiTextExtractorClient`, que implementa os três contratos usando `@google/genai`, envia o arquivo de vídeo e solicita respostas estruturadas em JSON.
- Providers no `ContentModule` que conectam cada token à implementação Gemini. O core depende dos contratos; a integração concreta fica na camada HTTP/client.
- A entidade `VideoMetadata`, ligada em relação um-para-um ao vídeo, para armazenar descrição gerada, transcrição, classificação etária, justificativa e categorias; `Video` persiste essa relação com `cascade: true`.
- Configuração tipada `geminiApi` com chave e URL, variáveis de ambiente em `.env.default` e `.env.test`, dependência do SDK Gemini, migration da nova tabela e factory de vídeo para testes.

## Antes e depois: processamento de metadados

**Antes (c6-s5): o service apenas delegava o filtro de segurança**

```typescript
@Injectable()
export class VideoProcessorService {
  constructor(
    private readonly videoProfanityFilterService: VideoProfanityFilterService,
  ) {}

  async processMetadataAndSecurity(video: Video) {
    await this.videoProfanityFilterService.filterProfanity(video);
  }
}
```

**Depois (c6-s6): o core chama contratos e agrega os resultados no vídeo**

```typescript
@Injectable()
export class VideoProcessorService {
  constructor(
    @Inject(VideoSummaryGenerationAdapter)
    private readonly videoSummaryGenerator: VideoSummaryGenerationAdapter,
    @Inject(VideoTranscriptGenerationAdapter)
    private readonly videoTranscriptGenerator: VideoTranscriptGenerationAdapter,
    @Inject(VideoAgeRecommendationAdapter)
    private readonly videoAgeRecommendationAdapter: VideoAgeRecommendationAdapter,
  ) {}

  async processMetadataAndModeration(video: Video) {
    const summary = await this.videoSummaryGenerator.generateSummary(video.url);
    const transcript = await this.videoTranscriptGenerator.generateTranscript(
      video.url,
    );
    const ageRecommendation =
      await this.videoAgeRecommendationAdapter.getAgeRecommendation(video.url);

    video.metadata = new VideoMetadata({
      autoGeneratedDescription: summary,
      transcript,
      ageRating: ageRecommendation?.ageRating,
      ageRatingExplanation: ageRecommendation?.explanation,
      ageRatingCategories: ageRecommendation?.categories,
    });
  }
}
```

## Contratos e implementação externa

Os adapters são separados para que um provedor possa oferecer só uma capacidade, sem ser obrigado a implementar métodos não relacionados:

```typescript
export interface VideoSummaryGenerationAdapter {
  generateSummary(videoUrl: string): Promise<string | undefined>;
}

export const VideoSummaryGenerationAdapter = Symbol(
  'VideoSummaryGenerationAdapter',
);
```

No módulo, o token é associado à implementação concreta:

```typescript
{
  provide: VideoSummaryGenerationAdapter,
  useClass: GeminiTextExtractorClient,
}
```

O cliente Gemini usa o SDK para enviar o vídeo e pedir uma resposta no formato esperado:

```typescript
const result = await ai.models.generateContent({
  model: 'gemini-2.0-flash',
  contents: [
    { inlineData: { mimeType: 'video/mp4', data: base64VideoFile } },
    { text: prompt },
  ],
  config: { responseMimeType: 'application/json', responseSchema },
});
```

## Resumo da transcrição

- **Quando usar inversão de dependência:** a IA e seus provedores mudam com frequência. Definir contratos no core evita que regras e use cases dependam diretamente do SDK Gemini ou de uma API externa instável.
- **Segregação de interfaces:** resumo, transcrição e recomendação etária são capacidades diferentes. Interfaces pequenas permitem trocar ou combinar provedores — por exemplo, um para resumo e outro para classificação — sem obrigar cada integração a implementar tudo.
- **Token de runtime no NestJS:** interfaces TypeScript desaparecem na compilação. Por isso, a aula combina a interface (tipagem durante o desenvolvimento) com um `Symbol` que existe em runtime e pode ser usado como token de injeção.
- **Dados gerados:** os resultados passam a ser persistidos em uma entidade `VideoMetadata` relacionada ao vídeo, em vez de ficarem como valores temporários no processamento.
- **Testes externos isolados:** `nock` simula as respostas do Gemini nos testes e2e. A transcrição observa que o aumento de dependências externas também aumenta a configuração necessária nos testes; fixtures e factories ajudam a tornar essa configuração mais controlável.
- **Testes sem executar a aplicação:** para validar streaming, o teste pode inserir um vídeo construído por factory diretamente no banco. Isso evita chamar um use case de criação quando o cenário só precisa de um registro persistido para testar a leitura.
- **Limite de envio do exemplo:** o cliente lê o vídeo local em Base64 e o envia inline, com limite comentado de 20 MB. Acima disso, a aula indica usar o fluxo de upload da API e enviar uma referência ao arquivo.
- **Próximos passos:** a aula encerra preparando a evolução para produção e para processamento assíncrono em filas.

## Explicação do professor

O objetivo não é criar interfaces para toda dependência. O critério apresentado é volatilidade: quando um fornecedor externo — como um serviço de IA — pode mudar rapidamente, uma porta pequena no core limita o impacto da troca. Já uma abstração em volta de algo estável, sem necessidade concreta de substituição, pode só adicionar código.

O padrão aplicado combina DIP e Interface Segregation: o core define as capacidades de que precisa; o adapter Gemini implementa essas capacidades; e o Nest resolve os tokens por providers. A relação `Video` → `VideoMetadata` mantém os resultados juntos ao vídeo e permite persistir o agregado com cascade.

**🧭 Mentor:** O `GeminiTextExtractorClient` lê o vídeo inteiro sincronamente e o codifica em Base64 — adequado ao exemplo de arquivo pequeno, mas o próprio fluxo tem teto de 20 MB e pode consumir memória proporcional ao tamanho. Para vídeos maiores ou processamento demorado, use upload/armazenamento por referência e processamento assíncrono; também confirme se `GEMINI_API_URL` deveria configurar o SDK, pois a chave é usada pelo client, mas a URL configurada não aparece na chamada mostrada.

----------------------------------------
Pronto para Produção

# c7-s1 — Pronto para Produção: modularização de banco, ORM e migrations

Modularização de Banco de Dados, ORM e Migrations
Nesta aula, iniciamos a transição do projeto para um ambiente de produção real, focando na limpeza de experimentações anteriores e na estruturação sólida da aplicação. Os principais tópicos abordados incluem:

Limpeza de experimentações: Remoção de exemplos e configurações temporárias utilizadas em aulas anteriores para focar no aplicativo real.

Adoção definitiva de uma única estratégia de ORM: Padronização do uso do TypeORM para garantir consistência e estabilidade na camada de persistência de dados.

Modularização do banco de dados: Separação clara entre contextos, permitindo que cada módulo tenha seu próprio esquema de banco de dados, facilitando a escalabilidade e manutenção.

Preparação para produção: Estruturação do projeto com foco em práticas recomendadas para ambientes de produção, incluindo organização de pastas, configuração de ambientes e estratégias de deploy.

Fonte: [Transcrição da aula](https://www.techleads.club/c/fundamentos-do-desenvolvimento-de-software-enterprise/sections/426264/lessons/1596754).

Comparação com a etapa anterior  
https://github.com/tech-leads-club/enterprise-apps-classes/compare/c6-s6...c7-s1

Código dessa etapa  
https://github.com/tech-leads-club/enterprise-apps-classes/tree/c7-s1

## O que mudou

- O projeto deixou de manter exemplos de persistência com vários ORMs: Drizzle e Prisma foram removidos; Content, Billing e Identity passaram a usar TypeORM.
- A configuração genérica de TypeORM deixou de decidir globalmente as opções de conexão, entidades e migrations. Cada módulo de domínio agora fornece sua própria configuração e nome de conexão.
- As configurações antigas e migrations da raiz foram removidas ou movidas para as pastas de persistência dos módulos.
- Billing e Identity migraram para entidades TypeORM e repositórios baseados no `DefaultTypeOrmRepository`; os models de persistência específicos desses módulos foram removidos.
- O contrato público de Billing usado por Identity passou da integração local/provider para um `BillingSubscriptionHttpClient`, de acordo com o isolamento entre módulos já trabalhado nas aulas anteriores.
- `CreateTvShowEpisodeUseCase` passou o nome `content` para `runInTransaction`, pois a aplicação agora mantém várias conexões nomeadas.
- Os testes e2e e factories de Billing/Identity foram atualizados para as novas entidades e repositórios.

## O que foi adicionado

- Uma factory `dataSourceOptionsFactory` por módulo, com suas entidades, migrations, nome e tabela de controle de migrations.
- Um `DataSource` independente por módulo, usado tanto pela aplicação quanto pelo TypeORM CLI; os comandos de geração, execução e drop agora são específicos por módulo.
- As tabelas `content_migrations`, `billing_migrations` e `identity_migrations`, permitindo que cada contexto mantenha seu próprio histórico de migrations.
- Entidades `Plan`, `Subscription` e `User`, migrations iniciais de Billing e Identity e os repositórios TypeORM correspondentes.
- Um comando `db:migrate:all` que executa as migrations de Content, Billing e Identity na sequência.

## Antes e depois: propriedade da configuração de persistência

**Antes (c6-s6): um módulo compartilhado montava uma configuração TypeORM genérica**

```typescript
TypeOrmModule.forRootAsync({
  imports: [ConfigModule.forRoot()],
  inject: [ConfigService],
  useFactory: async (configService) => ({
    type: 'postgres',
    logging: false,
    autoLoadEntities: false,
    synchronize: false,
    migrationsTableName: 'typeorm_migrations',
    ...configService.get('database'),
    ...options,
  }),
  dataSourceFactory: async (options) =>
    addTransactionalDataSource(new DataSource(options)),
});
```

**Depois (c7-s1): o módulo define seu próprio DataSource e seus próprios recursos**
** Cada módulo tem seu datasource nomeado, como o `content` mostrado abaixo. Billing e Identity seguem o mesmo padrão, com suas próprias migrations e tabelas de histórico.**

```typescript
export const dataSourceOptionsFactory = (
  configService: ConfigService,
): PostgresConnectionOptions => ({
  type: 'postgres',
  name: 'content',
  host: configService.get('database.host'),
  port: 5432,
  username: configService.get('database.username'),
  password: configService.get('database.password'),
  database: configService.get('database.database'),
  synchronize: false,
  entities: [join(__dirname, 'entity', '*.entity.{ts,js}')],
  migrations: [join(__dirname, 'migration', '*-migration.{ts,js}')],
  migrationsRun: false,
  migrationsTableName: 'content_migrations',
  logging: false,
});
```

O nome e as listas são específicos do módulo; Billing e Identity seguem o mesmo padrão com `billing`/`identity` e suas próprias migrations e tabelas de histórico.

## Código novo: conexão nomeada para a transação

Como o TypeORM passa a gerenciar conexões independentes, a transação precisa indicar em qual DataSource deve rodar:

```typescript
return runInTransaction(
  async () => {
    await this.contentRepository.saveTvShow(content);
    const savedEpisode = await this.episodeRepository.save(episode);
    await this.contentDistributionService.distributeContent(content.id);
    return savedEpisode;
  },
  { connectionName: 'content' },
);
```

## Resumo da transcrição

- **Preparação para produção:** a aula abre o capítulo removendo experimentos e escolhendo uma estratégia consistente de persistência, em vez de manter TypeORM, Drizzle e Prisma simultaneamente.
- **Modularização do estado:** cada módulo deve ser dono das próprias tabelas, entidades e migrations. Os módulos não devem usar o banco como API uns dos outros; a comunicação ocorre pelas APIs síncronas ou assíncronas definidas entre os módulos.
- **Banco compartilhado não significa estado compartilhado:** os exemplos usam o mesmo banco físico e as mesmas configurações de host/credenciais, mas cada DataSource nomeado carrega somente as entidades e migrations do seu módulo e mantém sua própria tabela de histórico. A separação é de propriedade e configuração; não são três bancos físicos neste passo.
- **Migrations junto ao módulo:** deixar migrations e configuração perto da persistência do módulo torna mais viável mover esse módulo para outro deploy ou banco no futuro, sem obrigar essa separação física agora.
- **Uma fonte de configuração:** a aplicação e o CLI recebem as opções do mesmo `dataSourceOptionsFactory`, reduzindo divergência entre a configuração usada em runtime e a usada para gerar/executar migrations.
- **Transações com múltiplas conexões:** ao usar transações globais via `typeorm-transactional`, é necessário selecionar a conexão correta, neste caso `content`.
- **Consistência de ORM:** Identity e Billing também foram convertidos para TypeORM para usar o mesmo padrão adotado por Content; isso inclui novas entidades e repositórios.
- **Próxima etapa:** a aula seguinte vai padronizar os testes e reduzir a complexidade de setup que cresce quando a aplicação ganha integrações e persistência modularizadas.

## Explicação do professor

A meta não é obrigatoriamente criar um banco físico para cada módulo agora. O primeiro passo é definir limites de propriedade: cada módulo conhece suas tabelas, entidades e migrations e não depende de tabelas internas de outro módulo. Conexões nomeadas e configurações isoladas aplicam esse limite mesmo enquanto os dados ainda ficam no mesmo servidor e banco.

Centralizar a criação das opções em uma factory por módulo também evita que a aplicação e o CLI usem configurações diferentes. O módulo compartilhado de TypeORM fica simples: recebe as opções fornecidas pelo módulo, enquanto cada contexto controla seus próprios recursos de persistência.

**🧭 Mentor:** A alteração troca estratégias e localizações de migrations, além de criar novas tabelas de histórico por módulo. Em um banco já existente, não execute `db:migrate:all` sem antes conferir os registros de migrations antigos, os novos nomes de tabelas de histórico e o conteúdo das migrations iniciais: o processo de produção precisa reconciliar o estado existente para não recriar tabelas nem perder histórico. Apesar do isolamento por DataSource e entidades, todos usam a mesma configuração de banco neste exemplo; isolamento físico e permissões SQL por módulo ficam para uma evolução posterior.

**Enfatizou sobre cada módulo ter seu próprio DataSource, suas próprias entidades e tabela de migrations, e não depender de tabelas internas de outro módulo. Isso permite que cada módulo seja mais independente e facilite a manutenção e evolução da aplicação. Mesmo sendo o mesmo banco físico.**

----------------------------------------------

# c7-s2 — Padronização e Boas Práticas em Testes

Fonte: [Aula](https://www.techleads.club/c/fundamentos-do-desenvolvimento-de-software-enterprise/sections/426264/lessons/2184432).

Comparação com a etapa anterior  
https://github.com/tech-leads-club/enterprise-apps-classes/compare/c7-s1...c7-s2

Código dessa etapa  
https://github.com/tech-leads-club/enterprise-apps-classes/tree/c7-s2

> **Nota:** a transcrição não ficou acessível nesta sessão; o site abriu a página como visitante não autenticado. O resumo abaixo se baseia no diff entre `c7-s1` e `c7-s2`, e não atribui comentários específicos ao professor.

## O que mudou

- O teste e2e de criação de episódio deixou de criar um TV Show pela API antes de testar o upload do episódio. Agora prepara `Content` e `TvShow` diretamente no banco, isolando o cenário da criação do programa.
- Os testes e2e de autenticação deixaram de chamar `UserManagementService` para criar usuários. Eles preparam o usuário no banco com uma factory e testam o fluxo de autenticação e a comunicação com Billing, sem executar também o fluxo de criação de usuário.
- `TvShow` passou a expor `contentId` como coluna UUID explícita, permitindo que os testes de persistência montem diretamente a relação com `Content`.
- O TypeScript deixou de compilar a pasta `database` junto com o projeto, pois as migrations agora vivem dentro das pastas de persistência dos módulos.

## O que foi adicionado

- Factories de teste para `Content`, `TvShow` e `User`, usando Faker e `factory.ts`.
- Configurações do VS Code para depurar a aplicação, o arquivo de teste atual, todos os testes e os testes de autenticação; foi adicionada também configuração do Jest Runner.

## Antes e depois: setup do teste de episódio

**Antes (c7-s1): o teste criava o TV Show por HTTP antes de exercitar o upload do episódio**

```typescript
const { body } = await request(app.getHttpServer())
  .post('/admin/tv-show')
  .attach('thumbnail', `${CONTENT_TEST_FIXTURES}/sample.jpg`)
  .field('title', tvShow.title)
  .field('description', tvShow.description)
  .expect(HttpStatus.CREATED);

await request(app.getHttpServer())
  .post(`/admin/tv-show/${body.id}/upload-episode`)
  .attach('video', `${CONTENT_TEST_FIXTURES}/sample.mp4`);
```

**Depois (c7-s2): o cenário semeia as dependências diretamente e testa o endpoint de episódio**

```typescript
const content = contentFactory.build();
const tvShow = tvShowFactory.build({
  contentId: content.id,
});

await testDbClient(Tables.Content).insert(content);
await testDbClient(Tables.TvShow).insert(tvShow);

await request(app.getHttpServer())
  .post(`/admin/tv-show/${content.id}/upload-episode`)
  .attach('video', `${CONTENT_TEST_FIXTURES}/sample.mp4`);
```

## Código novo: factories reutilizáveis

```typescript
export const contentFactory = Factory.Sync.makeFactory<Partial<Content>>({
  id: faker.string.uuid(),
  title: faker.lorem.sentence(),
  description: faker.lorem.paragraph(),
  type: faker.helpers.arrayElement([ContentType.MOVIE, ContentType.TV_SHOW]),
  ageRecommendation: faker.number.int({ min: 0, max: 18 }),
  createdAt: faker.date.recent(),
  updatedAt: faker.date.recent(),
  deletedAt: null,
});
```

No teste de autenticação, o usuário também passa a ser preparado sem chamar o service de produção:

```typescript
const user = userFactory.build({
  firstName: 'John',
  lastName: 'Doe',
  email: signInInput.email,
});
await testDbClient(Tables.User).insert(user);
```

## Resumo das mudanças de teste

- O diff mostra uma mudança de escopo nos testes e2e: cada cenário prepara somente o estado inicial necessário para exercitar o endpoint sob teste.
- Factories concentram a geração dos campos comuns e permitem sobrescrever os valores que importam no cenário, como `contentId` ou o e-mail usado na autenticação.
- Preparar registros direto no banco evita que um teste de upload de episódio dependa do endpoint de criação de TV Show, e evita que um teste de autenticação dependa do fluxo de gerenciamento de usuários.
- Essa abordagem não substitui testes dos fluxos que foram contornados; criação de TV Show e criação de usuário precisam continuar cobertos em cenários próprios.
- As configurações do VS Code reduzem o atrito para reproduzir falhas localmente, incluindo execução no terminal integrado e carregamento de `.env.test`.

## Explicação do professor

O principal ajuste observável é deixar cada teste mais focado: o teste de episódio começa com um programa já existente, e o de autenticação começa com um usuário já persistido. Isso elimina passos laterais que tornam o teste mais frágil e deixam menos claro qual comportamento falhou.

Factories ajudam a construir esse estado inicial com valores válidos e reutilizáveis, preservando a possibilidade de personalizar dados específicos do cenário. Ainda assim, testes de integração mais amplos continuam importantes para validar os fluxos completos que agora são ignorados por esses casos focados.

**🧭 Mentor:** O `launch.json` fixa `runtimeExecutable` em `${env:HOME}/.nvm/versions/node/v21.7.3/bin/node`, caminho que não é portátil — especialmente no Windows ou para quem usa outra versão do Node. Considere apontar para `node` via PATH ou parametrizar a versão. Além disso, como os testes de autenticação agora inserem o usuário diretamente, preserve um teste separado para `UserManagementService.create` e para o hash de senha; este diff, por si só, não prova que esses comportamentos continuem cobertos.

---------------------------------------------

# c7-s3 — Tratamento de Exceções: padronizando e protegendo a arquitetura

Fonte: [Aula](https://www.techleads.club/c/fundamentos-do-desenvolvimento-de-software-enterprise/sections/426264/lessons/2184433).

Comparação com a etapa anterior  
https://github.com/tech-leads-club/enterprise-apps-classes/compare/c7-s2...c7-s3

Código dessa etapa  
https://github.com/tech-leads-club/enterprise-apps-classes/tree/c7-s3

> **Nota:** a transcrição não ficou acessível nesta sessão; o site entregou conteúdo de visitante não autenticado. O resumo abaixo se baseia no diff entre `c7-s2` e `c7-s3`.

## O que mudou

- Billing e Identity deixaram de usar exceções próprias derivadas de `DomainException` para casos que já correspondem às exceções HTTP do NestJS.
- `SubscriptionService` agora lança `NotFoundException` diretamente quando o plano não existe.
- `AuthService` passou a lançar `UnauthorizedException` diretamente quando as credenciais são inválidas ou a assinatura está inativa.
- `SubscriptionController` deixou de capturar `NotFoundDomainException` para convertê-la em `NotFoundException` e deixou de converter qualquer outro erro em uma resposta genérica 500. As exceções passam a propagar-se ao tratamento padrão do NestJS.
- Foram removidas as classes `DomainException`, `NotFoundDomainException`, `PersistenceException`, `PersistenceInternalException`, `PersistenceClientException` e `UserUnauthorizedException`, que não tinham uso além desses mapeamentos.
- As relações opcionais de `Content` com `Movie` e `TvShow` passaram a ser tipadas explicitamente como `Movie | null` e `TvShow | null`, em vez de propriedades opcionais.

## O que foi adicionado

- Não foram adicionadas novas classes ou camadas de exceção. A mudança simplifica o fluxo usando as exceções HTTP já fornecidas pelo NestJS e seu tratamento global padrão.

## Antes e depois: erro ao criar assinatura

**Antes (c7-s2): o controller conhecia a exceção de domínio e fazia o mapeamento HTTP**

```typescript
try {
  const createdSubscription =
    await this.subscriptionService.createSubscription(
      createSubscriptionRequest,
    );
  return plainToInstance(SubscriptionResponseDto, createdSubscription, {
    excludeExtraneousValues: true,
  });
} catch (error) {
  if (error instanceof NotFoundDomainException) {
    throw new NotFoundException(error.message);
  }
  throw new InternalServerErrorException();
}
```

**Depois (c7-s3): o service usa a exceção HTTP e o controller não a intercepta**

```typescript
async createSubscription(
  createSubscriptionRequest: CreateSubscriptionRequestDto,
): Promise<SubscriptionResponseDto> {
  const createdSubscription =
    await this.subscriptionService.createSubscription(
      createSubscriptionRequest,
    );
  return plainToInstance(
    SubscriptionResponseDto,
    { ...createdSubscription, ...{ plan: createdSubscription.plan } },
    { excludeExtraneousValues: true },
  );
}
```

O caso de plano inexistente agora é expresso no próprio serviço:

```typescript
const plan = await this.planRepository.findOneById(planId);
if (!plan) {
  throw new NotFoundException(`Plan with id ${planId} not found`);
}
```

## Código novo: relações com nulabilidade explícita

```typescript
@OneToOne(() => Movie, (movie) => movie.content, { cascade: true })
movie: Movie | null;

@OneToOne(() => TvShow, (tvShow) => tvShow.content, { cascade: true })
tvShow: TvShow | null;
```

## Resumo das mudanças no código

- O tratamento de ausência de plano usa `NotFoundException`, e a autenticação usa `UnauthorizedException`; assim, o tipo de resposta HTTP fica claro no ponto em que a condição é detectada.
- Remover o `try/catch` evita esconder erros inesperados atrás de uma resposta genérica 500 e aproveita os filtros de exceção padrão do NestJS.
- As exceções compartilhadas removidas não estavam fornecendo comportamento de persistência adicional: eram classes vazias ou wrappers simples usados apenas para traduzir o erro em outra camada.
- `Movie | null` e `TvShow | null` declaram que a relação existe como propriedade, mas pode não haver um registro relacionado. Isso difere de `?`, que também permite a propriedade estar ausente (`undefined`).

## Explicação do professor

O diff segue uma direção simples: não criar uma hierarquia própria só para representar erros que a aplicação já traduz para status HTTP conhecidos. Usar as exceções integradas do NestJS reduz classes e conversões, e deixar o erro propagar permite que o handler do framework produza a resposta apropriada.

Essa escolha acopla a camada de serviço ao NestJS. É adequada quando o serviço participa diretamente de uma aplicação Nest e os erros são parte do contrato HTTP; se uma regra de domínio precisar ser independente de transporte e reutilizada por outros adaptadores, uma exceção de domínio ainda pode fazer sentido, desde que o mapeamento fique numa fronteira central em vez de se repetir nos controllers.

**🧭 Mentor:** Ao remover o `catch`, erros inesperados deixam de ser substituídos por uma resposta 500 vazia definida ali e passam ao filtro global do NestJS. Se a aplicação tiver um filtro global próprio, confirme que ele mantém o formato público e o logging esperado; evite recolocar catches genéricos que descartem o erro original.

--------------------------------------

# c7-s4 — Autenticação e Autorização em Arquiteturas Modulares

Fonte: [Aula](https://www.techleads.club/c/fundamentos-do-desenvolvimento-de-software-enterprise/sections/426264/lessons/2184434).

Comparação com a etapa anterior  
https://github.com/tech-leads-club/enterprise-apps-classes/compare/c7-s3...c7-s4

Código dessa etapa  
https://github.com/tech-leads-club/enterprise-apps-classes/tree/c7-s4

> **Nota:** a transcrição não ficou acessível nesta sessão; o site entregou conteúdo de visitante não autenticado. O resumo abaixo se baseia no diff entre `c7-s3` e `c7-s4`.

## O que mudou

- O `AuthGuard` deixou de pertencer somente ao módulo Identity e foi movido para o módulo compartilhado de autenticação, para que Content e Billing também possam proteger seus endpoints sem depender de Identity.
- O guard deixou de buscar a entidade `User` e anexá-la ao request. Após verificar o JWT, ele coloca `userId` e `userToken` no contexto assíncrono da requisição (`nestjs-cls`).
- O perfil GraphQL de Identity agora lê o `userId` do CLS e busca o usuário por `UserManagementService`; se o registro não existir, retorna `UnauthorizedException`.
- A criação de assinatura em Billing passou a obter o dono pelo contexto autenticado, no lugar do valor provisório `fake-user-id`.
- Os endpoints de criação/consulta de assinatura e de streaming de vídeo passaram a exigir `AuthGuard`.
- `AuthModule` agora centraliza a configuração de JWT e CLS e é importado por Identity, Billing e Content. A configuração JWT saiu do serviço de autenticação de Identity.
- Os testes e2e dos endpoints protegidos agora enviam um header Authorization e mockam a verificação de JWT; testes de streaming receberam o mesmo setup.
- Foi adicionada a dependência `nestjs-cls`.

## O que foi adicionado

- Um `AuthModule` compartilhado com middleware global do `ClsModule` e `JwtModule` global.
- Um contexto por requisição que disponibiliza o usuário autenticado (`userId`) e armazena o token (`userToken`) para uso durante a requisição.
- Proteção JWT nos endpoints de Billing e Content, além da proteção GraphQL já aplicada ao perfil.

## Antes e depois: carregar a identidade do request

**Antes (c7-s3): o guard buscava o usuário e o anexava ao request**

```typescript
const payload = await this.jwtService.verifyAsync(token, {
  secret: jwtConstants.secret,
});
const user = await this.userManagementService.getUserById(payload.sub);
if (!user) {
  throw new UnauthorizedException();
}
request.user = user;
```

**Depois (c7-s4): o guard valida o token e registra os dados no CLS**

```typescript
const payload = await this.jwtService.verifyAsync(token, {
  secret: jwtConstants.secret,
});
this.clsService.set('userId', payload.sub);
this.clsService.set('userToken', token);
```

O consumidor obtém a identidade do contexto e faz a busca de que precisa:

```typescript
const userId = this.clsService.get('userId');
const user = await this.userManagementService.getUserById(userId);
if (!user) {
  throw new UnauthorizedException('User not found');
}
return user;
```

## Código novo: proteger endpoints e usar o usuário autenticado

```typescript
@Post()
@UseGuards(AuthGuard)
async createSubscription(
  @Body() createSubscriptionRequest: CreateSubscriptionRequestDto,
): Promise<SubscriptionResponseDto> {
  // cria a assinatura para o usuário autenticado no contexto
}
```

```typescript
const subscription = new Subscription({
  plan,
  userId: this.clsService.get('userId'),
  status: SubscriptionStatus.Active,
  startDate: new Date(),
  autoRenew: true,
});
```

## Resumo das mudanças no código

- A autenticação foi extraída de Identity para uma dependência compartilhada, eliminando a direção inadequada em que módulos de conteúdo ou cobrança precisariam importar o módulo de usuários.
- O guard agora valida credenciais e estabelece contexto; cada consumidor decide quais dados adicionais precisa buscar. Isso evita consultar Identity em todo endpoint protegido apenas para anexar o usuário inteiro ao request.
- O CLS mantém a identidade disponível ao longo da cadeia assíncrona da requisição, inclusive em services. Embora o guard também armazene `userToken`, o diff não mostra o cliente HTTP de Billing lendo esse valor do CLS; armazenar o token não o propaga automaticamente para chamadas de saída.
- Billing não aceita mais a identidade provisória no caso de criação de assinatura; usa a identidade atribuída pelo guard.
- Os testes mockam `jsonwebtoken.verify` e enviam um bearer token para exercitar os endpoints protegidos sem exigir a criação de JWT real em cada cenário.

## Explicação do professor

O objetivo arquitetural é compartilhar a capacidade de autenticar sem fazer Content e Billing dependerem do módulo Identity. O módulo compartilhado valida o token e publica um contexto mínimo da requisição; os módulos continuam donos de seus dados e usam o identificador do usuário quando precisam associar uma operação.

Essa solução é útil para propagar contexto dentro de uma requisição, mas não elimina a necessidade de definir as fronteiras de autorização. Validar que o token é válido não significa, por si só, que o usuário pode acessar qualquer recurso identificado por um parâmetro da rota.

**🧭 Mentor:** O `AuthModule` moveu `jwtConstants`, mas o segredo continua sendo um placeholder embutido no código; mover um segredo inseguro não o torna seguro. Em produção, leia-o da configuração/secret store e falhe no startup se estiver ausente. Além disso, autenticação entre módulos precisa de propagação explícita do token: o CLS não altera headers HTTP por conta própria, e o diff não demonstra o `BillingSubscriptionHttpClient` usando `userToken`. Por fim, nos endpoints que recebem um `userId` explícito, o guard autentica o chamador, mas cada rota ainda precisa garantir que ele só consulte dados permitidos para aquela identidade ou para seu papel.

------------------------------------------

# c7-s5 — Governança Automatizada: Protegendo a Arquitetura com Regras de Projeto

Governança Automatizada — Protegendo a Arquitetura com Regras de Projeto
Nesta aula, você aprende como garantir que sua arquitetura evolutiva continue saudável à medida que cresce. O foco está em governança técnica automatizada, aplicando validações no próprio repositório para prevenir degradação da arquitetura.

 Tópicos abordados:

Por que a governança automatizada é essencial em arquiteturas evolutivas
É comum que, com o tempo e múltiplos desenvolvedores, o sistema vá se deteriorando. Essa aula mostra como proteger a arquitetura com alertas automáticos.

Padronização por camadas
Você define contratos de dependência entre camadas — por exemplo, impedindo que a camada shared acesso módulos de domínio.

Criação de regras por tipo de pasta (ex: infra, core, app)
Ao rotular os diretórios da aplicação, você consegue aplicar validações estáticas que impedem que cada parte do sistema ultrapasse seus limites.

Exemplos práticos e regras no código
Mostra como configurar restrições para forçar que módulos de domínio não importem coisas da camada de infraestrutura, e como manter a arquitetura clara mesmo com a evolução contínua.

Fonte: [Aula](https://www.techleads.club/c/fundamentos-do-desenvolvimento-de-software-enterprise/sections/426264/lessons/2184436).

Comparação com a etapa anterior  
https://github.com/tech-leads-club/enterprise-apps-classes/compare/c7-s4...c7-s5

Código dessa etapa  
https://github.com/tech-leads-club/enterprise-apps-classes/tree/c7-s5

Referências

folder-structure eslint
https://github.com/Igorkowalski94/eslint-plugin-project-structure/wiki/Plugin-homepage#root

Fitness function-driven development
https://www.thoughtworks.com/en-br/insights/articles/fitness-function-driven-development


## O que mudou

- O ESLint foi atualizado da versão 8 para a 9, com migração da configuração antiga `.eslintrc.js` para o formato flat em `eslint.config.mjs`.
- Foi adicionado `eslint-plugin-project-structure` e um `.projectStructurerc.json` que define e valida a estrutura de pastas e nomes para `src`, módulos de domínio, `shared`, testes, controllers, DTOs, persistência e outros tipos de arquivo.
- As regras de importação passaram a impedir dependências entre módulos de domínio e o uso direto de `ConfigModule`/`ConfigService` do Nest fora da implementação de configuração compartilhada.
- O lint foi separado em `lint:check` (verificação sem alterações) e `lint:fix` (correções automáticas). Um hook pre-commit do Husky executa `yarn lint:check`.
- A aplicação e os testes foram ajustados às regras de nomes e organização recém-adotadas: exemplos incluem `test/setup.ts` → `test/test.setup.ts`, `PersistenceModule` → `ContentPersistenceModule`, `admin-tv-show-controller.ts` → `admin-tv-show.controller.ts`, DTOs com o sufixo `-request.dto.ts` e factories de teste no diretório padronizado.

## O que foi adicionado

- Uma especificação executável da árvore de diretórios, em vez de depender de convenções informais ou de revisão manual.
- Restrições estáticas de dependência entre módulos, aplicadas pelo ESLint aos imports.
- Uma barreira no fluxo de commit para impedir que alterações que violem as regras sejam registradas sem correção.

## Código novo: regras de estrutura

O arquivo `.projectStructurerc.json` descreve a forma esperada para os módulos e delega cada diretório a regras reutilizáveis:

```json
{
  "structure": [
    { "name": "src", "ruleId": "src_folder" },
    { "name": "test", "ruleId": "global_test_folder" }
  ],
  "rules": {
    "module_folder": {
      "name": "module",
      "children": [
        { "name": "billing", "ruleId": "domain_module_folder" },
        { "name": "content", "ruleId": "domain_module_folder" },
        { "name": "identity", "ruleId": "domain_module_folder" },
        { "name": "shared", "ruleId": "shared_module_folder" }
      ]
    }
  }
}
```

Uma regra de módulo de domínio exige as áreas de responsabilidade conhecidas:

```json
{
  "name": "{kebab-case}",
  "children": [
    { "name": "{folder-name}.module.ts" },
    { "name": "__test__", "ruleId": "test_folder" },
    { "name": "core", "ruleId": "core_folder" },
    { "name": "http", "ruleId": "http_folder" },
    { "name": "persistence", "ruleId": "persistence_folder" }
  ]
}
```

## Código novo: limitar dependências entre módulos

O ESLint declara zonas de importação proibidas; por exemplo, o código de Content não pode importar do módulo Identity:

```javascript
'import/no-restricted-paths': [
  'error',
  {
    zones: [
      {
        target: './src/module/content*',
        from: './src/module/identity',
      },
    ],
  },
],
```

Também é proibido usar diretamente certos exports do pacote Nest:

```javascript
'no-restricted-imports': [
  'error',
  {
    paths: [
      {
        name: '@nestjs/config',
        importNames: ['ConfigModule', 'ConfigService'],
        message:
          'Please use classes from @src/shared/module/config instead',
      },
    ],
  },
],
```

## Código novo: validação no pre-commit

```sh
# .husky/pre-commit
yarn lint:check
```

```json
{
  "scripts": {
    "lint:fix": "eslint \"{src,apps,libs,test}/**/*.ts\" --fix",
    "lint:check": "eslint \"{src,apps,libs,test}/**/*.ts\"",
    "prepare": "husky"
  }
}
```

## Resumo das mudanças no código

- A configuração de estrutura é hierárquica: regras nomeadas são reutilizadas para áreas como `core`, `http`, `persistence` e testes. O layout de módulos de domínio é intencionalmente mais estrito; `shared` pode ter necessidades diferentes e recebe regras próprias.
- O lint transforma a estrutura e as fronteiras de importação em contratos verificáveis. A regra de `no-restricted-paths` aplica as fronteiras entre módulos; a regra `no-restricted-imports` encaminha o uso de configuração para a abstração compartilhada.
- Executar `lint:check` no hook torna a verificação parte do fluxo cotidiano de contribuição, enquanto `lint:fix` é a opção explícita para aplicar correções automáticas.
- Ao ligar as regras ao projeto existente, o lint apontou inconsistências que já estavam presentes. A aula usa os resultados para normalizar nomes, mover arquivos e corrigir imports, e não apenas para adicionar configuração.

## Explicação do professor

A aula parte do problema de que uma arquitetura pode se degradar com o tempo: desenvolvedores novos ou mudanças rápidas podem introduzir pastas inconsistentes e dependências entre módulos que deveriam permanecer isolados. Governança automatizada converte decisões de arquitetura em feedback imediato, aplicando a regra em cada alteração em vez de depender apenas de alguém perceber o problema durante uma revisão.

O passo inicial exige algum trabalho: definir a árvore que faz sentido para o projeto e corrigir violações que o lint revelar. Depois, o custo de manter o padrão diminui, e a ferramenta dá um sinal claro quando uma mudança tenta ultrapassar os limites definidos. As regras devem refletir a arquitetura real — por isso `shared` pode ter uma estrutura menos rígida do que os módulos de domínio, em vez de impor um molde idêntico a todos.

### Descrição da aula no curso

Nesta aula, você aprende como garantir que sua arquitetura evolutiva continue saudável à medida que cresce. O foco está em governança técnica automatizada, aplicando validações no próprio repositório para prevenir degradação da arquitetura.

Os tópicos listados na página incluem a importância da governança automatizada, contratos de dependência entre camadas, regras por tipo de pasta (`infra`, `core`, `app`) e restrições para impedir imports que atravessem os limites arquiteturais.

**🧭 Mentor:** O pre-commit oferece feedback local, mas não é uma garantia contra todo caminho de integração: hooks podem ser ignorados ou não executados em alguns ambientes. Mantenha `lint:check` também no CI para que a mesma regra seja aplicada em PRs. E, ao criar ou alterar zonas de imports, teste um exemplo permitido e outro proibido: uma regra de fronteira só protege a arquitetura se os caminhos configurados corresponderem à árvore real do repositório.

------------------------------------
# c7-s6 — Logging Estruturado com Winston

Logging Estruturado com Winston
Nesta aula, você aprende a criar um módulo de log totalmente desacoplado e estruturado, utilizando Winston — uma das bibliotecas mais consolidadas para logging em JavaScript. A ideia é substituir o logger padrão do NestJS por uma solução mais poderosa, flexível e adaptada a ambientes reais de produção.

Tópicos abordados:

Por que não usar o logger padrão do NestJS?
A aula discute as limitações do logger nativo e apresenta os benefícios de usar uma biblioteca como Winston, que suporta logs estruturados em JSON, rotação de arquivos, múltiplos transportes (stdout, arquivos, serviços externos) e melhor integração com sistemas de observabilidade.

Criação do módulo de logger desacoplado (AppLogger)
O logger é injetado em todos os lugares da aplicação sem depender diretamente de arquivos de configuração global. Isso permite que o código continue modular e testável.

Separação por ambiente e controle de níveis de log
A configuração de log muda dinamicamente dependendo do ambiente (dev, staging, production), garantindo clareza no desenvolvimento e performance em produção.

Como lidar com logs internos e externos (Ex: req/res, jobs, erros)
O logger é configurado para capturar tudo — de requisições HTTP até logs manuais do domínio e da infraestrutura.

Integração futura com OpenTelemetry, Sentry ou serviços externos
A estrutura criada prepara o terreno para adicionar rastreamento distribuído e monitoramento no futuro.

Fonte: [Aula](https://www.techleads.club/c/fundamentos-do-desenvolvimento-de-software-enterprise/sections/426264/lessons/2184437).

Comparação com a etapa anterior  
https://github.com/tech-leads-club/enterprise-apps-classes/compare/c7-s5...c7-s6

Código dessa etapa  
https://github.com/tech-leads-club/enterprise-apps-classes/tree/c7-s6

> **Escopo:** aula específica de NestJS e JavaScript/TypeScript. Os exemplos e a implementação da aula usam Winston e APIs de logging do NestJS; os trechos em C# ao final são analogias ilustrativas para .NET, não conteúdo da aula nem código deste repositório.

### Descrição da aula no curso

Nesta aula, você aprende a criar um módulo de log totalmente desacoplado e estruturado, utilizando Winston — uma das bibliotecas mais consolidadas para logging em JavaScript. A ideia é substituir o logger padrão do NestJS por uma solução mais poderosa, flexível e adaptada a ambientes reais de produção.

Tópicos abordados:

Por que não usar o logger padrão do NestJS?
A aula discute as limitações do logger nativo e apresenta os benefícios de usar uma biblioteca como Winston, que suporta logs estruturados em JSON, rotação de arquivos, múltiplos transportes (stdout, arquivos, serviços externos) e melhor integração com sistemas de observabilidade.

Criação do módulo de logger desacoplado (AppLogger)
O logger é injetado em todos os lugares da aplicação sem depender diretamente de arquivos de configuração global. Isso permite que o código continue modular e testável.

Separação por ambiente e controle de níveis de log
A configuração de log muda dinamicamente dependendo do ambiente (dev, staging, production), garantindo clareza no desenvolvimento e performance em produção.

Como lidar com logs internos e externos (Ex: req/res, jobs, erros)
O logger é configurado para capturar tudo — de requisições HTTP até logs manuais do domínio e da infraestrutura.

Integração futura com OpenTelemetry, Sentry ou serviços externos  
A estrutura criada prepara o terreno para adicionar rastreamento distribuído e monitoramento no futuro.

## O que mudou em c7-s6

- Foi criado um módulo compartilhado de logging com `AppLogger`, que implementa a interface `LoggerService` do NestJS e pode ser injetado via DI.
- A implementação interna usa Winston; uma factory cria a instância/configuração, mantendo a API de logging da aplicação separada da biblioteca concreta.
- O bootstrap do Nest passa a bufferizar logs e substituir o logger padrão via `app.useLogger(...)`.
- A configuração escolhe nível `silent` em testes e `info` nos demais ambientes. Em `development`, o console usa formato amigável do Nest com timestamp; fora dele, grava JSON com timestamp e duração (`ms`). O transporte configurado neste diff é o console.
- O `CreateTvShowEpisodeUseCase` injeta `AppLogger` e registra mensagem e contexto estruturado depois de salvar o episódio e distribuir o conteúdo, ainda dentro do fluxo transacional.
- Foram adicionadas as dependências `winston` e `nest-winston`.
- O script `prepare` que havia sido incluído no `package.json` de c7-s5 para inicializar Husky foi removido nesta etapa.

## Código novo: registrar um evento estruturado

No use case, o logger pode receber contexto adicional como objeto:

```typescript
this.logger.log(
  `Episode ${savedEpisode.title} with id ${savedEpisode.id} created`,
  {
    content,
    savedEpisode,
  },
);
```

O `AppLogger` delega ao Winston, adicionando os campos de origem:

```typescript
log(message: string, context: ContextType = {}) {
  this.logger.info(message, {
    ...context,
    ...this.getDefaultFields(context.exception),
  });
}
```

## Integração específica de NestJS/JavaScript

O ponto de integração com o framework é `LoggerService`: o `AppLogger` implementa essa interface e o bootstrap instala um logger compatível com Nest:

```typescript
const logger = LoggerFactory('application-main');
const app = await NestFactory.create(AppModule, {
  bufferLogs: true,
});
app.useLogger(logger);
```

A factory configura Winston por ambiente e, neste branch, usa somente o transporte de console:

```typescript
return createLogger({
  level: env === 'test' ? 'silent' : 'info',
  defaultMeta: { environment: env },
  transports: [
    new transports.Console({
      format: env === 'development' ? consoleFormat : serverFormat,
    }),
  ],
});
```

Esse uso de `NestFactory`, `LoggerService`, `nest-winston` e Winston é próprio do ecossistema Nest/Node. Em ASP.NET Core/.NET, o equivalente conceitual usa `Microsoft.Extensions.Logging.ILogger<T>` e providers; não se reutilizam as APIs nem o bootstrap mostrados acima.

## Exemplos análogos em C#/.NET — não fazem parte da aula

**Logging estruturado com a API do .NET:** injete `ILogger<T>` no serviço e use placeholders nomeados para preservar propriedades consultáveis, em vez de interpolar todos os valores numa string:

```csharp
public sealed class CreateEpisodeHandler
{
    private readonly ILogger<CreateEpisodeHandler> _logger;

    public CreateEpisodeHandler(ILogger<CreateEpisodeHandler> logger)
    {
        _logger = logger;
    }

    public void LogCreated(Episode episode)
    {
        _logger.LogInformation(
            "Episode {EpisodeTitle} with id {EpisodeId} created",
            episode.Title,
            episode.Id);
    }
}
```

`ILogger<T>` é a abstração do .NET, assim como `LoggerService` é a interface do Nest usada pela aula. O provider e o formato são configurados pelo host; por exemplo, para habilitar o provider de console padrão em um projeto ASP.NET Core:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Logging.ClearProviders();
builder.Logging.AddConsole();
```

**Alternativa de biblioteca:** Serilog é uma opção comum quando se quer uma biblioteca dedicada a logging estruturado, sinks e enriquecimento. Exemplo ilustrativo para ASP.NET Core com `Serilog.AspNetCore`, `Serilog.Settings.Configuration` e um sink de console instalados:

```csharp
builder.Host.UseSerilog((context, services, loggerConfiguration) =>
    loggerConfiguration
        .ReadFrom.Configuration(context.Configuration)
        .Enrich.FromLogContext()
        .WriteTo.Console());
```

## Resumo das mudanças no código

- `AppLogger` reduz o acoplamento de cada serviço à API concreta do Winston: o código de aplicação usa a abstração do Nest por injeção de dependência.
- A factory separa a construção/configuração do logger de sua utilização, e a aplicação a registra no bootstrap do Nest.
- Contexto estruturado pode ser consultado como campos — por exemplo `savedEpisode` — em vez de aparecer apenas embutido na mensagem.
- O formato é diferente para desenvolvimento e execução fora desse ambiente; testes silenciam o logger para evitar ruído.
- O exemplo do episódio é logging manual de uma operação de domínio. Embora a descrição da página cite logs de requisições, jobs, rotação de arquivos e integração futura com observabilidade, o código deste branch não configura middleware/interceptor para request/response, rotação, transporte remoto ou OpenTelemetry/Sentry. Winston permite extensões, mas elas não foram implementadas aqui.

## Explicação do professor

Na transcrição, o professor ressalta que esta é uma aula bem específica de Nest e bibliotecas JavaScript. O objetivo é ter um módulo de logging próprio em vez de espalhar dependências do Winston ou do logger padrão pela aplicação. O `AppLogger` implementa o contrato do Nest, enquanto uma factory decide como o Winston será configurado. Assim, serviços como o use case de criação de episódio recebem o logger por DI e podem registrar mensagem e dados de contexto.

A aula também mostra formatos diferentes: logs legíveis para desenvolvimento e JSON no servidor, além de silenciar logs durante testes. Um cuidado prático destacado é o custo de observabilidade: enviar objetos grandes ou dados desnecessários pode aumentar bastante o volume ingerido e a cobrança. Se houver logging de exceções, preserve informação útil para diagnóstico sem registrar segredos, tokens ou dados pessoais.

**🧭 Mentor:** A extração automática de classe e método depende de índices e formato fixo de `Error.stack`, que podem variar entre versões de Node, transpilação e minificação. Se essa origem for requisito operacional, prefira contexto explícito ou teste a extração nos ambientes de execução reais. E a remoção de `"prepare": "husky"` em c7-s6 pode mudar a instalação automática dos hooks de pre-commit que c7-s5 havia introduzido.

---------------------------------------------
# c8-s1 — Arquitetura Assíncrona: Introduzindo Filas e se Protegendo de Vendor Lock-in

Arquitetura Assíncrona — Introduzindo Filas e se Protegendo de Vendor Lock-in
Nesta aula, você aprende como evoluir sua arquitetura modular para suportar operações assíncronas com filas, preparando a base para escalabilidade, resiliência e desacoplamento. O foco está em introduzir filas sem acoplamento direto à tecnologia de mensageria, garantindo que o domínio continue limpo e que a substituição da fila no futuro não implique grandes refatorações.

Tópicos abordados:

Quando e por que adotar filas
A motivação técnica para sair do modelo síncrono e mover fluxos pesados ou lentos — como processamento de vídeo — para workers assíncronos.

Design de interfaces para envio de eventos e consumo de jobs
A arquitetura cria contratos para envio de mensagens e execução de handlers sem acoplamento ao BullMQ ou qualquer broker específico.

Separação entre orquestradores e consumidores
O código define claramente quem é responsável por enviar mensagens (command side) e quem processa (handler side), reforçando boas práticas do estilo event-driven.

Estrategicamente ignorando abstrações desnecessárias
A aula mostra como aplicar o mínimo necessário de abstração para desacoplar a tecnologia, sem criar overengineering.

Uso de workers especializados
Cada tipo de tarefa (como processar vídeo, distribuir conteúdo, atualizar metadados) passa a ter um worker próprio, isolando responsabilidades.

Preparação para troca futura da tecnologia de fila
A estrutura permite substituir BullMQ, Redis, Kafka, SQS etc., com mudanças mínimas — graças ao encapsulamento dos adapters.

[Aula] SQS vs Filas no Redis (BullMQ, Sidekiq, Celery)
https://www.techleads.club/c/aulas-semanais/aula-sqs-vs-filas-no-redis-bullmq-sidekiq-celery

Event-Driven Architecture
https://martinfowler.com/articles/201701-event-driven.html

Fonte: [Aula](https://www.techleads.club/c/fundamentos-do-desenvolvimento-de-software-enterprise/sections/384842/lessons/1432496).

Comparação com a etapa anterior  
https://github.com/tech-leads-club/enterprise-apps-classes/compare/c7-s6...c8-s1

Código dessa etapa  
https://github.com/tech-leads-club/enterprise-apps-classes/tree/c8-s1

## O que mudou

- O processamento de vídeo, que antes chamava diretamente os adaptadores de IA para gerar resumo, transcrição e classificação etária, agora é disparado como três jobs independentes.
- Foi introduzido BullMQ com Redis: a aplicação registra filas para `video-summary`, `video-transcript` e `video-age-recommendation`, e produtores publicam nelas jobs identificados por `videoId` e URL.
- Cada fila tem seu próprio `WorkerHost`/consumer, que busca o vídeo pelo ID e invoca o use case de sua tarefa.
- As operações de resumo, transcrição e classificação etária agora são use cases separados; cada resultado é persistido como metadado parcial do vídeo. A classificação etária também atualiza a classificação agregada do conteúdo.
- O processamento assíncrono é solicitado após o conteúdo/vídeo ser salvo. A criação já não espera a conclusão das chamadas potencialmente demoradas aos serviços de IA, embora ainda aguarde a publicação dos jobs no Redis.
- A configuração das filas define três tentativas, backoff exponencial começando em 1 segundo, remoção de jobs concluídos e retenção dos que falharam.
- Redis foi acrescentado ao `docker-compose.yml` e as variáveis `REDIS_HOST`/`REDIS_PORT` entraram nas configurações de ambiente.
- Os testes e2e anteriores de criação/streaming foram removidos; foram adicionados testes de integração focados nos use cases de resumo, transcrição e classificação etária.
- As entidades e migrations de Content foram ajustadas para permitir metadados gerados em etapas separadas e associar vídeos a conteúdo de filme ou série/episódio.

## O que foi adicionado

- `VideoProcessingJobProducer`: publica jobs nas três filas e registra os IDs retornados pelo BullMQ.
- Três consumers (`VideoSummaryConsumer`, `VideoTranscriptionConsumer` e `VideoAgeRecommendationConsumer`) para processar os jobs, registrar falhas e fechar os workers no encerramento da aplicação.
- Use cases `GenerateSummaryForVideoUseCase`, `TranscribeVideoUseCase` e `SetAgeRecommendationUseCase`, mantendo as chamadas aos serviços externos atrás dos adapters já usados pelo domínio.
- `ContentAgeRecommendationService`, que mantém para o conteúdo a maior classificação etária entre os vídeos associados.
- Campos de metadados agora nullable para que resumo, transcrição e classificação possam chegar em momentos diferentes; `VideoMetadata` também recebe `@VersionColumn`.

## Antes e depois: processamento síncrono versus publicação de jobs

**Antes (c7-s6):** `VideoProcessorService` chamava os adapters e esperava pelos resultados antes de devolver os metadados:

```typescript
const summary = await this.videoSummaryGenerator.generateSummary(video.url);
const transcript =
  await this.videoTranscriptGenerator.generateTranscript(video.url);
const ageRecommendation =
  await this.videoAgeRecommendationAdapter.getAgeRecommendation(video.url);
```

**Depois (c8-s1):** o serviço solicita três trabalhos independentes:

```typescript
async processMetadataAndModeration(video: Video) {
  return Promise.all([
    this.videoProcessingJobProducer.processRecommendation(video),
    this.videoProcessingJobProducer.processTranscript(video),
    this.videoProcessingJobProducer.processSummary(video),
  ]);
}
```

O produtor publica dados mínimos para que o worker carregue a entidade atualizada quando executar:

```typescript
private createVideoProcessingJob(video: Video) {
  return {
    videoId: video.id,
    url: video.url,
  };
}

const job = await this.videoTranscriptQueue.add(
  'process',
  this.createVideoProcessingJob(video),
);
return job.id;
```

## O que a transcrição enfatiza

- Processamento de vídeo e chamadas de IA podem demorar; manter tudo dentro do caminho síncrono de criação tende a aumentar latência e tornar a experiência frágil.
- Filas permitem que produtor e consumidor avancem em tempos diferentes e tornam explícitas responsabilidades de enfileirar e processar. A aula demonstra a divisão entre serviços por tarefa, produtores e consumers.
- A comunicação assíncrona é útil quando etapas podem falhar ou terminar em horários diferentes. Em um exemplo discutido na aula, vários jobs que atualizam os metadados de um vídeo podem concorrer; é preciso pensar em consistência e concorrência, não apenas adicionar uma fila.
- O objetivo de evitar vendor lock-in é separar a aplicação das decisões de transporte e processamento. O código dá um passo de organização ao concentrar publicação e consumo em classes próprias, mas ainda usa BullMQ diretamente nesses componentes.

## Configuração da fila no NestJS/BullMQ

O módulo do domínio configura Redis e opções de retry:

```typescript
BullModule.forRootAsync({
  imports: [ConfigModule.forRoot()],
  useFactory: async (configService: ConfigService) => ({
    connection: {
      host: configService.get('redis.host'),
      port: configService.get('redis.port'),
    },
    defaultJobOptions: {
      attempts: 3,
      backoff: {
        type: 'exponential',
        delay: 1000,
      },
      removeOnComplete: true,
      removeOnFail: false,
    },
  }),
  inject: [ConfigService],
});
```

Um consumer busca os dados persistidos e delega o trabalho ao use case:

```typescript
@Processor(QUEUES.VIDEO_TRANSCRIPT)
export class VideoTranscriptionConsumer extends WorkerHost {
  async process(job: Job<{ videoId: string; url: string }, void>) {
    const video = await this.videoRepository.findOneById(job.data.videoId, [
      'metadata',
    ]);
    if (!video) {
      throw new VideoNotFoundException(
        `Video with ID ${job.data.videoId} not found`,
      );
    }

    await this.transcribeVideoUseCase.execute(video);
  }
}
```

## Resumo das mudanças no código

- A requisição que cria um vídeo não precisa aguardar as operações de IA; o serviço produtor espera apenas o enqueue dos jobs. O processamento posterior pode ser escalado ou retentado separadamente.
- As três tarefas são independentes, têm filas e consumers próprios e atualizam diferentes campos dos metadados.
- Os workers registram falhas e, na configuração atual, o BullMQ tenta novamente até três vezes com backoff exponencial. Jobs concluídos são removidos; os que falham permanecem para inspeção.
- A regra de classificação agregada fica isolada em `ContentAgeRecommendationService`, que mantém o maior rating conhecido para o filme/série.
- **Limite da implementação:** embora o produtor e os consumers organizem o fluxo, eles injetam `Queue`/`@Processor` do BullMQ diretamente, e o `ContentModule` registra produtores e workers. Ainda não há uma porta genérica de domínio nem um processo de worker separado; trocar o broker exige alterações nessa camada de integração.

## Explicação do professor

A aula começa com a observação de que processar vídeos e gerar metadados por IA pode levar tempo, então manter essas operações no caminho da requisição não escala bem. A mudança coloca a comunicação assíncrona entre a criação do vídeo e as tarefas de resumo, transcrição e classificação etária. O produtor envia jobs; os consumidores executam cada responsabilidade e salvam os resultados quando terminam.

O padrão também introduz novos problemas: jobs podem falhar e ser repetidos; várias tarefas podem gravar metadados do mesmo vídeo concorrentemente; e a escolha de uma tecnologia específica de filas pode se espalhar pelo código. A intenção de reduzir vendor lock-in depende de preservar fronteiras claras entre regras de negócio, produtores/consumidores e o adapter da tecnologia.

**🧭 Mentor:** O vídeo e os dados são persistidos antes do enqueue; se o Redis estiver indisponível, a gravação no banco pode ter sido concluída embora a operação retorne erro ao cliente. Para garantir que nenhum evento de processamento se perca nessa janela, uma evolução comum é transactional outbox e publicação idempotente. Além disso, como os três workers podem atualizar `VideoMetadata` ao mesmo tempo, teste escritas concorrentes e defina uma estratégia de merge/retry: `@VersionColumn` sozinho não demonstra que o fluxo atual trata conflitos. Para escalar workers independentemente do servidor HTTP, o próximo passo é separar seus entrypoints/processos; nesta etapa ainda são providers do `ContentModule`.

-------------------------

# c8-s2 — Equilibrando Coesão e Granularidade com Módulos de Subdomínio

Equilibrando Coesão e Granularidade com Módulos de Sub Dominío
Nesta aula, você aprende como identificar o momento certo para dividir um módulo, baseado não em teorias, mas sim em coesão real do código e nos fluxos que naturalmente se formam à medida que a aplicação cresce.

Tópicos abordados:

Como identificar sinais de baixa coesão em módulos
Ao invés de criar módulos antecipadamente por adivinhação, o curso mostra como observar a evolução do código para saber quando a separação faz sentido.

Separação por responsabilidade e uso real
O módulo content, que inicialmente tratava tanto de criação de conteúdo quanto de streaming e processamento, começa a ser dividido com base em seus fluxos distintos: administração de conteúdo, processamento de vídeo, e entrega de streaming.

Análise de fluxos reais de código
Você aprende a olhar os caminhos reais das chamadas e dependências — como createTVShow, processVideoMetadata, e getStreamingURL — para visualizar quais responsabilidades estão misturadas e onde os cortes naturais surgem.

Criação de novos módulos desacoplados
Com base na análise anterior, são criados novos módulos como streaming, video-processing e content-core, organizando melhor os limites de contexto e permitindo evolução independente.

Impactos positivos na manutenibilidade e testes
A refatoração não apenas melhora a organização, mas também facilita o entendimento, a testabilidade e a evolução isolada de cada parte do sistema.

Referências
DVC 17 - Equilibrando Complexidade em Software | Alberto Souza (Dev Eficiente)
https://youtu.be/2F9ellNPK60?si=SrGcZkshyoCdWClS

Balancing Coupling in Software Design: Universal Design Principles for Architecting Modular Software Systems (Addison-Wesley Signature Series (Vernon))
https://www.amazon.com/Balancing-Coupling-Software-Design-Addison-wesley/dp/0137353480


**Módulo do curso:** Escalando Arquiteturas Modulares.

Fonte: [aula](https://www.techleads.club/c/fundamentos-do-desenvolvimento-de-software-enterprise/sections/579691/lessons/2184439).  
Comparação: [c8-s1...c8-s2](https://github.com/tech-leads-club/enterprise-apps-classes/compare/c8-s1...c8-s2).  
Código: [c8-s2](https://github.com/tech-leads-club/enterprise-apps-classes/tree/c8-s2).

## Lição central

Separar por camadas técnicas não garante que um módulo seja coeso. Quando fluxos de negócio diferentes já aparecem no código, podemos agrupá-los em **submódulos**, preservando apenas o compartilhamento que faz sentido para o domínio. A separação traz custo de coordenação e infraestrutura: não é uma divisão para antecipar por convenção.

No exemplo, `Content` mistura administração, processamento de vídeo e consulta para streaming. Esses fluxos passam a ter fronteiras próprias, ainda dentro do mesmo domínio:

```text
ContentModule
├── admin            criação e administração de conteúdo
├── catalog          consulta e streaming
├── video-processor  processamento assíncrono e integração com IA
└── shared           persistência, entidades e filas compartilhadas
```

`shared` é infraestrutura compartilhada pelos submódulos de Content, distinta da infraestrutura geral compartilhada entre domínios, como logging e configuração. As pastas não são microserviços nem significam deploys separados.

## O que mudou em relação a c8-s1

- `ContentModule` deixa de reunir diretamente todos os controllers, use cases, repositórios e workers; ele passa a compor `ContentAdminModule`, `ContentCatalogModule` e `ContentVideoProcessorModule`.
- `admin` concentra criação de filmes, séries e episódios, regras de administração, seus controllers e o produtor dos três jobs de processamento.
- `catalog` concentra o controller do player e `GetStreamingURLUseCase`, que consulta o vídeo para obter sua URL.
- `video-processor` reúne os três consumers, os use cases de metadados, os contratos dos adapters de IA e o client Gemini.
- `ContentSharedModule` registra as filas e disponibiliza a persistência compartilhada. As entidades TypeORM, migrations, constantes das filas e `VideoRepository` foram movidos para `content/shared`; os repositórios que constroem modelos específicos permanecem no submódulo apropriado.
- A atualização da classificação etária do conteúdo passa a ser **solicitada por um quarto job**, `content-age-recommendation`, em vez de o processamento chamar diretamente o repositório e o serviço de administração.
- Testes foram movidos para os respectivos submódulos. O teste de streaming monta `ContentCatalogModule` e insere um vídeo usando factory, sem executar o caso de uso de criação de filme.
- Os scripts de migration do Content apontam para `content/shared/persistence`; as migrations existentes foram movidas, sem novas migrations nesse diff. `.projectStructurerc.json` passa a reconhecer pastas de subdomínio.
- `AppModule` volta a importar `BillingModule`. Serviços e repositório não utilizados foram removidos.

## Antes e depois: composição dos módulos

Em c8-s1, o `ContentModule` registrava diretamente os componentes de administração, streaming, processamento e filas. Em c8-s2, a composição fica explícita:

```typescript
@Module({
  imports: [
    ContentAdminModule,
    ContentVideoProcessorModule,
    ContentCatalogModule,
  ],
})
export class ContentModule {}
```

**Por quê?** Agora é possível localizar responsabilidades pelo fluxo de negócio antes de olhar suas camadas técnicas. As camadas continuam úteis dentro de cada submódulo; a mudança é que elas deixam de ser a única forma de organizar o código.

## Antes e depois: classificação etária

**Antes:** o use case de processamento buscava o conteúdo, salvava os metadados e atualizava diretamente a classificação do filme ou da série.

**Depois:** `video-processor` salva os metadados e solicita um job para que `admin` atualize o conteúdo:

```typescript
await this.videoMetadataRepository.save(metadata);
await this.contentAgeRecommendationQueueProducer
  .processContentAgeRecommendation(metadata);
```

O payload do produtor contém `videoId` e `ageRecommendation`. O consumer de administração foi escrito para chamar `SetAgeRecommendationForContentUseCase`, que busca o conteúdo pelo vídeo e aplica a regra de manter a maior classificação conhecida.

```text
admin → 3 jobs de vídeo → video-processor
video-processor → job de classificação do conteúdo → admin
```

**Importante:** esse segundo fluxo é a intenção expressa pelo código, mas não está completo na branch: o consumer de `content-age-recommendation` não aparece nos `providers` de `ContentAdminModule` nem em outro módulo. Assim, a aplicação mostrada não registra esse worker e não deve ser apresentada como atualizando automaticamente o conteúdo. O teste do processamento verifica apenas os metadados, não a entrega do job até o conteúdo.

## Ideias da transcrição — em paráfrase

- **00:15–05:20 — Quando dividir:** observe os caminhos reais das chamadas e se eles ainda formam uma responsabilidade coesa. Dividir cedo demais aumenta a granularidade e o custo de compartilhamento.
- **03:28–04:17 e 11:04–13:47 — O que compartilhar:** submódulos do mesmo domínio podem compartilhar entidades de persistência e repositórios técnicos. Modelos e regras específicas de um contexto devem permanecer próximos desse contexto; às vezes duplicar uma representação simples é melhor que compartilhar uma abstração acoplada.
- **22:00–27:05 — Camadas e coesão:** separar entrada, domínio e infraestrutura ajuda, mas não revela necessariamente quais fluxos mudam juntos. Agrupar por responsabilidade pode reduzir o alcance das mudanças sem abandonar os princípios de separação.
- **27:29–31:18 — Acoplamento:** considere força da dependência, distância entre as partes e frequência de mudança. Compartilhar infraestrutura dentro do mesmo domínio é um trade-off diferente de compartilhar dados entre domínios distantes.
- **31:19–36:12 — Mensagem versus evento:** mover a atualização para uma fila reduz a chamada direta e o acoplamento temporal, mas não elimina o contrato. Aqui o produtor solicita uma ação específica; um evento descreveria algo que aconteceu e permitiria que interessados reagissem sem o produtor conhecer cada consequência.
- **37:30–42:47 — Testes:** depois da divisão, cada teste deve carregar o módulo necessário e preparar seus próprios dados. O professor sugere um produtor fake como possibilidade para testes de use case, não como algo implementado nesta branch.
- **42:50–43:20 — Próximo passo:** todos os módulos ainda são inicializados na mesma aplicação. Separar o processamento em outro processo é assunto da próxima aula, não um resultado já entregue aqui.

## Testes e limites da solução

O teste do player deixa de depender do fluxo de criação e de mocks do serviço externo de filmes: ele insere um vídeo diretamente e testa a resposta de streaming. Isso reduz o acoplamento do teste, mas não substitui um teste de integração do fluxo completo.

O teste de classificação do vídeo agora confere apenas `VideoMetadata`; seu nome ainda menciona atualização do conteúdo, mas essa atualização não é verificada. Seria importante ter também um teste que publique o job, execute o consumer de administração e confira o conteúdo persistido.

O `save` dos metadados e o enqueue ocorrem dentro de `runInTransaction`, mas a transação do PostgreSQL **não torna o Redis parte da mesma transação**. Um job pode ser publicado antes do commit, e um rollback posterior não desfaz a publicação. O risco de mensagens perdidas ou prematuras exige uma estratégia explícita, como outbox transacional e consumidores idempotentes, se a confiabilidade do fluxo exigir isso.

**🧭 Mentor:** Antes de dividir outro módulo, desenhe dois fluxos reais e marque o que muda junto, o que é compartilhado e quem mantém cada parte. Aqui, valide também o registro do consumer e o fluxo ponta a ponta: um teste isolado dos metadados não detecta um worker ausente.

-------------------------

No modulo de content tem o create, generate, get que misturam coisas de admin e processamento por exemplo.
Temos o modulo de billing, content e identity.
O Content pode ter modulos de subdominio, nao quebramos no inicio pois eles trazem outra complexidade, eles usam infra compartilhada. O content vai virar o admin, catalog e processamento e também um shared. Esses modulos sao de sub dominio e podem compartilhar infra, entidades de banco de dados, repositórios que retornam uma entidade do typeorm ok, mas se o repositorio retorna uma entidade de dominio, ele nao pode ser compartilhado, nesse caso é melhor que esteja dentro de cada subdominio. 
Essa estrutura de subdominio permite escalar e evoluir cada subdominio de forma independente, sem quebrar o outro.

Tem um outro shared dos dominios, que contem logging, config de banco, config de fila, etc. Esse shared é compartilhado entre os dominios.

Tomar cuidado com a granularidade, primeiro deixa ficar gritante no design que já não é coeso, depois que a granularidade estiver gritante, dai sim quebrar em subdominio. Se quebrar antes de ter um problema de granularidade e vai ficar tudo muito acoplado.

-------------------------

# c8-s3 — Escalando Subdomínios Individualmente: Orquestração e Separação de Entrypoints

**Módulo do curso:** Escalando Arquiteturas Modulares.

Fonte: [aula](https://www.techleads.club/c/fundamentos-do-desenvolvimento-de-software-enterprise/sections/579691/lessons/2246512).  
Comparação: [c8-s2...c8-s3](https://github.com/tech-leads-club/enterprise-apps-classes/compare/c8-s2...c8-s3).  
Código: [c8-s3](https://github.com/tech-leads-club/enterprise-apps-classes/tree/c8-s3).

## Lição central

Na aula anterior, o processamento de vídeo ganhou seu próprio módulo, mas ainda era carregado no mesmo processo da API. Agora ele recebe **um entrypoint e um processo próprios**. A API publica jobs no Redis; o worker, executado separadamente, consome os jobs das mesmas filas.

Isso permite ajustar a quantidade de processos de API e workers de forma independente, sem transformar necessariamente o repositório em vários projetos. A separação de processos não elimina as dependências compartilhadas nem resolve sozinha o acesso aos arquivos, a consistência ou a operação em produção.

```text
API (main.ts)
  └── admin → publica jobs de vídeo ──→ Redis/BullMQ
                                         │
Worker (video-processor-worker.main.ts)  │
  └── video-processor ←──────────────────┘
          ├── lê vídeo e metadados no PostgreSQL
          ├── acessa o arquivo e chama Gemini
          └── publica job de classificação do conteúdo
```

O último job representa o fluxo pretendido: como em c8-s2, o consumer de classificação do conteúdo ainda não foi registrado no módulo de administração.

## O que mudou em relação a c8-s2

- `ContentModule` deixa de importar `ContentVideoProcessorModule`. O processo da API continua carregando administração e catálogo, mas não inicializa os três consumers de vídeo.
- Foi criado `src/video-processor-worker.main.ts`, que inicializa o módulo de processamento, seu logger e o contexto de transações. Ele executa em outro processo.
- `Dockerfile` multistage instala as dependências e compila a aplicação; a imagem final copia `dist`, `node_modules` e `package.json`, cria um usuário sem privilégios de root e usa `dist/main.js` por padrão.
- `docker-compose.yml` passa a definir os serviços `monolith`, `video-processor-worker`, `db` e `redis`. API e worker usam a mesma configuração de build, mas o worker sobrescreve o comando da imagem para executar seu entrypoint.
- Os perfis `all` e `deps` permitem subir, respectivamente, aplicação com dependências ou apenas PostgreSQL e Redis. Foram adicionados scripts de build, inicialização e parada no `package.json`.
- `.dockerignore` exclui, entre outros, `.git` e `node_modules` do contexto de build; `.projectStructurerc.json` passa a permitir entrypoints adicionais em `src`.
- O diff não adiciona testes nem migrations. A estrutura de dados não foi alterada nesta etapa.

## Código: dois entrypoints

**Antes, em c8-s2**, o módulo raiz de Content importava o processamento junto com os demais submódulos:

```typescript
imports: [
  ContentAdminModule,
  ContentVideoProcessorModule,
  ContentCatalogModule,
],
```

**Depois, em c8-s3**, a API não carrega o processador:

```typescript
@Module({
  imports: [ContentAdminModule, ContentCatalogModule],
})
export class ContentModule {}
```

O novo entrypoint inicializa apenas o módulo de processamento e suas dependências:

```typescript
async function bootstrap() {
  initializeTransactionalContext();
  const logger = LoggerFactory('video-processor-worker');
  const app = await NestFactory.create(ContentVideoProcessorModule, {
    bufferLogs: true,
  });
  app.useLogger(logger);
  const configService = app.get<ConfigService>(ConfigService);

  const port = configService.get('port');
  await app.listen(port);
}
bootstrap();
```

Apesar do nome *worker*, esta implementação usa `NestFactory.create` e abre um servidor HTTP na porta configurada; não é um processo sem servidor HTTP. O worker não carrega `AppModule`, mas ainda carrega as dependências transitivas do módulo de processamento, inclusive configuração, Redis e PostgreSQL.

## Docker e Compose

O Dockerfile produz uma imagem e define a API como comando padrão. O Compose reutiliza o mesmo Dockerfile e troca somente o comando para iniciar o worker:

```yaml
video-processor-worker:
  build:
    context: .
    dockerfile: Dockerfile
  profiles: ['all']
  command: ['node', 'dist/video-processor-worker.main.js']
  ports:
    - '3001:3001'
```

Os scripts adicionados são:

```bash
yarn docker:build
yarn docker:start
yarn docker:start:deps
yarn docker:down
```

`docker:start` usa o perfil `all` e executa em background; `docker:start:deps` usa `deps`. Esses comandos mostram a configuração didática da branch, não garantem que uma instalação nova tenha migrations aplicadas ou que o processamento de vídeo termine com sucesso.

## Ideias da transcrição — em paráfrase

- **00:00–02:10:** a divisão lógica da aula anterior prepara a separação de execução; o novo `main` inicia o módulo de vídeo, enquanto a API deixa de carregá-lo.
- **02:18–04:09:** os processos têm inicializações próprias, mas ainda compartilham infraestrutura. Docker e perfis do Compose demonstram formas de iniciar aplicação e dependências.
- **04:12–05:16:** o professor apresenta os scripts para construir, iniciar tudo ou subir somente as dependências.
- **05:43–06:40:** usando o mesmo Redis e os mesmos nomes de fila, o produtor da API e o consumer do worker conseguem trocar jobs mesmo em processos diferentes.
- **06:45–07:08:** na demonstração, o worker recebe e tenta processar o job, mas falha ao abrir o vídeo: o upload ficou no filesystem do container da API. O professor cita armazenamento compartilhado, como S3, como alternativa real.
- **07:11–07:37:** pipelines podem construir e executar diferentes componentes separadamente quando há necessidade de escala específica. A aula demonstra a ideia com Compose; não implementa esse pipeline.

## O que a demonstração prova — e o que ainda falta

Receber um job demonstra a comunicação entre processos, **não** o processamento completo do vídeo. O adapter Gemini usa `fs.readFileSync(videoUrl)`, e o upload é gravado no disco local da API. Sem volume compartilhado ou adaptação para armazenamento de objetos, o caminho salvo no banco não aponta para um arquivo disponível no worker; o streaming também depende do arquivo local. Uma URL de objeto, sozinha, não funciona nesse adapter sem alterar a leitura.

O Compose usa `container_name` fixo e publica `3001:3001` para o worker; essa configuração impede múltiplas réplicas do mesmo serviço com `--scale` sem ajustes. Para escalar, remova o nome fixo e evite conflito de porta publicada; configure também um mecanismo para servir os arquivos a todas as réplicas. A separação dos entrypoints é a base, não uma prova de escala pronta.

`depends_on` apenas espera o serviço `db` iniciar, não ficar pronto; Redis não está declarado como dependência do worker ou da API. As migrations não são executadas pelo Compose e `migrationsRun` está desativado na configuração de Content. Além disso, o volume PostgreSQL está montado em `/data`, não no diretório de dados padrão `/var/lib/postgresql/data`: não se deve presumir que ele preserve o banco após recriação.

As credenciais e endpoints Gemini do Compose são exemplos; precisam de configuração válida fora da imagem. O `.dockerignore` não exclui arquivos `.env` nem uploads: revise o contexto de build antes de incluir dados reais. O Dockerfile copia todo `node_modules` do estágio de build, não somente dependências de produção.

// 🧭 Mentor: Retrocompatibility — Após essa mudança, iniciar apenas a API já não processa os jobs de vídeo. Para migrar uma implantação existente, inicie também o worker com a mesma configuração de Redis e banco, aplique as migrations necessárias e disponibilize os arquivos aos dois processos; monitore as filas antes de retirar o processamento antigo.

**🧭 Mentor:** Faça uma verificação ponta a ponta que crie um vídeo, confirme o acesso ao arquivo no worker e valide os metadados persistidos. Inclua também o consumer de classificação do conteúdo: ele continua sem registro nesta branch, portanto esse resultado não será atualizado pelo job.

-------------------------------------
Encerramento e Reflexões sobre Arquitetura Evolutiva e Próximos Passos
Chegamos ao fim da jornada!

Nesse encerramento, eu faço uma recapitulação do que você aprendeu ao longo do curso — especialmente sobre como construir software de forma incremental e evolutiva, com foco em monolitos modulares.

Você viu como, mesmo mantendo uma base monolítica, é possível desacoplar partes do sistema para que rodem separadamente — ganhando escalabilidade sem precisar pular direto para microsserviços.

Falo também sobre:

Como essa abordagem vai te permitir construir software com mais simplicidade e consciência dos trade-offs.

A importância de reconhecer quando não escalar ainda — e como essa arquitetura já te leva muito longe antes de exigir uma divisão mais forte.

O momento em que múltiplos times começam a gerar fricção em deploys e como isso aponta para o próximo passo natural: separar responsabilidades por time e, se necessário, seguir para microsserviços ou outras formas de modularização distribuída.

E claro, compartilho a abordagem que tenho usado cada vez mais hoje em dia para dar esse próximo passo — que vou explorar com mais profundidade em conteúdos futuros da comunidade.

-------------------------------------
Dependendo da modificação que você fizer pode ser necessário fazer o deploy de todos os subdominios.
Uma escolha natural por exemplo se precisasse migrar o admin, seria transformar em microserviço, mas também tem a arquitetura modular, na arquitetura modular vai ter um monorepo e cada um dos dominios roda o seu proprio deploy e seus testes. No microserviço, cada dominio tem seu proprio repositório e seu proprio deploy. 

Uma alternativa híbrida é ter vários monolitos modulares. O shared teria que viver em um repo compartilhado e toda vez que alterar os monolitos modulares terao que fazer upgrade.

-------------------------------------
Prévia do Curso: Escala Infinita com Arquiteturas Modulares
Nessa etapa do curso aprendemos como construir aplicações de forma evolutiva equilibrando acoplamento para quando a necessidade de escala chegar elas possam ser facilmente separadas para rodar em diferentes processos.



O próximo passo é escalar Arquiteturas Modulares infinitamente, e esse é o seguimento desse curso com o próximo curso “Arquiteturas Modulares Enterprise". E você pode me ajudar assistindo a prévia e me dando feedback e tirando dúvidas!


E agora vamos falar das opções que temos quando essa necessidade chega! Nessa prévia eu compartilho os Princípios de Arquiteturas Modulares, que é um conteúdo autoral que vai a publico no futuro com a meta de contribuir com a comunidade global de software com conteúdo de referência sobre o assunto.


👉🏼 Assista aqui
Lives da Comunidade | Tech Leads club
Explore o espaço Lives da Comunidade na comunidade Tech Leads club
https://www.techleads.club/c/eventos-da-comunidade/de-monolitos-modulares-para-arquiteturas-modul...
Lives da Comunidade | Tech Leads club
Arquiteturas Modulares: 10 Principios
1️⃣ Well-Defined Boundaries (Limites Bem Definidos)
📌 Cada módulo deve ter responsabilidades claras e não expor detalhes internos para outros módulos.

Define claramente o que pertence a cada módulo.

Reduz o acoplamento acidental e facilita a manutenção.

Segue os conceitos de Bounded Contexts do DDD.

2️⃣ Composability (Componibilidade)
📌 Módulos devem ser projetados para serem combináveis e reutilizáveis.

Um módulo pode ser usado sozinho ou integrado com outros sem dependências rígidas.

Permite evolução incremental da arquitetura.

Facilita a criação de novas funcionalidades a partir de módulos existentes.

3️⃣ Independency (Independência)
📌 Módulos devem ser independentes tanto em código quanto em infraestrutura.

Nenhum módulo deve depender diretamente de outro, seja via código ou banco de dados compartilhado.

A comunicação entre módulos deve ser feita via APIs, eventos ou mensagens assíncronas.

Evita acoplamento acidental, permitindo maior autonomia.

4️⃣ Individual Scale (Escalabilidade Independente)
📌 Cada módulo deve poder escalar individualmente conforme sua necessidade.

Um módulo com alta demanda pode ser escalado sem impactar os outros.

Infraestrutura deve permitir deploys e balanceamento independentes.

5️⃣ Explicit Communication (Comunicação Explícita)
📌 A comunicação entre módulos deve ser feita por contratos bem definidos.

Evitar chamadas diretas entre módulos sem um contrato claro (ex: dependências internas de código).

Utilizar APIs bem definidas (Interfaces, REST, GraphQL, gRPC) ou mensageria (RabbitMQ, Kafka, SNS/SQS).

Garante baixo acoplamento e flexibilidade para mudanças futuras.

6️⃣ Replaceability (Substituibilidade)
📌 Módulos devem ser substituíveis sem causar impactos globais na arquitetura.

Se um módulo precisar ser reescrito, atualizado ou removido, os demais não devem ser afetados.

Encapsular implementações para que a substituição ocorra sem mudanças externas.

Evita vendor lock-in, permitindo troca de tecnologias sem grandes refatorações.

7️⃣ Deployment Independence (Independência de Deploy)
📌 Módulos não devem se preocupar com a forma como deploy é feito.

Pode ser implantado sozinho ou agrupado com outros, sem exigir mudanças internas.

Suporta diferentes estratégias de deploy (monolítico modular, microsserviços, serverless, etc.).

Permite evoluir a arquitetura sem impactar a modularização do código.

8️⃣ State Isolation (Isolamento de Estado)
📌 Cada módulo deve possuir e gerenciar seu próprio estado, sem depender diretamente do estado de outros módulos.

Evitar bancos de dados compartilhados entre módulos para manter independência.

Se precisar acessar dados de outro módulo, usar eventos ou replicação de dados em vez de queries diretas.

Reduz o impacto de falhas e facilita escalabilidade independente.

9️⃣ Observability & Monitoring (Observabilidade e Monitoramento)
📌 Cada módulo deve ser monitorado individualmente para garantir sua saúde e desempenho.

Logs, métricas e tracing distribuído devem ser coletados separadamente para cada módulo.

Permite identificar rapidamente problemas sem afetar o sistema inteiro.

Utilizar ferramentas como OpenTelemetry, Prometheus, Grafana, Datadog.

🔟 Fail Independence (Falhas Isoladas)
📌 Falhas em um módulo não devem comprometer os outros.

Evitar falhas em cascata com técnicas como circuit breakers, timeouts e retries.

Projetar módulos para se degradarem de forma controlada (ex: fallback responses).

Garante maior resiliência e disponibilidade do sistema.