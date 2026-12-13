<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/re_nl42ot.css';
import '../../css/n/nkdme90hv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="re_nl42ot"/><path class="nkdme90hv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:run-ai-dark" {...props}></Icon>
