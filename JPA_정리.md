```java
package org.storage.repository;


import jakarta.persistence.*;
import org.jetbrains.annotations.NotNull;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Repository;
import org.springframework.util.Assert;
import org.springframework.transaction.annotation.Transactional;
import org.storage.common.eums.ActionType;
import org.storage.entity.RequiredActionEntity;
import org.storage.entity.UserEntity;
import org.storage.common.exception.*;
import org.storage.model.dto.RequiredActionDto;
import org.storage.model.dto.UserDto;

import java.util.List;
import java.util.stream.Stream;

@Repository
public class UserJpaRepository
{

    private static final Logger log = LoggerFactory.getLogger( UserJpaRepository.class );

    @PersistenceContext
    private final EntityManager em;

    private final RequiredActionStore actionStore;

    public UserJpaRepository( EntityManager em )
    {
        this.em = em;
        this.actionStore = new RequiredActionStore( em );
    }

    @Transactional
    public UserDto userPersist( UserDto userDto ) throws JpaUserAlreadyExistsException
    {
        checkAndThrowIfExists( userDto.getId() );
        log.info( "\n\n [ Persist Jpa UserEntity Repo ] : \n\n" );
        UserEntity entity = UserDto.toEntity( userDto );
        em.persist( entity );
        em.flush();

        requiredActionPersist( entity );

        return toDto( entity );
    }
    @Transactional
     void requiredActionPersist( UserEntity entity )
    {

        List<RequiredActionEntity> list = actionStore.addAllRegisterAction( entity.getId() );
        entity.getRequiredActions().addAll( list );
        em.flush();
    }


    @Transactional
    public UserDto findUserByUserId( String userId )
    {
        UserEntity entity = em.find( UserEntity.class , userId  );
        if ( entity == null ) {
            log.warn( UserJpaRepository.class.getName() + "User with ID {} not found." , userId );
            return null;
        }
        log.info( "User found: {}" , entity );
        return UserDto.toDto( entity );
    }

    @Transactional
    public List<UserEntity> findAll( )
    {
        return em.createQuery( "SELECT u FROM UserEntity u" , UserEntity.class ).getResultList();
    }

    @Transactional(readOnly = true)
    protected UserDto userInEntityManagerContext( String id ) throws JpaUserNotFoundException
    {
        UserEntity entity = em.getReference( UserEntity.class , id );
        if ( entity == null ) {
            throw new JpaUserNotFoundException( id );
        }

        return UserDto.toDto( entity );
    }

    @Transactional
    public Stream<RequiredActionDto> getDeleteActionStream( String userId )
    {
        return actionStore.getRequiredActionListByUserId( userId )
                .stream();
    }

    @Transactional
    public List<RequiredActionDto> getAllActionStream( String userId )
    {
        return actionStore.getRequiredActionListByUserId( userId )
                .stream().toList();
    }

    @Transactional(readOnly = true)
    public Stream<RequiredActionDto> getRegisterActionStream( String userId , ActionType type )
    {
        return actionStore.getRequiredActionListByUserId( userId , type )
                .stream();
    }

    @Transactional(readOnly = true)
    public void validateUserExistsByIdOrThrow( String userId ) throws JpaUserNotFoundException
    {
        if ( !existsById( userId ) ) {
            throw new JpaUserNotFoundException(
                    "\t\n\n[ Method : checkAndThrowIfExists ] ->\n User Already Exists : " + userId + "\n" + UserJpaRepository.class.getSimpleName() + "\n\n" );
        }
    }

    @Transactional
    public void removeAction( String actionId )
    {
        try {
            actionStore.deleteActionByActionId( actionId );
        } catch ( RequiredActionNotFoundException e ) {
            log.error( "####\n {} \n####" , e.getMessage() );
            log.error( UserJpaRepository.class.getSimpleName() );
        }
    }


    @Transactional
    public void removeAction2( String actionId )
    {
        em.createNamedQuery( "deleteRequiredAction"  ).setParameter( "actionId" , actionId ).executeUpdate();
    }





    @Transactional
    public void updateTaskByActionId( @NotNull String actionId , boolean result )
    {
        actionStore.updateAction( actionId , result );
        em.flush();
    }

    @Transactional
    public void updateUserStatus( String userId , boolean status ) throws UserNotFoundException
    {
        UserEntity entity = em.find( UserEntity.class , userId , LockModeType.PESSIMISTIC_WRITE );
        entity.setActivate( status );
        em.merge( entity );
    }

    @Transactional(readOnly = true)
    public boolean existsById( String id )
    {
        TypedQuery<Boolean> query = em.createNamedQuery( "UserEntity.existsById" , Boolean.class );
        query.setParameter( "userId" , id );
        return query.getSingleResult();
    }



    //existsByRequiredActions

    @Transactional(readOnly = true)
    public boolean existsRequiredActionByUserId( String userId)
    {
        TypedQuery<Boolean> query = em.createNamedQuery( "existsByRequiredActions" , Boolean.class );
        query.setParameter( "userId" , userId );
        return query.getSingleResult();
    }


    @Transactional
    public List<RequiredActionDto> getDeleteRequierdActionList( String userId )
    {
        TypedQuery<UserEntity> query = em.createNamedQuery( "getUserByRequiredActions" , UserEntity.class )
                                         .setParameter( "userId" , userId );
        return query.getSingleResult().getRequiredActions()
                .stream().map( RequiredActionDto::fromEntity ).toList().reversed();
    }

    @Transactional(readOnly = true)
    public void checkAndThrowIfExists( String userId ) throws JpaUserAlreadyExistsException
    {
        Assert.notNull( userId , "User ID must not be null" );
        if ( existsById( userId ) ) {
            throw new JpaUserAlreadyExistsException(
                    "\t\n\n[ Method : checkAndThrowIfExists ] ->\n User Already Exists : " + userId + "\n" + UserJpaRepository.class.getSimpleName() + "\n\n" );
        }
    }


    @Transactional
    public void removeUserById( String userId )
    {
        log.info( " {} removeUserById(UserEntity userDto): {} userDto count result " , UserJpaRepository.class.getSimpleName() , userId );
        em.createNamedQuery( "deleteUserByUserId" ).setParameter( "userId" , userId ).executeUpdate();
    }

    private static UserDto toDto( UserEntity entity )
    {
        return UserDto.toDto( entity );
    }



}


```