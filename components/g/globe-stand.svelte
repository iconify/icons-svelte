<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lz1fcy_vb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lz1fcy_vb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:globe-stand" {...props}></Icon>
