<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/ol6a7ccpa.css';
import '../../css/x/x8h-9fbzo.css';
import '../../css/s/s9d8c4bsj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ol6a7ccpa"/><line x1="9.5" x2="9.5" y1="10" y2="16"/><path class="x8h-9fbzo"/><line x1="8.5" x2="8.5" y1="19.5" y2="21"/><path class="s9d8c4bsj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:suitcase-plus" {...props}></Icon>
