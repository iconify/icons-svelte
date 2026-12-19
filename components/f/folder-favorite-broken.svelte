<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/ernyesb_l.css';
import '../../css/z/zzdnpccjb.css';
import '../../css/n/nrvmps7pg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ernyesb_l"/><path class="zzdnpccjb"/><path class="nrvmps7pg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:folder-favorite-broken" {...props}></Icon>
