<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u3h3rlbhz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u3h3rlbhz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-hexagon" {...props}></Icon>
