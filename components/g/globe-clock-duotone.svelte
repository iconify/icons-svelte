<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/b/bz-juccva.css';
import '../../css/y/yxjw7_bxa.css';
import '../../css/u/uvza8hb_a.css';
import '../../css/r/rreuynbwq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="bz-juccva"/><path class="yxjw7_bxa"/><path class="uvza8hb_a"/><path class="rreuynbwq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:globe-clock-duotone" {...props}></Icon>
