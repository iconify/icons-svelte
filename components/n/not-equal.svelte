<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qlfa6gtiu.css';
import '../../css/z/zhjf1emmr.css';
import '../../css/u/uqxl9pksx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qlfa6gtiu"/><path class="zhjf1emmr"/><path class="uqxl9pksx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:not-equal" {...props}></Icon>
