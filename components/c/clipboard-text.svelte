<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/wz67o019l.css';
import '../../css/d/dqxnvd4sm.css';
import '../../css/o/olau19snx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wz67o019l"/><path class="dqxnvd4sm"/><path class="olau19snx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:clipboard-text" {...props}></Icon>
