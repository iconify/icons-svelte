<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y016zncvv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="y016zncvv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:chart-gantt-light" {...props}></Icon>
