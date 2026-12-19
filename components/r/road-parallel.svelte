<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b5g_gzb8i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b5g_gzb8i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:road-parallel" {...props}></Icon>
