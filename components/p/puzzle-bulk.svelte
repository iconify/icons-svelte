<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yrsvcd7zy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yrsvcd7zy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:puzzle-bulk" {...props}></Icon>
