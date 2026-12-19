<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/seg7yc65s.css';
import '../../css/l/l4177xb0m.css';
import '../../css/k/krh40xbpk.css';
import '../../css/o/o3kwu0bas.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="seg7yc65s"/><path class="l4177xb0m"/><path class="krh40xbpk"/><path class="o3kwu0bas"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:audio-square-broken" {...props}></Icon>
