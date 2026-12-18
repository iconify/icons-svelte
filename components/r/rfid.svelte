<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xw5-uibyg.css';
import '../../css/z/zo_8l9b9k.css';
import '../../css/k/k5cuun4bu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="xw5-uibyg"/><path class="zo_8l9b9k"/><circle class="k5cuun4bu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:rfid" {...props}></Icon>
