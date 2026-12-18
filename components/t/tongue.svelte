<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bs2a88bou.css';
import '../../css/a/ac4sbsb9f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bs2a88bou"/><path class="ac4sbsb9f"/><line x1="12" x2="12" y1="13.25" y2="15.75"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:tongue" {...props}></Icon>
