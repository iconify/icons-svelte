<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/a/ah2g7tbvz.css';
import '../../css/a/at-dth8cz.css';
import '../../css/e/eeazckbdg.css';
import '../../css/p/pslrqyb1m.css';
import '../../css/e/ey-iqibqg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="ah2g7tbvz"/><path class="at-dth8cz"/><path class="eeazckbdg"/><path class="pslrqyb1m"/><path class="ey-iqibqg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:repeat-circle" {...props}></Icon>
