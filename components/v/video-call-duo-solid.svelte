<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qwbqbhfpo.css';
import '../../css/w/wga0aktzd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qwbqbhfpo"/><path class="wga0aktzd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:video-call-duo-solid" {...props}></Icon>
