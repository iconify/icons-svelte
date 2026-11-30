<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zi45n45ws.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zi45n45ws"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:airtable-logo" {...props}></Icon>
