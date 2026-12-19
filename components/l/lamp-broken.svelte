<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gkjaacbio.css';
import '../../css/d/dza1onb6k.css';
import '../../css/s/segu169pg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gkjaacbio"/><path class="dza1onb6k"/><path class="segu169pg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:lamp-broken" {...props}></Icon>
