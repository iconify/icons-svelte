<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x5y3okbyg.css';
import '../../css/q/q9_vrgo9j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x5y3okbyg"/><path class="q9_vrgo9j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:telegram-duo-solid" {...props}></Icon>
