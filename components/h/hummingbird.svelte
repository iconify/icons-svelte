<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/df3osnbch.css';
import '../../css/w/wb0662b2w.css';
import '../../css/o/oe6afibqi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="df3osnbch"/><line x1="6.5" x2="2.75" y1="9" y2="9.75"/><path class="wb0662b2w"/><circle class="oe6afibqi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:hummingbird" {...props}></Icon>
