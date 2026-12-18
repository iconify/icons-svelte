<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/c6ltpw1_m.css';
import '../../css/s/st47hk5mz.css';
import '../../css/q/qsn7t9b9q.css';
import '../../css/u/uvbcjj8is.css';
import '../../css/d/dc_3j87-t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c6ltpw1_m"/><path class="st47hk5mz"/><path class="qsn7t9b9q"/><path class="uvbcjj8is"/><path class="dc_3j87-t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:microphone-off" {...props}></Icon>
