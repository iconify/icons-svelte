<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pi7iizbfw.css';
import '../../css/x/xgamuhyoh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pi7iizbfw secondary"/><path class="primary xgamuhyoh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:vimeo-duo" {...props}></Icon>
