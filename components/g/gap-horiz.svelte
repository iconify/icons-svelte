<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u7h-qeb8c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u7h-qeb8c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:gap-horiz" {...props}></Icon>
