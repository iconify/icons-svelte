<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p-v83rbqs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="p-v83rbqs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:chart-gantt" {...props}></Icon>
