<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/akq7hdcwq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="akq7hdcwq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:neo4j-logo-filled" {...props}></Icon>
