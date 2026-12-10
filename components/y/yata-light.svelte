<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hcoya1buv.css';
import '../../css/a/ao3yk8w0k.css';
import '../../css/w/wsh0x2b7a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="hcoya1buv"/><path class="ao3yk8w0k"/><path class="wsh0x2b7a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:yata-light" {...props}></Icon>
