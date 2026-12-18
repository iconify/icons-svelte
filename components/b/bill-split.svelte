<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gi65wvm8t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gi65wvm8t"/><line x1="5.75" x2="8" y1="7.5" y2="7.5"/><line x1="5.75" x2="8" y1="11" y2="11"/><line x1="16" x2="18.25" y1="9.25" y2="9.25"/><line x1="16" x2="18.25" y1="12.75" y2="12.75"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bill-split" {...props}></Icon>
