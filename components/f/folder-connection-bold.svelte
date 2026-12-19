<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/ccm16vc0c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ccm16vc0c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:folder-connection-bold" {...props}></Icon>
