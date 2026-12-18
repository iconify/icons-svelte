<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wsa71fjwp.css';
import '../../css/u/utph9bc6y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wsa71fjwp"/><path class="utph9bc6y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:cctv-solid" {...props}></Icon>
