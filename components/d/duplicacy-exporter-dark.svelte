<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/enva8j16b.css';
import '../../css/k/k412g5plh.css';
import '../../css/e/ei8-n8ngw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="enva8j16b"/><path class="k412g5plh"/><path class="ei8-n8ngw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:duplicacy-exporter-dark" {...props}></Icon>
