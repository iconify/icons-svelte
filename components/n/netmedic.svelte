<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/izbtncb0t.css';
import '../../css/x/xp-_39bux.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<rect class="izbtncb0t"/><path class="xp-_39bux"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:netmedic" {...props}></Icon>
