<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qyewkwbhj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="qyewkwbhj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:database-check" {...props}></Icon>
