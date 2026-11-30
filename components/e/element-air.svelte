<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l2plcebuv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l2plcebuv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:element-air" {...props}></Icon>
