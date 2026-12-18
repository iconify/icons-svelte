<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qxku0tbhn.css';
import '../../css/a/a5ka7xbbt.css';
import '../../css/v/vzyywyb7q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qxku0tbhn"/><line x1="9" x2="15" y1="16.5" y2="16.5"/><circle class="a5ka7xbbt"/><circle class="vzyywyb7q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:truck" {...props}></Icon>
