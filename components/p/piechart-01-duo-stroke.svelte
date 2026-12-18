<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/ccfpb9btq.css';
import '../../css/y/yismn31ky.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ccfpb9btq"/><path class="yismn31ky"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:piechart-01-duo-stroke" {...props}></Icon>
