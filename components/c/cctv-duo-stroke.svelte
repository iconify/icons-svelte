<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yv7q5n-vq.css';
import '../../css/z/zaapd9bsj.css';
import '../../css/u/utph9bc6y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yv7q5n-vq"/><path class="zaapd9bsj"/><path class="utph9bc6y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:cctv-duo-stroke" {...props}></Icon>
