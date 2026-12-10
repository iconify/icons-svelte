<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xwzeh_bgj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="xwzeh_bgj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:chart-gantt-fill" {...props}></Icon>
