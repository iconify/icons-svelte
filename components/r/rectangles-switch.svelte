<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vrnlz17uu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vrnlz17uu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangles-switch" {...props}></Icon>
