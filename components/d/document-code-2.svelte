<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/q/qtcxjhbhr.css';
import '../../css/u/ur4hvhm8g.css';
import '../../css/d/dl0bu9nib.css';
import '../../css/q/qgjpx4bic.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="qtcxjhbhr"/><path class="ur4hvhm8g"/><path class="dl0bu9nib"/><path class="qgjpx4bic"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:document-code-2" {...props}></Icon>
