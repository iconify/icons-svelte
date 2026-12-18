<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/woxzi003r.css';
import '../../css/a/anz0zgr1w.css';
import '../../css/o/olau19snx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="woxzi003r"/><path class="anz0zgr1w"/><path class="olau19snx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:clipboard-remove" {...props}></Icon>
