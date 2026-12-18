<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h01tyzbfu.css';
import '../../css/w/wf6s-jbya.css';
import '../../css/h/hyycg6p-i.css';
import '../../css/m/mgj0aqbzm.css';
import '../../css/f/fkv5l0b-o.css';
import '../../css/v/vh1_xqp4k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="h01tyzbfu"><path class="wf6s-jbya"/><path class="hyycg6p-i"/><path class="mgj0aqbzm"/><path class="fkv5l0b-o"/><path class="vh1_xqp4k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:message-square-favorite" {...props}></Icon>
