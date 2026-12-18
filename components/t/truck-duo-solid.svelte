<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/waek4bbtw.css';
import '../../css/x/xby5hj1lu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="waek4bbtw"/><path class="xby5hj1lu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:truck-duo-solid" {...props}></Icon>
