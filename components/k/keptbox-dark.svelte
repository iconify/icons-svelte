<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wo2d5zbcl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="wo2d5zbcl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:keptbox-dark" {...props}></Icon>
