<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jsjk4qb8f.css';
import '../../css/b/b1x49zbdg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jsjk4qb8f"/><path class="b1x49zbdg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:user" {...props}></Icon>
