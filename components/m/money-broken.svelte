<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/p/p4dshbd-t.css';
import '../../css/z/zl3lhccdy.css';
import '../../css/c/ci_b5cbli.css';
import '../../css/h/h7wqe9wcf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="p4dshbd-t"/><path class="zl3lhccdy"/><path class="ci_b5cbli"/><path class="h7wqe9wcf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:money-broken" {...props}></Icon>
