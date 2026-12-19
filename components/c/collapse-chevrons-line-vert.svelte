<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/frt8l7jxh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="frt8l7jxh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:collapse-chevrons-line-vert" {...props}></Icon>
