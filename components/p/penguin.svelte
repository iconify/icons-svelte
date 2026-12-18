<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/b_oszvbkj.css';
import '../../css/a/a1qxz5bhb.css';
import '../../css/w/w6_e62b1k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b_oszvbkj"/><circle class="a1qxz5bhb"/><path class="w6_e62b1k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:penguin" {...props}></Icon>
