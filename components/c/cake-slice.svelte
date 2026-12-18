<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dnblhqb8l.css';
import '../../css/b/b22rfdbej.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dnblhqb8l"/><line x1="3.5" x2="20.5" y1="16.25" y2="16.25"/><circle class="b22rfdbej"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cake-slice" {...props}></Icon>
