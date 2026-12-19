<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/h/hplwf0ofs.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/d/dtokaqfhl.css';
import '../../css/d/det241qwk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="hplwf0ofs"/><g class="n52mgrb1s"><path class="dtokaqfhl"/><path class="det241qwk"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:target-twotone" {...props}></Icon>
