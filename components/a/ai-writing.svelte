<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/br0k0qb3a.css';
import '../../css/i/ih-41zbto.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="br0k0qb3a"/><line x1="14.5" x2="17.5" y1="6.5" y2="9.5"/><path class="ih-41zbto"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:ai-writing" {...props}></Icon>
