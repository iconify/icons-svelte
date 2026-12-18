<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/rp61ajb3r.css';
import '../../css/h/he-x1khnu.css';
import '../../css/p/p5zpfywxa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="rp61ajb3r"/><rect class="he-x1khnu"/><path class="p5zpfywxa"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:jumper-cables" {...props}></Icon>
