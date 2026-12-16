<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/v/v42lz_88s.css';
import '../../css/n/najtxubhl.css';
import '../../css/a/agetbsb3z.css';
import '../../css/r/r0t85no9f.css';
import '../../css/e/eksvmw3lk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="v42lz_88s wm-k"/><path class="najtxubhl wm-a"/><path class="agetbsb3z wm-shadow"/><path class="r0t85no9f wm-k"/><path class="eksvmw3lk wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:person-walking-engrave" {...props}></Icon>
