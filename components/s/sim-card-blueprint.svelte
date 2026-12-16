<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s9nmekbvz.css';
import '../../css/v/v7xhetbtz.css';
import '../../css/s/sdaucgb_l.css';
import '../../css/g/gcf1-dbpi.css';
import '../../css/n/n6p1puetj.css';
import '../../css/b/b99wgkb_a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="v7xhetbtz wm-deco"/><path class="sdaucgb_l wm-deco"/><path class="gcf1-dbpi wm-k"/><path class="n6p1puetj wm-a"/><path class="b99wgkb_a wm-k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:sim-card-blueprint" {...props}></Icon>
