<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qmtvlrbow.css';
import '../../css/b/b7sorh22d.css';
import '../../css/h/hg1i4gbic.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="qmtvlrbow"/><path class="b7sorh22d"/><line x1="9" x2="9" y1="17.5" y2="21"/><path class="hg1i4gbic"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:ai-voice" {...props}></Icon>
