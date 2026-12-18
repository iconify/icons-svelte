<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/ulrfv05mm.css';
import '../../css/x/xy7lfgbmn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ulrfv05mm"/><path class="xy7lfgbmn"/><line x1="4.5" x2="15" y1="20.25" y2="20.25"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:arrow-bounce" {...props}></Icon>
