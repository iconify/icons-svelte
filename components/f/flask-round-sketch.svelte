<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/p/pyh20gbdb.css';
import '../../css/s/si-xkyz5a.css';
import '../../css/o/of70-yq6u.css';
import '../../css/c/cj3da2b_c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="pyh20gbdb"/><path class="si-xkyz5a wm-k"/><path class="of70-yq6u wm-k"/><path class="cj3da2b_c wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:flask-round-sketch" {...props}></Icon>
