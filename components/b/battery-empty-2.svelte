<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xtaeqzboq.css';
import '../../css/y/ywa1l_bxk.css';
import '../../css/l/lkk71nbkj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xtaeqzboq"/><path class="ywa1l_bxk"/><path class="lkk71nbkj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:battery-empty-2" {...props}></Icon>
