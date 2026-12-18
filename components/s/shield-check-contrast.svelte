<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lo62dmb_o.css';
import '../../css/v/vxfk40brn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lo62dmb_o"/><path class="vxfk40brn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:shield-check-contrast" {...props}></Icon>
