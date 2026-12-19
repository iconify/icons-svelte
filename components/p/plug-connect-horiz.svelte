<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c3c137awi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c3c137awi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:plug-connect-horiz" {...props}></Icon>
