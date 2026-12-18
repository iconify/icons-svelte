<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/o9j0d4xbo.css';
import '../../css/r/rebdgbcjh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="o9j0d4xbo"/><line x1="5" x2="19" y1="7.5" y2="7.5"/><line x1="5" x2="19" y1="16.5" y2="16.5"/><path class="rebdgbcjh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:oil-barrel" {...props}></Icon>
