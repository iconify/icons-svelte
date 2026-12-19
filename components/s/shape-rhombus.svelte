<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/roy9y0qct.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="roy9y0qct"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-rhombus" {...props}></Icon>
