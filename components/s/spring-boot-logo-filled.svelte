<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hd82umuys.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hd82umuys"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:spring-boot-logo-filled" {...props}></Icon>
