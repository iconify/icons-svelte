<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jgqnbny2u.css';
import '../../css/o/oud4hipiw.css';
import '../../css/b/bgfculk0x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jgqnbny2u"/><path class="oud4hipiw"/><path class="bgfculk0x"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:layers" {...props}></Icon>
