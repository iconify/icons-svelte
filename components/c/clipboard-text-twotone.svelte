<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/w/wc8iz7bmy.css';
import '../../css/m/m-djy03pf.css';
import '../../css/d/d1-63ob8i.css';
import '../../css/l/l2qpixbiq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="wc8iz7bmy"/><path class="m-djy03pf"/><path class="d1-63ob8i"/><path class="l2qpixbiq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:clipboard-text-twotone" {...props}></Icon>
