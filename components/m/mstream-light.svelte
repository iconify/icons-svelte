<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vif3adl3g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="vif3adl3g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:mstream-light" {...props}></Icon>
