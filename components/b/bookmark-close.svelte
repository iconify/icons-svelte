<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p5oygru0f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p5oygru0f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bookmark-close" {...props}></Icon>
