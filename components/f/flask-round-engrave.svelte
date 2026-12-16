<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/g/gyaa5abee.css';
import '../../css/x/xz7e_sbnt.css';
import '../../css/g/g3u0o6b0i.css';
import '../../css/s/sdswpzb7r.css';
import '../../css/f/f6qq51jnz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="gyaa5abee wm-k"/><path class="wm-a xz7e_sbnt"/><path class="g3u0o6b0i wm-shadow"/><path class="sdswpzb7r wm-k"/><path class="f6qq51jnz wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:flask-round-engrave" {...props}></Icon>
