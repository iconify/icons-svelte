<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bb9bz9b6t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="bb9bz9b6t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:chart-gantt-thin" {...props}></Icon>
