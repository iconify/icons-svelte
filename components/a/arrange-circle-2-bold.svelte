<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vwsa2hk_r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vwsa2hk_r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrange-circle-2-bold" {...props}></Icon>
