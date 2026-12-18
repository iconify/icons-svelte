<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/y26ye7b0h.css';
import '../../css/z/z3w2-s_4r.css';
import '../../css/b/b3r_-2bfz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="y26ye7b0h"/><path class="z3w2-s_4r"/><line x1="2.75" x2="9" y1="12" y2="12"/><path class="b3r_-2bfz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:clock-in" {...props}></Icon>
