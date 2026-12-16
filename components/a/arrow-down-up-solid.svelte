<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cxcn1v02r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cxcn1v02r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:arrow-down-up-solid" {...props}></Icon>
