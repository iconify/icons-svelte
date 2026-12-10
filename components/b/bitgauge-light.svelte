<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kyofsv9fb.css';
import '../../css/j/jqa_6fb5k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="kyofsv9fb"/><path class="jqa_6fb5k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:bitgauge-light" {...props}></Icon>
