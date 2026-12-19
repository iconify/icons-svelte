<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/b_5c6tkbx.css';
import '../../css/e/e-je8qbmd.css';
import '../../css/e/e7u148bcx.css';
import '../../css/d/dj64xac9x.css';
import '../../css/o/omhkghwpi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b_5c6tkbx"/><path class="e-je8qbmd"/><path class="e7u148bcx"/><path class="dj64xac9x"/><path class="omhkghwpi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:receipt-2-broken" {...props}></Icon>
