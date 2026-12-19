<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/pglv0okqw.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/h/hbbw82bjq.css';
import '../../css/f/f9_qn3bxv.css';
import '../../css/p/pxgsmzblz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="pglv0okqw"/><g class="n52mgrb1s"><path class="hbbw82bjq"/><path class="f9_qn3bxv"/><path class="pxgsmzblz"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:note-square-twotone" {...props}></Icon>
