<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/e/eg_7jac0a.css';
import '../../css/n/n5upt8_ez.css';
import '../../css/h/hp_t1sb6m.css';
import '../../css/e/ey-iqibqg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="eg_7jac0a"/><path class="n5upt8_ez"/><path class="hp_t1sb6m"/><path class="ey-iqibqg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:nebulas-nas" {...props}></Icon>
