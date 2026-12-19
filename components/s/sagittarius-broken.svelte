<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/l_oov6bpr.css';
import '../../css/y/yaow4nr9r.css';
import '../../css/o/otx7yab-f.css';
import '../../css/h/h1d5fac5i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l_oov6bpr"/><path class="yaow4nr9r"/><path class="otx7yab-f"/><path class="h1d5fac5i"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:sagittarius-broken" {...props}></Icon>
