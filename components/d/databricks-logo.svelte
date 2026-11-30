<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lg2gjkb8f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lg2gjkb8f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:databricks-logo" {...props}></Icon>
