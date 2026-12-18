<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/i_0dggtux.css';
import '../../css/q/q0gm07par.css';
import '../../css/r/r2_9aez8w.css';
import '../../css/g/gxqst-b0x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i_0dggtux"/><circle class="q0gm07par"/><path class="r2_9aez8w"/><path class="gxqst-b0x"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:hand-washing" {...props}></Icon>
