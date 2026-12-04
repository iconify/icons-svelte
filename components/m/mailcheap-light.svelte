<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fl91mqm2s.css';
import '../../css/m/mvntw81aw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="fl91mqm2s"/><path class="mvntw81aw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:mailcheap-light" {...props}></Icon>
