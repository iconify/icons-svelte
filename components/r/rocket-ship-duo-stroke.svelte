<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rtp44lbwt.css';
import '../../css/m/mkct7xb0j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rtp44lbwt"/><path class="mkct7xb0j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:rocket-ship-duo-stroke" {...props}></Icon>
