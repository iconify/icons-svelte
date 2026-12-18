<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/g23vssbrn.css';
import '../../css/u/utrjzwbdw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="g23vssbrn"/><path class="utrjzwbdw"/><line x1="12" x2="12" y1="3" y2="11.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:reboot" {...props}></Icon>
