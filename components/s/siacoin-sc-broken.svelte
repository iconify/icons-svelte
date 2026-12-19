<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/j/j4126n87t.css';
import '../../css/l/l7kq8d5sx.css';
import '../../css/p/pc67zmigb.css';
import '../../css/w/w0gm11_fk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="j4126n87t"/><path class="l7kq8d5sx"/><path class="pc67zmigb"/><path class="w0gm11_fk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:siacoin-sc-broken" {...props}></Icon>
