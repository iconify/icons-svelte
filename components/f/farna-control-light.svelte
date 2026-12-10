<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/av81_vreh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="av81_vreh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:farna-control-light" {...props}></Icon>
