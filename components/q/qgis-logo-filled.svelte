<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e4uq_6b5t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e4uq_6b5t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:qgis-logo-filled" {...props}></Icon>
