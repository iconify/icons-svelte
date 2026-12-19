<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/sa_ppxb3l.css';
import '../../css/x/xfyn5abtl.css';
import '../../css/h/h36tkybqn.css';
import '../../css/d/dvc5zpbfl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sa_ppxb3l"/><path class="xfyn5abtl"/><path class="h36tkybqn"/><path class="dvc5zpbfl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:battery-disable-twotone" {...props}></Icon>
