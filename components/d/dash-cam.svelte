<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/l3712yj6u.css';
import '../../css/y/y79koqb6r.css';
import '../../css/s/s2ax9ibfb.css';
import '../../css/j/j-fhufsmi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l3712yj6u"/><rect class="y79koqb6r"/><circle class="s2ax9ibfb"/><circle class="j-fhufsmi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:dash-cam" {...props}></Icon>
