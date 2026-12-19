<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/v2cmpqgbf.css';
import '../../css/l/l4177xb0m.css';
import '../../css/k/krh40xbpk.css';
import '../../css/o/o3kwu0bas.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="v2cmpqgbf"/><path class="l4177xb0m"/><path class="krh40xbpk"/><path class="o3kwu0bas"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:audio-square" {...props}></Icon>
