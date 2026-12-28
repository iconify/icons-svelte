<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wz5qu33sj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="wz5qu33sj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:logshed-dark" {...props}></Icon>
