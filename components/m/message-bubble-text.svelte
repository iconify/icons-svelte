<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/p4abh5vnr.css';
import '../../css/i/irz3libwc.css';
import '../../css/a/a6weswbcc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="p4abh5vnr"/><path class="irz3libwc"/><path class="a6weswbcc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:message-bubble-text" {...props}></Icon>
