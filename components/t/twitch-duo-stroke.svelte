<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yylawtbwu.css';
import '../../css/v/v5vgnjb7c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yylawtbwu"/><path class="v5vgnjb7c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:twitch-duo-stroke" {...props}></Icon>
