<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/ge_rqtbxh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ge_rqtbxh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:airplane-bold" {...props}></Icon>
