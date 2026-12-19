<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lrq8nkbbh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lrq8nkbbh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:export-4-bold" {...props}></Icon>
