<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lu03ppbuo.css';
import '../../css/j/jhajdy5bb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lu03ppbuo"/><path class="jhajdy5bb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:twitter-duo-solid" {...props}></Icon>
