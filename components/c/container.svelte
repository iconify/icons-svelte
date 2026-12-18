<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dd-tssbeh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="dd-tssbeh"/><line x1="6.75" x2="6.75" y1="9" y2="15"/><line x1="10.25" x2="10.25" y1="9" y2="15"/><line x1="13.75" x2="13.75" y1="9" y2="15"/><line x1="17.25" x2="17.25" y1="9" y2="15"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:container" {...props}></Icon>
