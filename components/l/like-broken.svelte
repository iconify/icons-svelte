<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/tbvrnsb2f.css';
import '../../css/z/zcg6b8__p.css';
import '../../css/j/jfqlykbcn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tbvrnsb2f"/><path class="zcg6b8__p"/><path class="jfqlykbcn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:like-broken" {...props}></Icon>
