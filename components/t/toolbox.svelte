<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/i/i95wl6bkb.css';
import '../../css/o/oa8o2xs3y.css';
import '../../css/o/ocuedbb5b.css';
import '../../css/a/aehm00bmi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="i95wl6bkb"/><path class="oa8o2xs3y"/><path class="ocuedbb5b"/><path class="aehm00bmi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:toolbox" {...props}></Icon>
