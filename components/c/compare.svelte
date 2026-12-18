<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fhqetvbzy.css';
import '../../css/e/e-2-i017w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="fhqetvbzy"/><line x1="12" x2="12" y1="2.75" y2="9.25"/><line x1="12" x2="12" y1="14.75" y2="21.25"/><circle class="e-2-i017w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:compare" {...props}></Icon>
