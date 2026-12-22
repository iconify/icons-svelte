<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d3er-d32c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d3er-d32c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:search-plus" {...props}></Icon>
