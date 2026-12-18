<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cvtn8ydmh.css';
import '../../css/w/wqly6jl3c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cvtn8ydmh"/><path class="wqly6jl3c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:ufo-duo-solid" {...props}></Icon>
