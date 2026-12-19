<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/r/r3v3yrn8d.css';
import '../../css/c/cgtdcrs0u.css';
import '../../css/a/asn6bj62l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><g class="n52mgrb1s"><path class="r3v3yrn8d"/><path class="cgtdcrs0u"/></g><path class="asn6bj62l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:export-twotone" {...props}></Icon>
