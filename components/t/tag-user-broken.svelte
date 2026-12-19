<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hq810v-7r.css';
import '../../css/e/e-qkllbsn.css';
import '../../css/o/oknpmnmvn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hq810v-7r"/><path class="e-qkllbsn"/><path class="oknpmnmvn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:tag-user-broken" {...props}></Icon>
