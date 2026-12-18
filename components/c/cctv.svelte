<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wllev9ile.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wllev9ile"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:cctv" {...props}></Icon>
