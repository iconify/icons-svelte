<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j4zi6dibb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j4zi6dibb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:refresh-right-square-bold" {...props}></Icon>
