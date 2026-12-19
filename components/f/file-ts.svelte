<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wim-3lb9t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wim-3lb9t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-ts" {...props}></Icon>
