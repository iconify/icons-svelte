<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/f/f519jndqv.css';
import '../../css/u/ur4hvhm8g.css';
import '../../css/q/qm0b66zpp.css';
import '../../css/c/cfufiogog.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="f519jndqv"/><path class="ur4hvhm8g"/><path class="qm0b66zpp"/><path class="cfufiogog"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:document-code-broken" {...props}></Icon>
