<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nakln6b4t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nakln6b4t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-excel-ai" {...props}></Icon>
