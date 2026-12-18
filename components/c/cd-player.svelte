<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/n2kilfbcj.css';
import '../../css/t/tdky_qbva.css';
import '../../css/a/app-98a8t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="n2kilfbcj"/><circle class="tdky_qbva"/><path class="app-98a8t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cd-player" {...props}></Icon>
