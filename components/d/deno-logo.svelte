<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/et1xnk89f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="et1xnk89f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:deno-logo" {...props}></Icon>
