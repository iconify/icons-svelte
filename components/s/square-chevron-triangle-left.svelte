<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fciecmb0h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fciecmb0h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-chevron-triangle-left" {...props}></Icon>
