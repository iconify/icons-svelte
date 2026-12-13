<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xgamuhyoh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xgamuhyoh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:vimeo" {...props}></Icon>
