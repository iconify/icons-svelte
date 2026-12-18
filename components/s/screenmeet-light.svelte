<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vz8dt9ybv.css';
import '../../css/l/lf2qgm4qt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="vz8dt9ybv"/><path class="lf2qgm4qt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:screenmeet-light" {...props}></Icon>
