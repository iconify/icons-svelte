<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oqgnvoe-g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oqgnvoe-g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:dash0-logo" {...props}></Icon>
