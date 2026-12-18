<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/zqhc0s2rd.css';
import '../../css/f/f5qvrbbvv.css';
import '../../css/q/qmdwhczvn.css';
import '../../css/s/s9d8c4bsj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="zqhc0s2rd"/><rect class="f5qvrbbvv"/><rect class="qmdwhczvn"/><path class="s9d8c4bsj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:poll-plus" {...props}></Icon>
