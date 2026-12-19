<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/nq68so-dn.css';
import '../../css/k/k4-wqvb9d.css';
import '../../css/d/dprfvbcqq.css';
import '../../css/y/ys9pn8ams.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="nq68so-dn"/><path class="k4-wqvb9d"/><path class="dprfvbcqq"/><path class="ys9pn8ams"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:document-filter" {...props}></Icon>
