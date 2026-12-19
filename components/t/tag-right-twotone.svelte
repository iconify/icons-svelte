<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vxmce3khw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vxmce3khw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:tag-right-twotone" {...props}></Icon>
