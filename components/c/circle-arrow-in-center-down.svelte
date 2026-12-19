<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/osv75gbcl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="osv75gbcl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-arrow-in-center-down" {...props}></Icon>
