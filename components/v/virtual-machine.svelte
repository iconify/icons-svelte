<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/av8y-4b1b.css';
import '../../css/k/k1jwjrxfb.css';
import '../../css/m/mt0dkdevz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="av8y-4b1b"/><line x1="12" x2="12" y1="16.5" y2="20.5"/><line x1="8" x2="16" y1="20.5" y2="20.5"/><path class="k1jwjrxfb"/><path class="mt0dkdevz"/><line x1="12" x2="12" y1="10" y2="13.75"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:virtual-machine" {...props}></Icon>
