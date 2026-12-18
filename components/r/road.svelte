<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fju2k2-gt.css';
import '../../css/p/pzrde-k3g.css';
import '../../css/k/kk46jdb9b.css';
import '../../css/n/n2fe_2twb.css';
import '../../css/j/jsy-xcody.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fju2k2-gt"/><path class="pzrde-k3g"/><path class="kk46jdb9b"/><path class="n2fe_2twb"/><path class="jsy-xcody"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:road" {...props}></Icon>
