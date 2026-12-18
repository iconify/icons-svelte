<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kwgd_ybjn.css';
import '../../css/r/r2h1qfpsk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kwgd_ybjn"/><path class="r2h1qfpsk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:wifi-on-duo-stroke" {...props}></Icon>
