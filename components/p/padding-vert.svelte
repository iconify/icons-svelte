<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vnz-jxbuu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vnz-jxbuu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:padding-vert" {...props}></Icon>
