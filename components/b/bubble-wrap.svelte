<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/j50sl28ol.css';
import '../../css/p/pyxn5kb2t.css';
import '../../css/a/a7f2abcjc.css';
import '../../css/l/lktylkq7z.css';
import '../../css/h/hsr8babyg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="j50sl28ol"/><path class="pyxn5kb2t"/><circle class="a7f2abcjc"/><circle class="lktylkq7z"/><circle class="hsr8babyg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bubble-wrap" {...props}></Icon>
