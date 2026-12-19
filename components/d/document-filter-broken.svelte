<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/nq68so-dn.css';
import '../../css/v/vkv0z1b7x.css';
import '../../css/c/crp7wjqff.css';
import '../../css/d/dprfvbcqq.css';
import '../../css/y/ys9pn8ams.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="nq68so-dn"/><path class="vkv0z1b7x"/><path class="crp7wjqff"/><path class="dprfvbcqq"/><path class="ys9pn8ams"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:document-filter-broken" {...props}></Icon>
