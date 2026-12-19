<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i1lyzjy9p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i1lyzjy9p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-square-number-6" {...props}></Icon>
