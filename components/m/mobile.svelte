<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/h/hrwr-sbdo.css';
import '../../css/t/t4c2o3bgs.css';
import '../../css/g/gf1vb61wm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="hrwr-sbdo"/><path class="t4c2o3bgs"/><path class="gf1vb61wm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:mobile" {...props}></Icon>
