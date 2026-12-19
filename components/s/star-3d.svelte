<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wvg_ybz5k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wvg_ybz5k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:star-3d" {...props}></Icon>
