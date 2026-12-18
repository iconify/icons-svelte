<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ix4-lmmbz.css';
import '../../css/u/us1c4ob9s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ix4-lmmbz"/><path class="us1c4ob9s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:discord-duo-solid" {...props}></Icon>
