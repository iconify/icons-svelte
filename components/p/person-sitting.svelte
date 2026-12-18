<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/i5w5_wh3n.css';
import '../../css/x/x0tmhr--o.css';
import '../../css/f/flawfmv8e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="i5w5_wh3n"/><path class="x0tmhr--o"/><path class="flawfmv8e"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:person-sitting" {...props}></Icon>
