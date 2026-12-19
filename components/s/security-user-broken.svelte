<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/j8odrccoj.css';
import '../../css/g/gpsdhhlmx.css';
import '../../css/o/ot_x5mben.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="j8odrccoj"/><path class="gpsdhhlmx"/><path class="ot_x5mben"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:security-user-broken" {...props}></Icon>
