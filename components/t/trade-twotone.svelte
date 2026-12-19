<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/zsx3jqgti.css';
import '../../css/q/qsn4a2beh.css';
import '../../css/r/rcqq40hky.css';
import '../../css/f/f1rw0ppfr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zsx3jqgti"/><path class="qsn4a2beh"/><path class="rcqq40hky"/><path class="f1rw0ppfr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:trade-twotone" {...props}></Icon>
