<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s-d8rkb-v.css';
import '../../css/h/hpv06zfmd.css';
import '../../css/o/osnkhl3bx.css';
import '../../css/k/ka-jgnm7z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s-d8rkb-v wm-k"/><path class="hpv06zfmd wm-k"/><path class="osnkhl3bx wm-a"/><path class="ka-jgnm7z wm-a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:printer-check" {...props}></Icon>
