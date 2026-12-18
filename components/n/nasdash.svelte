<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t230j0b7a.css';
import '../../css/l/lqj-wtx2s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="t230j0b7a"/><path class="lqj-wtx2s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:nasdash" {...props}></Icon>
