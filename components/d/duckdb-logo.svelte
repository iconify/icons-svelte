<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rj14ad0jo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rj14ad0jo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:duckdb-logo" {...props}></Icon>
