<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pyv2_u-6m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pyv2_u-6m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:package-4" {...props}></Icon>
