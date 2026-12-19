<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vjnk_0b3o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vjnk_0b3o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:4-circles-connect" {...props}></Icon>
